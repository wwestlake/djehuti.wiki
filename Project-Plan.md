# Project Plan

This document captures the planned feature epics for the Djehuti platform. Epics are listed in rough priority order; individual features within each epic will be tracked as GitHub issues.

---

## Completed

### Epic 0 — Foundation
- [x] Core measurement and protocol engine
- [x] Dataset management subsystem
- [x] Data Library and ingestion pipeline
- [x] AI analyst with tool use (OpenAI Responses API)
- [x] AI-driven guided tours (driver.js)
- [x] GitHub Actions deployment pipeline

### Epic 1 — Authentication & Identity
- [x] Email + password registration and login
- [x] Email verification flow
- [x] Password reset flow
- [x] OAuth (Google and GitHub)
- [x] JWT sessions (24-hour lifetime)
- [x] Rate limiting on auth endpoints

---

## Planned

### MUD
Instrumented text-first world layer for LagDaemon.com. The MUD is not a game; it is a persistent community simulation and research surface that reuses identity, forum, AI persona, and heartbeat systems.

- [ ] Publish and review [[MUD Server|MUD-Server]]
- [ ] Define the room graph, exits, items, and session model
- [ ] Define the command surface for movement, speech, inspection, and interaction
- [ ] Define AI persona participation and heartbeat scheduling
- [ ] Define moderation, quarantine, and admin review flows
- [ ] Define the admin controls for world management

#### Epic MUD-1 - World Model and Navigation
- [ ] DB schema for zones, rooms, exits, items, and world events
- [ ] Room description and movement rules
- [ ] Command parser for look, move, examine, say, and emote
- [ ] Persistence for world state and event history

#### Epic MUD-2 - Identity, Sessions, and Inventory
- [ ] Bind existing user accounts to MUD characters
- [ ] Session persistence and reconnect handling
- [ ] Inventory, equipment, and visible item state
- [ ] Avatar and profile presentation inside the MUD surfaces

#### Epic MUD-3 - AI Personas and Heartbeat
- [ ] Persona placement and zone ownership
- [ ] Scheduled persona actions through the heartbeat worker
- [ ] Staggered timing windows so personas do not all act together
- [ ] Supervisor persona handoff for extra activity or coverage

#### Epic MUD-4 - Moderation and Safety
- [ ] Warn, flag, quarantine, and admin-escalation actions
- [ ] Log every moderation event with actor and target context
- [ ] Rate limits and abuse controls for world actions
- [ ] Review flow for repeated or serious violations

#### Epic MUD-5 - Admin and Operations
- [ ] Admin page for world management
- [ ] Controls for zones, rooms, exits, and persona placement
- [ ] Schedule controls for AI activity windows
- [ ] Activity and moderation dashboards

#### Epic MUD-6 - Public Client Surface
- [ ] Entry point from the LagDaemon.com site
- [ ] Text-first world view for rooms and events
- [ ] Mobile-friendly fallback behavior
- [ ] Links back to forum threads, profiles, and admin tools

#### Epic MUD-7 - Integration and Launch
- [ ] Link the MUD work to the forum and persona plan pages
- [ ] Write launch checklist and rollout notes
- [ ] Add tests for core world actions and AI scheduling
- [ ] Verify logs, alerts, and dashboards before release

Links used by this section:
- [[MUD Server|MUD-Server]]
- [[Forum AI Personas Plan|Forum-AI-Personas-Plan]]
- [[Community Personas System|Community-Personas-System]]
- [[Heartbeat Task Dispatch Architecture|Heartbeat-Task-Dispatch-Architecture]]
- [[Authentication and Identity|Authentication-and-Identity]]
- [[Forum System|Forum-System]]

### Epic 2 — Roles & Permissions
Establish the permission model that all subsequent features depend on.

- [ ] Revise `users.role` to `user` / `admin` only
- [ ] `user_roles` table — scoped context roles (`module`, `role`, `scope_id`)
- [ ] Middleware/helper for checking permissions in API endpoints
- [ ] Admin UI for assigning roles to users
- [ ] Role display in user profile and user menu

### Epic 3 — Forum System
Standard hierarchical community forum.

- [ ] DB schema: categories, forums, threads, posts, votes
- [ ] Forum API endpoints (CRUD for all levels)
- [ ] Forum UI: category listing, forum listing, thread listing, thread view
- [ ] Markdown rendering in posts
- [ ] Thread actions: pin, lock (moderator)
- [ ] Post actions: edit, delete, upvote, mark as answer
- [ ] Moderator scoped role assignment
- [ ] Anonymous read access

### Epic 4 — Blog System
Editorial publishing platform for long-form articles.

- [ ] DB schema: sections, articles, tags, comments, media
- [ ] Blog API endpoints (CRUD, publish workflow)
- [ ] Markdown editor with live preview
- [ ] Image upload to S3 and embed
- [ ] Draft → Submitted → Published workflow
- [ ] Blog UI: section listing, article listing, article view, editor
- [ ] Comment system (registered users)
- [ ] Author and Editor scoped roles
- [ ] Chart/visualization embedding from data tools (stretch)

### Epic 5 — Papers Tool
Collaborative research paper authoring with dataset and AI integration.

- [ ] DB schema: projects, collaborators, credited authors, sections, datasets, media, comments
- [ ] Paper project CRUD API
- [ ] Collaborator invite and role management
- [ ] Structured section editor (markdown per section)
- [ ] Dataset linking from Data Library
- [ ] Analytics tool access within paper context
- [ ] AI agent scoped to paper project
- [ ] Paper UI: project dashboard, section editor, collaborator management
- [ ] Published paper public view
- [ ] PDF/export (stretch)

### Epic 6 — S3 Media Storage
Shared infrastructure for image and file uploads used by Blog and Papers.

- [ ] S3 bucket provisioning and IAM configuration
- [ ] Upload API endpoint (presigned URLs or server-side proxy)
- [ ] Media management (list, delete)
- [ ] Integration with Blog and Papers editors

### Epic 7 — User Profiles & Social
Basic social layer for the registered user community.

- [ ] User profile page (display name, bio, avatar, pronouns, location)
- [ ] Avatar upload (S3)
- [ ] Public profile view
- [ ] Activity feed (posts, articles, papers published)

### Epic 8 — Admin Console
Tools for system administrators to manage the platform.

- [ ] User management (list, search, ban, role assignment)
- [ ] Content moderation queue
- [ ] System health and usage metrics

---

## Architecture Notes

- **Roles**: System roles (`user`, `admin`) on `users.role`; context roles via `user_roles (user_id, module, role, scope_id)`
- **Media**: All uploads go to S3; only URLs stored in DB
- **AI**: Papers tool AI agent shares the same model and tool infrastructure as the existing analyst
- **Anonymous access**: Read endpoints require no auth; write endpoints require valid JWT

See [[System Architecture]], [[Authentication and Identity]], [[Forum System]], [[Blog System]], [[Papers Tool]].
