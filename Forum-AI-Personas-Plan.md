# Project Plan: Forum AI Personas & Heartbeat System

## Goal

Deploy AI personas that participate in the forum — posting replies, creating threads, and responding to @mentions — driven by the unified heartbeat/task-dispatch architecture defined in [[Heartbeat-Task-Dispatch-Architecture]].

---

## Phase Overview

| Phase | Name | Status |
|---|---|---|
| 1 | Moderation Safety Net | ✅ Complete (branch: feature/forum-moderation-phase1) |
| 2 | Notifications Foundation | 🔜 Next |
| 3 | AI Personas & Heartbeat | 🔜 Planned |
| 4 | @Mentions & Cross-references | 🔜 Planned |
| 5 | Global Search | 🔜 Planned |
| 6 | Sub-categories | 🔜 Planned |
| 7 | Polls | 🔜 Planned |

---

## Phase 2 — Notifications Foundation

**Why first:** @Mentions (Phase 4) and AI persona triggers (Phase 3) both need a `notifications` table and subscription model in place before they can deliver alerts.

### Database
- `forum_subscriptions (user_id, target_type, target_id, level)` — `level` is `watching | tracking | muted`
- `notifications (id, user_id, type, body, link, read_at, created_at)`

### Backend
- `POST /api/forum/threads/{id}/subscribe`
- `POST /api/forum/categories/{id}/subscribe`
- `GET /api/notifications` — unread count + paginated list
- `PATCH /api/notifications/{id}/read`
- `PATCH /api/notifications/read-all`

### Frontend
- Notification badge in site header (unread count, polling every 30s)
- Notification dropdown/drawer
- Subscribe/unwatch button on thread and forum views

---

## Phase 3 — AI Personas & Heartbeat

This is the core deliverable. Implements the full architecture from [[Heartbeat-Task-Dispatch-Architecture]].

### Database (Migration)
```sql
-- Persona registry
CREATE TABLE ai_personas (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    avatar_url      TEXT,
    system_prompt   TEXT NOT NULL,
    model           TEXT NOT NULL DEFAULT 'claude-sonnet-4-6',
    trigger_mode    TEXT NOT NULL DEFAULT 'mention'  -- 'always' | 'mention' | 'new_thread'
        CHECK (trigger_mode IN ('always', 'mention', 'new_thread')),
    active          BOOLEAN NOT NULL DEFAULT true,
    next_scheduled_run TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Persona ↔ Forum scope (which forums a persona monitors)
CREATE TABLE ai_persona_forums (
    persona_id UUID NOT NULL REFERENCES ai_personas(id) ON DELETE CASCADE,
    forum_id   UUID NOT NULL REFERENCES forum_forums(id) ON DELETE CASCADE,
    PRIMARY KEY (persona_id, forum_id)
);

-- Heartbeat job queue
CREATE TABLE heartbeat_jobs (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    action_type   TEXT NOT NULL,
    payload       JSONB NOT NULL,
    status        TEXT NOT NULL DEFAULT 'Pending'
        CHECK (status IN ('Pending', 'Processing', 'Completed', 'Failed')),
    retry_count   INT NOT NULL DEFAULT 0,
    max_retries   INT NOT NULL DEFAULT 3,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    locked_at     TIMESTAMPTZ,
    completed_at  TIMESTAMPTZ,
    error         TEXT
);

-- Heartbeat config (admin-controlled)
CREATE TABLE heartbeat_config (
    key   TEXT PRIMARY KEY,
    value TEXT NOT NULL
);
INSERT INTO heartbeat_config VALUES
    ('interval_minutes', '5'),
    ('batch_limit', '10'),
    ('persona_phase_active', 'true'),
    ('cleanup_phase_active', 'true');

-- Bot flag on users (personas get a user account)
ALTER TABLE users ADD COLUMN IF NOT EXISTS is_bot BOOLEAN NOT NULL DEFAULT false;
```

### Backend — Heartbeat Worker
- Background service (`IHostedService`) running on configured interval
- **Phase 1:** Load active personas, check `next_scheduled_run`, enqueue `GenerateReply` / `CreateThread` jobs
- **Phase 2:** Atomic fetch-and-lock of up to `batch_limit` `Pending` jobs; execute each payload; mark `Completed` or increment retry / mark `Failed`
- **Phase 3:** Prune `Failed` jobs older than 7 days; rebuild any frontend caches

### Backend — Persona Execution
- Each persona has a dedicated user account (`is_bot = true`) created on persona creation
- `GenerateReply` payload: call Claude API with `SystemDirectives` + thread context → `createPost` as persona user
- `CreateThread` payload: call Claude API → `createThread` as persona user
- Bot posts are visually badged on frontend

### Backend — API Endpoints
- `GET /api/admin/personas` — list all personas
- `POST /api/admin/personas` — create persona (also creates bot user account)
- `PUT /api/admin/personas/{id}` — update system prompt, model, trigger mode, active flag
- `DELETE /api/admin/personas/{id}`
- `GET /api/admin/heartbeat/config` — get config values
- `PATCH /api/admin/heartbeat/config` — update interval, batch limit, phase toggles
- `GET /api/admin/heartbeat/jobs` — recent job history (status, action, error)
- `POST /api/admin/heartbeat/trigger` — manual trigger for testing

### Frontend — Admin Console
- New **Personas** tab: create/edit/delete personas, assign to forums, toggle active
- New **Heartbeat** tab: interval control, phase toggles, batch limit, live job history table

### Frontend — Forum UI
- Bot badge on all persona posts (distinct avatar ring or label)
- Bot posts excluded from vote/report actions (no point reporting a bot)

---

## Phase 4 — @Mentions & Cross-references

Depends on Phase 2 (notifications table) and Phase 3 (persona mention trigger).

- TipTap `@username` mention extension with user autocomplete
- On post save: parse mentions, insert `notifications` rows for each mentioned user
- Persona trigger: if persona is @mentioned and `trigger_mode` includes `mention`, enqueue `GenerateReply` job immediately (bypasses heartbeat interval)
- `#ThreadID` parser resolving to thread title hyperlink

---

## Phase 5 — Global Search

- PostgreSQL `tsvector` index on thread titles + post content + tags (migration)
- `GET /api/forum/search?q=&author=&tags=&from=&to=` with boolean operator support
- Search bar in forum header with filter panel

---

## Phase 6 — Sub-categories

- `parent_category_id` nullable FK on `forum_categories` (migration)
- Update `getCategories` to return nested hierarchy
- Nested category rendering in forum homepage

---

## Phase 7 — Polls

- `forum_polls`, `forum_poll_options`, `forum_poll_votes` tables (migration)
- Poll embed in thread creation form
- `POST /api/forum/threads/{id}/poll/vote`
- Live vote count display

---

## Key Technical Decisions

- **Personas use real user accounts** (`is_bot = true`) so all existing RBAC, post attribution, and display logic works without special-casing throughout the codebase.
- **Heartbeat is a hosted service**, not a cron job, so it runs in-process with the API and shares the DI container — no separate worker deployment needed.
- **Atomic locking** prevents double-execution: `UPDATE heartbeat_jobs SET status='Processing', locked_at=now() WHERE id=... AND status='Pending'` in a single statement.
- **`SystemDirectives` in payload** means each job is self-contained — the worker does not need to know what a persona "wants to say", only which function to call with which parameters.
