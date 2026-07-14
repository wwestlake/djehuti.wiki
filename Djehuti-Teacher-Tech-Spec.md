# Djehuti Teacher — Technical Specification (draft)

Companion to [[Djehuti Teacher|Djehuti-Teacher]] (product/design decisions). This page is the build plan: architecture, data model, libraries, API surface, deployment. Draft — not yet built.

## Architecture

Same shape as DjeLab: a Blazor WebAssembly SPA (`src/Djehuti.Teacher`), served as a static bundle behind the existing nginx/Djehuti.Api setup, sharing the site's `djehuti_auth` cookie for identity. No new auth system, no new hosting model — this is additive to the existing monorepo/deploy pipeline, not a new service.

```
Djehuti.Teacher (Blazor WASM)
  ├─ Layout/          (NavMenu, AuthCorner, MainLayout — copied/adapted from Djehuti.DjeLab)
  ├─ Pages/           (Catalog, YourLessons, AiSetup, GettingStarted, LessonRunner, Author)
  ├─ Services/        (TeacherApiClient, AiChatClient — adapted from DjeLab's, LessonProgressStore)
  └─ wwwroot/
       ├─ index.html
       └─ css/app.css
```

Reused as-is from DjeLab (project references, not copies):
- `Djehuti.DjeLab.Dsl` — Spinoza language interpreter, for any math computation embedded in a lesson (worked examples, interactive problems). Same reasoning as DjeLab: no server round-trip, runs in a Web Worker.
- The node-editor/Plotly graph pane pattern, if a lesson wants an interactive plot rather than a static image.
- `AiChatClient.cs`/`AiConfigStore.cs` pattern for BYOK — key stored client-side (browser storage), calls go straight from browser to the provider (Anthropic/OpenAI), server never sees it. Directly reusable, same trust model both apps need.

## Libraries / dependencies

**NuGet (new, beyond what DjeLab already pulls in):**
- None strictly required beyond what DjeLab already uses (`Microsoft.AspNetCore.Components.WebAssembly[.DevServer]`, `Markdig` for rendering lesson/reference content authored in Markdown).

**CDN (loaded in `index.html`, same pattern as DjeLab):**
- KaTeX — math notation in lesson content and quiz questions.
- Plotly — only if interactive charts are used in a lesson (optional per-lesson, not global).
- Ace editor — only needed for the *authoring* side if lesson content/quiz definitions are edited as structured text/DSL rather than a form-based UI. Can defer to a plain form-based authoring UI for v1 and skip this.

**No new npm/JS packages** — this is Blazor, not React; the whole point of reusing DjeLab's shell is avoiding a second frontend stack.

## Data model (new Postgres tables, Djehuti.Api)

Structured curriculum data, not file-blob storage — unlike DjeLab's dataset files, a lesson plan is metadata + question banks + links, which fits relational tables better than S3-backed files.

- `lesson_plans` — id, author_id (teacher), title, subject, description, topics (ordered), reference_links (JSONB: video/reading links), visibility (draft/published), created_at/updated_at.
- `lesson_topics` — id, lesson_plan_id, ordering, title, content_markdown, video_url (nullable).
- `quiz_questions` — id, lesson_plan_id, topic_id (nullable, for section-level vs. whole-lesson), kind (multiple_choice | free_response | numeric), prompt, choices (JSONB, if multiple_choice), correct_answer, points.
- `quiz_kind` distinguishes pop quiz / section test / final exam only by a `stage` field on the containing assessment, not separate tables.
- `classes` — id, lesson_plan_id, teacher_id, name, starts_at (nullable — supports both self-paced and scheduled), status.
- `class_enrollments` — id, class_id, student_id, enrolled_at.
- `student_progress` — id, student_id, lesson_plan_id, topic_id, status (not_started/in_progress/complete), last_activity_at.
- `quiz_attempts` — id, student_id, question_id (or assessment_id grouping), answer_given, is_correct (nullable until graded), score, graded_by (system | teacher_key | student_key), graded_at.

`graded_by` exists specifically to record which BYOK key model was used for a given grading event, per the open question in the design doc — lets us actually audit whichever split we land on rather than assuming it.

## Backend API surface (new endpoints, Djehuti.Api/Program.fs)

Mirrors the existing pattern (thin F# handlers over Npgsql, cookie auth via `tryGetAuthClaims`):

- `GET/POST /api/teacher/lesson-plans`, `GET/PUT/DELETE /api/teacher/lesson-plans/{id}` — author CRUD (auth required, author-owned).
- `GET /api/teacher/catalog` — public browse of published lesson plans/classes.
- `POST /api/teacher/classes/{id}/enroll` — student joins a class.
- `GET /api/teacher/me/lessons` — "Your Lessons": enrolled classes + self-paced progress, combined.
- `POST /api/teacher/progress` — student progress ping (topic viewed/completed).
- `POST /api/teacher/quiz-attempts` — submit an answer; objective questions score server-side immediately (no AI), free-response gets queued for grading per whichever BYOK model is chosen.

No new webhook, no new external integration — everything here is first-party CRUD against Postgres, same shape as the rest of the API.

## Deployment

- New URL prefix needed — DjeLab is `/math/`, Dashboard is `/djehuti/`; propose `/learn/` for consistency with the nav label. Not yet confirmed.
- New "Sync Djehuti Teacher app" step in the GitHub Actions deploy workflow, alongside the existing DjeLab/Dashboard sync steps — mechanical addition once the project exists.
- No new infrastructure (same nginx, same Postgres, same API host).

## Sequencing (suggested, not committed)

1. Scaffold the Blazor shell (nav, auth, empty pages) — proves the deploy path end to end before any real feature work.
2. Migration + repository + API endpoints for `lesson_plans`/`lesson_topics` (author CRUD only, no quizzes yet).
3. Author UI (teacher creates/edits a lesson plan).
4. Student-facing lesson runner (read-only content + video embeds, no quizzes yet).
5. Quiz/question data model + objective (auto-graded) question types only.
6. BYOK AI wiring for live tutoring (student key) — the actual "speed of AI" feature.
7. Free-response grading + the teacher-key grading path.
8. Classes/enrollment, catalog browsing, progress tracking dashboard.

Each step is independently shippable and testable; nothing later blocks something earlier from working.
