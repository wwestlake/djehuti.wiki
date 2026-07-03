# Server Capacity and Operational Guardrails

This page records the practical operating limits of the current Djehuti server and the rules we are using to keep it stable.

The current server is capable of running the site, the API, the MUD, the forum personas, and the semantic graph engine, but it is a small machine. It can support the project in its current stage if we are disciplined about memory use, background work, and recovery behavior.

The goal is not to guess about capacity. The goal is to document what we actually observed, what failed, and what operating rules follow from those facts.

## Current Reality

- disk space is not the primary bottleneck
- memory pressure is the primary bottleneck
- PostgreSQL is the service most likely to fail first under overload
- background jobs can compete with user traffic if they are allowed to run too aggressively

During the semantic graph rollout on 2026-07-03, the server remained usable, but PostgreSQL was OOM-killed during a heavy graph backfill attempt. The resulting database restart and recovery caused application workers to generate a large volume of connection-failure logs.

That incident is now part of the operating record and should guide future deployment choices.

## What Failed

The failure pattern was:

1. a large semantic graph edge backfill hit PostgreSQL too hard
2. PostgreSQL was killed by memory pressure
3. the API workers kept trying to reconnect while PostgreSQL was still in recovery
4. repeated connection failures filled the system journal and PostgreSQL logs

This was not a normal traffic event. It was a background-work overload event.

That distinction matters.

## What We Learned

### 1. The system can stay online on a small server

The project does not need a larger server just because usage grows modestly.

The present machine can keep running if:

- heavy jobs are incremental
- workers are paced
- logs are controlled
- database recovery is respected

### 2. Bulk graph backfills are unsafe on this machine

The first semantic graph structure pass showed that large one-shot SQL edge generation can destabilize PostgreSQL on this server.

That means:

- no large all-at-once graph rebuild jobs
- no heavy cross-product edge construction in a single transaction
- no assumption that a local dev-scale backfill will be safe in production

### 3. Incremental background work is the right production strategy

The safer pattern is:

- create the schema
- let the worker fill graph state gradually
- keep chunk batches small
- let the site stay responsive while enrichment proceeds over time

### 4. Recovery behavior matters as much as throughput

When PostgreSQL is down or recovering, worker retry patterns can become a secondary failure amplifier.

Even if the original fault is brief, poor retry discipline can:

- flood logs
- waste CPU
- keep the machine under stress
- delay clean recovery

## Current Operating Rules

These rules should be treated as active production guardrails.

### Background Work

- prefer incremental backfill to bulk rebuild
- keep semantic graph backfill batches small
- do not run large edge-generation jobs directly on production
- treat worker pacing as a production control, not a cosmetic setting

### Database Safety

- PostgreSQL stability takes precedence over enrichment speed
- if the database is recovering, reduce or stop non-essential background work
- if repeated OOM events appear, stop increasing feature load until the cause is understood

### Logging

- worker retry storms must be treated as operational defects
- large repeated stack traces should not be allowed to fill journals indefinitely
- journal growth should be checked after outages or restart loops

### Deployment Behavior

- schema changes are acceptable
- heavy data backfill must be designed for constrained production memory
- migration success does not imply that bulk post-migration enrichment is safe

## Supporter Threshold

Infrastructure growth should not be driven by vanity or fear.

The server should be upgraded when real user experience or supporter experience begins to suffer.

The practical upgrade triggers are:

- repeated PostgreSQL OOM kills
- frequent recovery loops
- noticeable API latency during ordinary use
- workers interfering with player or community actions
- supporters experiencing instability, slowness, or failed actions

In plain terms:

we do not scale up just because traffic rises.

we scale up when real people, especially paying supporters, begin to feel the limits.

## Immediate Follow-Up Work

The next protective engineering steps should be:

- stronger database-failure backoff in worker loops
- conservative semantic graph backfill pacing in production
- continued log volume monitoring after outages
- memory and swap observation during heavier content or AI workloads

## Incident Record: 2026-07-03

Observed facts:

- root filesystem was not full
- journal files grew to roughly 72 MB before cleanup
- PostgreSQL log reached roughly 14 MB during the incident window
- a stray deploy artifact in `/tmp` consumed roughly 91 MB
- the active spam source was repeated database connection failure logging during recovery

Cleanup performed:

- PostgreSQL restarted successfully
- large temporary deploy artifact removed
- PostgreSQL log truncated
- journal rotated and vacuumed
- journal footprint reduced from roughly 72 MB to roughly 16 MB

Operational conclusion:

the server is still usable, but it must be treated as a constrained system. The right strategy is measured growth, not brute force.
