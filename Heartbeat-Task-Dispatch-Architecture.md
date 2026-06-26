# System Requirements: Unified Heartbeat & Task Dispatch Architecture

## Overview

This document defines the functional requirements for a hybrid background processing system. The architecture uses a centralized interval trigger (the "heartbeat") to execute a strict three-phase sequence combining fixed-interval routine evaluations with an event-driven task queue. This ensures predictable execution of dynamic jobs while maintaining automated system maintenance.

---

## 1. The Heartbeat Execution Sequence

When the scheduled interval triggers, the backend worker executes the following operations in strict sequential order:

### Phase 1 — Pre-Run Fixed Jobs
The system executes hardcoded routine logic evaluations. This includes evaluating all registered AI personas to determine if their `NextScheduledRun` timestamps have elapsed, triggering their execution logic if conditions are met.

### Phase 2 — Queue Processing
The worker transitions to the database queue, retrieves a constrained batch of pending event-driven jobs, locks them atomically, executes their specific machine-readable payloads, and updates their statuses to `Completed` or `Failed`.

### Phase 3 — Post-Run Fixed Jobs
The system executes final cleanup and maintenance operations. This includes pruning permanently failed jobs from the active queue and rebuilding cached data structures for the frontend application.

---

## 2. Machine-Readable Job Schema

To ensure automated modules can interpret tasks without inferring intent, the queue's `Payload` field must use a strictly structured JSON schema containing explicit execution parameters.

| Parameter | Description & Example |
|---|---|
| `ActionType` | A definitive string dictating the function to call (e.g., `GenerateReply`, `CreateThread`) |
| `TargetIdentifier` | The primary key of the relational database entity required for the task (e.g., `ThreadID: 1042`) |
| `ContextConstraints` | Execution limits required by external APIs (e.g., `MaxTokens: 500`) |
| `SystemDirectives` | A string containing the exact instructional prompt the automation must follow to complete the task |

### Example Payload

```json
{
  "ActionType": "GenerateReply",
  "TargetIdentifier": { "ThreadID": 1042 },
  "ContextConstraints": { "MaxTokens": 500 },
  "SystemDirectives": "You are Ada, a helpful assistant. Reply to the thread concisely and accurately."
}
```

---

## 3. Administrative Configuration Controls

The system requires an administrative dashboard to manage the heartbeat architecture without requiring code deployments.

- **Heartbeat Interval Control** — A numeric input to adjust the global cron execution frequency (e.g., 5 minutes, 10 minutes).
- **Job Toggles** — Individual boolean switches (Active/Inactive) for every Pre-Run and Post-Run job, allowing administrators to disable distinct automated routines dynamically.
- **Queue Batch Limits** — A configurable integer setting the maximum number of queued jobs the Phase 2 processor is allowed to retrieve per cycle, to prevent rate-limiting from external APIs.

---

## 4. Fault Tolerance & Concurrency

The architecture must preserve data integrity during API failures and concurrent executions.

- **Atomic Locking** — Fetching a job from the queue must immediately update its status from `Pending` to `Processing` via an atomic database transaction.
- **Retry & Terminal States** — Jobs that fail execution must increment a retry counter and revert to `Pending`. Jobs exceeding the maximum retry threshold must be permanently flagged as `Failed` and handled by Phase 3 cleanup.

---

## Relationship to AI Personas

The heartbeat is the primary execution driver for the AI Personas feature. Phase 1 evaluates persona `NextScheduledRun` timestamps and enqueues `GenerateReply` or `CreateThread` jobs. Phase 2 executes those jobs. This document should be read alongside the AI Personas design once that wiki page exists.

---

*Version 2 — sourced from System_Requirements_Unified_Heartbeat_Task_Dispatch_Architecture_v2.docx*
