# Project Plan

This document captures the planned feature epics for the Djehuti platform. Epics are listed in rough priority order; individual features within each epic will be tracked as GitHub issues.

---

## Completed

### Epic 0 â€” Foundation
- [x] Core measurement and protocol engine
- [x] Dataset management subsystem
- [x] Data Library and ingestion pipeline
- [x] AI analyst with tool use (OpenAI Responses API)
- [x] AI-driven guided tours (driver.js)
- [x] GitHub Actions deployment pipeline

### Epic 1 â€” Authentication & Identity
- [x] Email + password registration and login
- [x] Email verification flow
- [x] Password reset flow
- [x] OAuth (Google and GitHub)
- [x] JWT sessions (24-hour lifetime)
- [x] Rate limiting on auth endpoints

---

## Planned

### MUD
Text-first multiplayer game for LagDaemon.com. The site is a science-and-AI platform; the MUD is its playable world layer. It should feel like a real game, while drawing setting, tone, and characters from the site's AI and research identity.

- [ ] Publish and review [[MUD Server|MUD-Server]]
- [ ] Define the room graph, exits, items, and session model
- [ ] Define the command surface for movement, speech, inspection, and interaction
- [ ] Define AI persona participation and heartbeat scheduling
- [ ] Define moderation, quarantine, and admin review flows
- [ ] Define the admin controls for world management

#### Epic MUD-1 - World Model and Navigation
- [ ] DB schema for zones, rooms, exits, items, and world events
- [ ] Room description and movement rules
- [ ] Exit types for stairs, elevators, portals, gates, and special travel
- [ ] Command parser for look, move, examine, read, say, and emote
- [ ] Persistence for world state and event history
- [ ] Node-map model for room discovery and navigation

#### Epic MUD-2 - Identity, Sessions, and Inventory
- [ ] Bind existing user accounts to MUD characters
- [ ] Add roster-based multi-character support with realm-aware slot entitlements
- [ ] Session persistence and reconnect handling
- [ ] Inventory, equipment, and visible item state
- [ ] Keep character inventory, balances, and progression fully separate
- [ ] Add per-character display name, roleplay stats, and skills
- [ ] Avatar and profile presentation inside the MUD surfaces

#### Epic MUD-3 - AI Personas and Heartbeat
- [ ] Persona placement and zone ownership
- [ ] Scheduled persona actions through the heartbeat worker
- [ ] Persona movement, speech, and object interaction
- [ ] Supervisor persona handoff for extra activity or coverage

#### Epic MUD-4 - Moderation and Safety
- [ ] Warn, mute, flag, quarantine, and admin-escalation actions
- [ ] Log every moderation event with actor and target context
- [ ] Rate limits and abuse controls for world actions
- [ ] Review flow for repeated or serious violations

#### Epic MUD-5 - Admin and Operations
- [ ] Admin page for world management
- [ ] Controls for zones, rooms, exits, and persona placement
- [ ] Schedule controls for AI activity windows
- [ ] Activity and moderation dashboards
- [ ] Admin gameplay console

#### Epic MUD-6 - Public Client Surface
- [ ] Entry point from the LagDaemon.com site
- [ ] Text-first world view for rooms, people, and recent events
- [ ] Desktop map panel and phone map overlay
- [ ] Mobile-friendly fallback behavior
- [ ] Links back to forum threads, profiles, and admin tools

#### Epic MUD-7 - Game Content and Progression
- [ ] Add starting hub with realm choice portals
- [ ] Define medieval realm starter path
- [ ] Define sci-fi realm starter path
- [ ] Define The Veil realm starter path
- [ ] Define The Wild March realm starter path
- [ ] Define The Drowned Reach realm starter path
- [ ] Define the starter zone and its progression path
- [ ] Add inspectable objects, readable lore, and interactive devices
- [ ] Add resources, recipes, and first crafting loops
- [ ] Add doors, locks, keys, switches, and simple puzzle mechanics
- [ ] Define rank, access, faction, or reputation hooks where useful

