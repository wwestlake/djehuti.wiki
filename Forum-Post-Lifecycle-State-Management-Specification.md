# Forum Post Lifecycle & State Management Specification

This document defines the discrete state machine governing the lifecycle, visibility, editability, and moderation status of individual posts within the forum architecture. Enforcing these states at the database level guarantees data integrity and ensures the frontend application renders content according to strict access controls.

---

## 1. Core Operational States

Every post record must maintain a `state` column to dictate its current position within the system lifecycle.

| State | Visibility | Description & Editability |
|-------|------------|---------------------------|
| **Draft** | Author Only | The text is saved in the database but has not yet been submitted to the public forum. Fully editable by the original author; invisible to standard users and moderators. |
| **Published** (Active) | Public / Permitted Users | The post is successfully submitted and fully visible. Eligible for standard interactions (quoting, reactions); editable by the author (subject to time limits) or moderators. |
| **Pending** | Author & Moderators | The post is submitted but held in a temporary moderation queue. Hidden from standard users until explicitly approved by a human moderator or an automated scanning system. |
| **Flagged** | Public (with indicators for Mods) | The post remains visible to the public but has been marked by users or the automated moderation job for potential rule violations. Actively queued for moderator review. |
| **Quarantined** | Author & Moderators | The post is temporarily removed from public view pending administrative action. Triggered by high-confidence automated moderation flags or severe user reports. |
| **Soft-Deleted** | Administrators Only | The post is removed from the public UI. The record remains intact within the database for administrative audit trails, preserving relational data integrity. Can be restored by a moderator. |
| **Hard-Deleted** | None | The post record is permanently purged from the database. Use of this state should be highly restricted to comply with data privacy regulations while avoiding orphan records in associated tables. |
| **Locked** | Public | The post is visible but explicitly frozen. Users can read the content, but further edits, reactions, or state changes are disabled. |

---

## 2. State Transition Logic

To ensure a secure content pipeline, transitions between states must follow predefined business logic rules enforced by the API layer.

### Creation Pipeline

```
Draft → Published
Draft → Pending  (when pre-approval is required, e.g. for new users)
Pending → Published  (on moderator approval or automated clearance)
```

### Moderation Pipeline

```
Published → Flagged        (on user reports or low-confidence AI flag)
Published → Quarantined    (on high-confidence AI flag, bypasses Flagged)
Flagged   → Quarantined    (moderator escalation)
```

### Resolution Pipeline

```
Flagged / Quarantined → Published    (cleared by moderator)
Flagged / Quarantined → Soft-Deleted (violation confirmed by moderator)
Soft-Deleted          → Published    (moderator restoration)
Soft-Deleted          → Hard-Deleted (permanent purge, admin only)
Published             → Locked       (moderator action)
Locked                → Published    (moderator unlock)
```

### State Transition Diagram

```
                     ┌──────────┐
                     │  Draft   │
                     └────┬─────┘
              ┌───────────┴──────────┐
              ▼                      ▼
        ┌──────────┐          ┌──────────┐
        │Published │◄─────────│ Pending  │
        └────┬─────┘  approve └──────────┘
             │
     ┌───────┴──────────┐
     ▼                  ▼
┌─────────┐       ┌─────────────┐
│ Flagged │       │ Quarantined │
└────┬────┘       └──────┬──────┘
     │    resolve        │
     └─────────┬─────────┘
               ├──► Published
               └──► Soft-Deleted ──► Hard-Deleted
```

---

## 3. Implementation Notes

### Database Enforcement

The `state` column should use a PostgreSQL `CHECK` constraint enumerating the valid values:

```sql
state TEXT NOT NULL DEFAULT 'pending'
  CHECK (state IN ('draft','published','pending','flagged','quarantined','soft_deleted','hard_deleted','locked'))
```

### API Layer Responsibilities

- All state transitions must be validated by the API before committing to the database.
- The frontend must never directly write a `state` value; all transitions are gated by role-checked API endpoints.
- Soft-delete is the default for all user-facing deletion actions. Hard-delete requires an explicit admin confirmation step.

### Frontend Rendering Rules

| State | Standard User Sees | Moderator Sees |
|-------|-------------------|----------------|
| Draft | Nothing | Nothing |
| Published | Full post | Full post + mod controls |
| Pending | Nothing | Full post + approve/reject |
| Flagged | Full post | Full post + review badge + actions |
| Quarantined | Nothing | Full post + high-priority badge |
| Soft-Deleted | Nothing | Redacted placeholder + restore option |
| Hard-Deleted | Nothing | Nothing |
| Locked | Full post (read-only) | Full post + unlock |

---

## Related Pages

- [[Automated-AI-Content-Moderation-System-Requirements]]
- [[Forum-AI-Personas-Plan]]
- [[Heartbeat-Task-Dispatch-Architecture]]
