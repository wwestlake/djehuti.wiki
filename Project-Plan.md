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