#### Epic MUD-8 - Multi-Character Roster and Realm Economies
- [ ] Add one free starter character per realm
- [ ] Add shared paid slot pool across all realms
- [ ] Add character roster selection before world entry
- [ ] Add character create/delete flows with slot recovery rules
- [ ] Add per-character currency balances
- [ ] Add Patreon extra-slot add-on support at `$5/month`
- [ ] Define medieval coin-and-gem economy rules
- [ ] Define sci-fi credit economy rules
- [ ] Enforce no cross-realm wealth, item, or character transfer
- [ ] Add per-character roleplay stats and skill progression rules

#### Epic MUD-9 - Chat Identity and AI Companions
- [ ] Make chat identity fully character-scoped rather than account-scoped
- [ ] Add local, global, party, whisper, and faction channel models
- [ ] Prevent normal players from linking multiple characters back to one account
- [ ] Add character-scoped mute, block, report, and rate-limiting controls
- [ ] Define chat history persistence rules by channel type
- [ ] Add AI companion support as a slot-bound character model
- [ ] Add optional BYO OpenAI API key support for eligible companion users
- [ ] Add secure key storage, rotation, masking, and owner-only management
- [ ] Add player-controlled social vs solitary companion mode
- [ ] Decide AI disclosure policy for chat and trade surfaces
- [ ] Define online/offline concurrency rules for AI companions
- [ ] Define BYO usage limits, failure behavior, and kill-switch controls
- [ ] Add safety guardrails for AI social interaction and trade behavior

#### Epic MUD-10 - Integration and Launch
- [ ] Link the MUD work to the forum and persona plan pages
- [ ] Write launch checklist and rollout notes
- [ ] Add tests for core world actions and AI scheduling
- [ ] Verify logs, alerts, and dashboards before release

Links used by this section:
- [[MUD Server|MUD-Server]]
- [[MUD Maps and Realms|MUD-Maps-and-Realms]]
- [[MUD Realm Roadmap|MUD-Realm-Roadmap]]
- [[MUD Multi-Character System|MUD-Multi-Character-System]]
- [[MUD Chat and AI Companions|MUD-Chat-and-AI-Companions]]
- [[MUD Resources and Crafting|MUD-Resources-and-Crafting]]
- [[Forum AI Personas Plan|Forum-AI-Personas-Plan]]
- [[Community Personas System|Community-Personas-System]]
- [[Heartbeat Task Dispatch Architecture|Heartbeat-Task-Dispatch-Architecture]]
- [[Authentication and Identity|Authentication-and-Identity]]
- [[Forum System|Forum-System]]

### Epic 2 â€” Roles & Permissions
Establish the permission model that all subsequent features depend on.

- [ ] Revise `users.role` to `user` / `admin` only
- [ ] `user_roles` table â€” scoped context roles (`module`, `role`, `scope_id`)
- [ ] Middleware/helper for checking permissions in API endpoints
- [ ] Admin UI for assigning roles to users
- [ ] Role display in user profile and user menu

### Epic 3 â€” Forum System
Standard hierarchical community forum.

- [ ] DB schema: categories, forums, threads, posts, votes
- [ ] Forum API endpoints (CRUD for all levels)
- [ ] Forum UI: category listing, forum listing, thread listing, thread view
- [ ] Markdown rendering in posts
- [ ] Thread actions: pin, lock (moderator)
- [ ] Post actions: edit, delete, upvote, mark as answer
- [ ] Moderator scoped role assignment
- [ ] Anonymous read access

### Epic 4 â€” Blog System
Editorial publishing platform for long-form articles.

- [ ] DB schema: sections, articles, tags, comments, media
- [ ] Blog API endpoints (CRUD, publish workflow)
- [ ] Markdown editor with live preview
- [ ] Image upload to S3 and embed
- [ ] Draft â†’ Submitted â†’ Published workflow
- [ ] Blog UI: section listing, article listing, article view, editor
- [ ] Comment system (registered users)
- [ ] Author and Editor scoped roles
- [ ] Chart/visualization embedding from data tools (stretch)

