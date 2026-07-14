# Djehuti Teacher — "Learn at the Speed of AI"

**Status: design in progress, no code written yet.** This page captures decisions made so far so work can pick back up without re-deriving them.

## What this is

A standalone Blazor WebAssembly app, sibling to DjeLab rather than a mode inside it (see [[DjeLab Learning Mode|DjeLab-Learning-Mode]] below for why). A generalized, subject-agnostic learning system: manages lesson plans, executes them, tracks topics and scores, and supports both self-directed study and teacher-hosted classes. Math is a first-class citizen — computation and live plotting reuse what DjeLab already built (Spinoza interpreter, node-editor, Plotly graph pane), not a second math engine.

Reachable from lagdaemon.com's main nav as **Learn**.

## Relationship to DjeLab Learning Mode

[[DjeLab Learning Mode|DjeLab-Learning-Mode]] was written as a pedagogical mode *inside* DjeLab — its Ibis/Seshat persona split, lesson-plan-as-saved-object model, curriculum graph, and quiz/exam design are directly relevant prior art. The distinction: that spec teaches DjeLab (the tool) itself. Djehuti Teacher is a separate, general-purpose product — reuses the design thinking and underlying math/AI infrastructure, not the same scope. Whether DjeLab's own in-tool Learning Mode still gets built separately, or whether Djehuti Teacher supersedes that plan, is still open.

## Confirmed so far

- **Shell:** Blazor WebAssembly, same architecture as DjeLab (`Djehuti.Teacher` project, mirrors `Djehuti.DjeLab`'s structure — `Layout/`, `Pages/`, `Services/`).
- **Auth:** shares the site's existing `djehuti_auth` HttpOnly cookie — no new auth system, same as DjeLab/Dashboard. Signed-in state comes from `/djehuti/api/auth/me`.
- **Nav bar:** Catalog · Your Lessons · AI Setup · Getting Started · ← Lagdaemon.com · Profile/Sign in (same pattern as DjeLab's `NavMenu.razor` + `AuthCorner.razor`).
- **Logo:** not yet available — no image-generation capability in this workflow, needs actual artwork supplied separately. Branding slot will be built to hold it, placeholder text/wordmark until then.
- **Math:** reuse DjeLab's Spinoza language/interpreter and node-editor/plotting rather than building a second one.

## Open — the BYOK-in-a-class problem

BYOK (bring your own AI provider key, entered client-side, key never touches our server — same model as DjeLab) works cleanly for solo self-study: one user, one key, all their own AI usage. It gets genuinely ambiguous once a teacher is hosting a class for multiple students, because AI cost shows up in at least three different places with different natural owners:

1. **Authoring** (building the lesson plan: topics, video links, reference material, quiz/test questions) — a one-time cost. Natural owner: the teacher's key (or no AI at all, authored by hand). Result is static, saved content — no further AI cost to serve it to N students.
2. **Live interactive tutoring** during a lesson (Socratic hints, adaptive follow-ups, per-student comprehension scaffolding — the actual "teach at the speed of AI" part) — ongoing, per-student, open-ended. If the teacher's key paid for this across a whole class, the teacher eats everyone's inference cost, which breaks BYOK's entire point (cost stays with whoever's using it). Leaning toward: **student's own key** powers this.
3. **Grading** — objective items (multiple choice, numeric) need no AI at all. Free-response/essay grading is the tricky case: a student's own key grading their own submission is a trust problem (nothing stops generosity). Leaning toward: **teacher's key**, but bounded — grading is a short, occasional call per submission, not an open-ended session, so cost stays small even across a full class.

Working proposal (not yet confirmed): **teacher's key authors + grades subjective work; each student's own key powers their live tutoring session.** Still open: what a student with no key at all can do — fully blocked from interactive parts, or given DjeLab-anonymous-mode-style scaffolded help via a free/shared assistant (Ibis-equivalent) with no key required?

## Not yet designed

- Data model for lesson plans, classes/enrollment, scores/progress (storage: presumably S3-backed like DjeLab's file system and Learning Mode's stated approach, not yet confirmed for this app specifically).
- Catalog browsing/discovery UX — how a student finds a class/course to join.
- "Your Lessons" — self-paced lesson tracking vs. class enrollment, whether these are the same list or split.
- Teacher-side authoring UI (distinct from student-side lesson-running UI).
- Curriculum graph / prerequisite structure (DjeLab Learning Mode sketched this; not re-confirmed for this app).
- Deployment path/URL prefix (DjeLab is `/math/`, Dashboard is `/djehuti/` — Teacher's prefix not yet chosen) and the corresponding deploy-workflow entry.
