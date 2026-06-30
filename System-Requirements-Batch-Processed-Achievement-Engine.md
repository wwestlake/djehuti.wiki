# System Requirements: Batch-Processed Achievement Engine

This specification defines the architecture, execution logic, and data schemas for an automated user achievement and badge system. By leveraging a batch-processing model tied to the centralized system heartbeat rather than synchronous event listeners, the engine ensures high performance and prevents database bottlenecking during high-traffic periods.

---

## 1. Execution Architecture

The achievement evaluation operates as a scheduled routine within the established background processing cycle.

- **Batch Job Trigger**: The `AchievementEvaluationJob` is executed periodically as a fixed routine during the Heartbeat interval.
- **Targeted Querying**: To optimize performance, the worker must not scan the entire user database. It queries a subset of "Active Users" — defined as users who have logged a session, created a post, or received an interaction since the last heartbeat cycle.
- **Threshold Validation**: For each active user, the job retrieves their aggregated statistics (e.g. total posts, reaction counts) and compares them against the defined thresholds in the `achievement_dictionary`. If a condition is met and the user does not already possess the badge, an unlock event is triggered.

---

## 2. Core Data Schema

### achievement_dictionary

| Field | Type | Description |
|---|---|---|
| AchievementID | UUID PK | Unique identifier |
| Title | TEXT | Display name of the badge |
| Description | TEXT | Human-readable unlock condition |
| MetricType | TEXT | The metric key evaluated (e.g. `TotalReplies`) |
| Threshold | NUMERIC | The value the metric must reach or exceed |
| IconURL | TEXT | Badge icon image URL |
| Tier | TEXT | `base`, `advanced`, or `master` |
| Category | TEXT | e.g. `volume`, `quality`, `ai_interaction`, `moderation` |
| Active | BOOLEAN | Whether the badge is currently awardable |

A static dictionary defining the parameters of every available badge. New rows can be inserted by administrators without code deployments.

### user_achievements

| Field | Type | Description |
|---|---|---|
| RecordID | UUID PK | Unique record |
| UserID | UUID FK → users | The recipient |
| AchievementID | UUID FK → achievement_dictionary | The badge awarded |
| UnlockedAt | TIMESTAMPTZ | When the badge was awarded |

A relational mapping table tracking which users have unlocked which achievements and when.

### user_metrics

| Field | Type | Description |
|---|---|---|
| UserID | UUID PK FK → users | The user |
| TotalPosts | INT | Cumulative posts + replies created |
| TotalReplies | INT | Replies only |
| TotalReactions | INT | Total positive reactions received across all posts |
| MaxReactionsOnSinglePost | INT | Peak reactions on any one post |
| TotalSolutionsAccepted | INT | Count of replies marked as accepted answer |
| LoginStreak | INT | Current consecutive-day login streak |
| TotalAiRepliesReceived | INT | Total bot replies to the user's posts |
| DistinctPersonasInteracted | INT | Count of distinct AI persona user IDs that have replied |
| MaxPersonasInSingleThread | INT | Peak distinct personas in any one thread the user authored |
| ValidatedReportsCount | INT | Reports submitted by user that resulted in quarantine/deletion |
| AccountAgeMonths | INT | Account age in whole months |
| HasModerationFlag | BOOLEAN | Whether the user has ever been flagged/quarantined |
| UpdatedAt | TIMESTAMPTZ | Last time this row was refreshed by the heartbeat |

An aggregated cache table updated during the heartbeat to prevent the achievement worker from running expensive `COUNT()` queries across the full dataset on every cycle.

---

## 3. Notification & Dispatch Routing

When the batch job successfully awards an achievement, it routes a notification payload based on the user's connection state and preferences.

### Database Logging

The system immediately inserts a record into the `notifications` table with `type = 'achievement'` and `read_at = NULL`.

### In-App Delivery

- If the user's `inapp_notify_achievements` preference is `true`, a notification record is created for the bell-icon dropdown.
- The frontend polls notifications on login and periodically; the new badge surfaces as an unread item.

### Asynchronous Email Routing

- The worker reads the user's `user_preferences.prefs` JSONB for `email_notify_achievements`.
- If `true`, the worker enqueues a job into `heartbeat_jobs` with `action_type = 'SendEmail'` and a JSON payload containing the recipient address, badge title, and icon URL.
- The email send processor picks up this job independently (decoupled from the achievement evaluation cycle).

---

## 4. Administrative Controls

The backend must support dynamic creation and modification of achievements without code deployments.

- Administrators can insert, update, and soft-disable rows in `achievement_dictionary` via the Admin dashboard.
- The `MetricType` field must map to one of the supported keys tracked in `user_metrics`.
- The `Active` flag allows badges to be retired without deletion (historical unlock records are preserved).
- The Admin dashboard achievement tab displays current unlock counts per badge for monitoring engagement.

---

## 5. Prerequisites

This system depends on the following being implemented first:

| Prerequisite | Status |
|---|---|
| HeartbeatWorker (heartbeat_jobs, heartbeat_config) | Complete — Phase 3 |
| Notification system (notifications table, createNotification) | Complete — Phase 2 |
| Forum post state machine (is_answer, is_bot, state) | Complete — Phase 3 |
| Forum reports + moderation outcomes | Complete — Phase 1 |
| User Preferences system (user_preferences table, email_notify_achievements key) | **Required — implement first** |
| Email send processor (heartbeat_jobs action_type = 'SendEmail') | Required for email dispatch |