### Epic 5 â€” Papers Tool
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

### Epic 6 â€” S3 Media Storage
Shared infrastructure for image and file uploads used by Blog and Papers.

- [ ] S3 bucket provisioning and IAM configuration
- [ ] Upload API endpoint (presigned URLs or server-side proxy)
- [ ] Media management (list, delete)
- [ ] Integration with Blog and Papers editors

### Epic 7 â€” User Profiles & Social
Basic social layer for the registered user community.

- [ ] User profile page (display name, bio, avatar, pronouns, location)
- [ ] Avatar upload (S3)
- [ ] Public profile view
- [ ] Activity feed (posts, articles, papers published)

### Epic 8 â€” Admin Console
Tools for system administrators to manage the platform.

- [ ] User management (list, search, ban, role assignment)
- [ ] Content moderation queue
- [ ] System health and usage metrics

### Epic 9 Ã¢â‚¬â€ Semantic Graph Preprocessing and Retrieval
Establish a local semantic preprocessing layer that structures incoming text before any external generative model call.

- [ ] Define the local ingestion record model for diagnostics, MUD, forum, and blog sources
- [ ] Add chunking and tokenization pipeline with provenance preservation
- [ ] Complete Phase 2 local embeddings runtime in F# with ONNX execution
- [ ] Enable `pgvector` and persist `384`-dimension chunk embeddings in PostgreSQL
- [ ] Add nearest-neighbor semantic retrieval with cosine-distance queries
- [ ] Wire vector retrieval into analyst, forum, and blog indexing surfaces
- [ ] Add lexical dispersion scoring for polysemy detection
- [ ] Split overloaded tokens into distinct semantic identifiers when dispersion thresholds are exceeded
- [ ] Define heterogeneous graph schema for document, chunk, semantic, and token nodes
- [ ] Add local graph insertion, update, and weighting logic
- [ ] Implement dual-stage query preprocessing for strong co-occurrence retrieval and weak-link isolated sweep
- [ ] Emit minimized context packets for external model calls
- [ ] Integrate retrieval with Djehuti diagnostics, MUD systems, and community content surfaces
- [ ] Measure latency, prompt-size reduction, and retrieval quality against the current direct-context approach

**Phase 2 spec:** [[Semantic Graph Phase 2: Local Embeddings and Storage|Semantic-Graph-Phase-2-Local-Embeddings-and-Storage]]

**Status update:** The practical Phase 2 foundation is already in place in code, including local embeddings, vector storage, retrieval, semantic split proposal generation, admin preview/apply tooling, audit history, worker visibility, and manual automation triggering.

**Next execution wave:**

- [ ] Add query-session state and trajectory observables for multi-turn retrieval
- [ ] Add drift-coupled thresholding for semantic split sensitivity
- [ ] Add curvature-aware weighting for co-occurrence traversal
- [ ] Add torsion/stability-triggered isolated recovery routing
- [ ] Add a multi-turn evaluation harness for trajectory-aware retrieval

**Trajectory-aware roadmap:** [[ISD LiteSemRAG Coupling Roadmap|ISD-LiteSemRAG-Coupling-Roadmap]]

---

## Architecture Notes

- **Roles**: System roles (`user`, `admin`) on `users.role`; context roles via `user_roles (user_id, module, role, scope_id)`
- **Media**: All uploads go to S3; only URLs stored in DB
- **AI**: Papers tool AI agent shares the same model and tool infrastructure as the existing analyst
- **Anonymous access**: Read endpoints require no auth; write endpoints require valid JWT

See [[System Architecture]], [[Authentication and Identity]], [[Forum System]], [[Blog System]], [[Papers Tool]], [[Semantic Graph Preprocessing Engine]], [[Semantic Graph Phase 2: Local Embeddings and Storage|Semantic-Graph-Phase-2-Local-Embeddings-and-Storage]].
