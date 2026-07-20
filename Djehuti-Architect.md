# Djehuti Architect

**Status: Foundation complete, AI integration next.**

Architect is a web-based technical architecture design tool where AI reads a codebase and auto-generates architecture models and diagrams. The core infrastructure (projects, persistence, model editor, diagram generation) is complete and deployed to `/architect/` on lagdaemon.com.

## What This Is

The distinguishing idea: an AI reads a codebase and produces architecture views itself, rather than a human hand-authoring a model and the tool just rendering it. BYOK (bring your own AI provider key) is built in, following the same pattern as [[Djehuti Teacher|Djehuti-Teacher]].

**Underlying principle:** Diagrams and documentation are always **generated views of a single source-of-truth model**, never hand-maintained separately.

## Architecture & Implementation

### Shell & Tech Stack

- **Frontend:** Blazor WebAssembly (`Djehuti.Architect` project), same architecture family as DjeLab/Teacher
- **Deployment:** Served at `lagdaemon.com/architect/` (deployed 2026-07-20)
- **Auth:** Requires user sign-in; features gated by Patreon tier

### Data Model

**`Models/ArchitectureModel.cs`** — deliberately coarse, container-level:

- **`ArchitectureComponent`** — a system node (module, service, library, external system, database, UI). Supports nesting via `ParentId` to build hierarchical container views
- **`ArchitectureConnection`** — directed relationship between components (calls, reads, writes, publishes, subscribes, depends-on), with optional protocol field
- **`DeploymentNode`** — a runtime location (server, container, region, Kubernetes cluster). Also supports nesting via `ParentId`
- **`ArchitectureModel`** — metadata (name, description, schema version, lists of components/connections/nodes, generated timestamp, source repository URL)

### Persistence

**Already built — both tiers working:**

- **Free tier:** Local browser storage. Models live as JSON in browser memory, can be downloaded as `.json` files. Browser-scoped — not saved to servers
- **Paid tier (Patreon):** Cloud projects backed by S3. Accessed via [[ArchitectApiClient]] which handles authentication, project creation, file CRUD, and multi-file workspaces
- **Format:** Models serialize to JSON with controlled schema via `Services/ModelJson.cs`

### Project & File Management

**`Pages/Projects.razor`** — project listing & creation:
- Create/list/delete projects
- Free users: "Start a local project" or upload a previously-downloaded JSON file
- Paid users: create cloud projects (S3-backed)
- Projects can contain multiple model files

**`Pages/ProjectWorkspace.razor`** — edit a single project:
- Create/open/delete model files (JSON)
- Edit model and see live diagram preview
- Save changes (auto-save for local, explicit save for cloud)
- Download projects (local tier)

### Model Editing & Diagram Generation

**`Components/ModelEditor.razor`** — CRUD interface for model data:
- Add/edit/remove components with full property editing (Id, Name, Kind, Technology, Description, ParentId)
- Add/edit/remove connections with from/to component selection
- Add/edit/remove deployment nodes
- **Live preview:** Changes instantly regenerate diagram below

**`Services/MermaidGenerator.cs`** — pure projection logic:
- Converts `ArchitectureModel` → Mermaid C4Container DSL → SVG
- Sanitizes IDs/labels (prepared for AI-generated content)
- Currently scoped to container view only (no actor/person elements)
- Gracefully handles empty models (waits for first component before rendering)

### AI Provider Strategy

**Resolved (2026-07-18): Uses standard cross-tool [[AI Provider Strategy|AI-Provider-Strategy]]**
- WebLLM first (free, browser-only, no key)
- Ollama as free local fallback
- BYOK OpenAI (other providers best-effort)
- **Note:** Code-scanning may require heavier models than WebLLM — Ollama/BYOK likely needed for larger repos

## What's Complete ✅

- ✅ Projects & persistence (free tier: local JSON; paid tier: S3 cloud)
- ✅ Manual model editing UI (components, connections, deployment nodes)
- ✅ Live Mermaid C4Container diagram preview
- ✅ Model serialization/deserialization
- ✅ Deployment pipeline integrated (builds & deploys with main system)
- ✅ Navigation link added to Tools menu

## Next Priorities

### 1. Code Repository Reading (Critical)

**How does the AI get source code?** Pick one for MVP:
- **(a) GitHub URL input:** User pastes repo URL → backend clones & reads → passes to AI
- **(b) ZIP upload:** User uploads `.zip` file → backend extracts & indexes → passes to AI
- **(c) Direct filesystem:** Direct access to local repo (like Cyberscope uses)

Currently: No implementation. Needs endpoint design + file handling.

### 2. AI Integration for Model Generation

Wire the [[AI Provider Strategy|AI-Provider-Strategy]] (WebLLM/Ollama/BYOK) to:
- Accept source code/repo structure
- Generate `ArchitectureModel` JSON
- Populate `SourceRepository` field in model
- Show progress during analysis (large repos take time)

### 3. Class Diagrams

Current model is container-level only. Need:
- Extended schema: `ArchitectureClass` (name, fields, methods, inheritance, interfaces)
- Relationship: Classes belong to Components
- New diagram type: Mermaid Class diagram generator
- **Decision needed:** One unified model (components + classes) or nested detail model?

### 4. Deployment Node Assignments

Line 94 in `ModelEditor.razor`: "not editable here yet — coming with the deployment-diagram view"
- Link which components run on which deployment nodes
- Generate deployment diagram view

### 5. Additional Diagram Types

- **Sequence diagrams** — for interaction flows
- **Deployment diagrams** — component-to-node mapping
- **Context diagram** — system-level view with actors/users (requires model extension for actor concept)

### 6. Industry-Format Export

- Structurizr DSL
- PlantUML
- SVG/PNG download
- C4 JSON (Structurizr's format)

## Known Limitations

- No end-user/actor concept in the model (deployment nodes are places, not people)
- Only C4Container diagrams (no other view types)
- No class-level detail
- Deployment nodes exist but aren't connected to component assignments
- No code-repository integration yet

## API & Backend

- **Endpoint prefix:** `/api/architect/` (handled by [[ArchitectApiClient]])
- **Models:** Project metadata, file listing, file content CRUD
- **Auth:** Bearer token from [[Authentication-and-Identity]], scoped to user

## Files to Know

| File | Purpose |
|------|---------|
| `Models/ArchitectureModel.cs` | Core data schema |
| `Services/MermaidGenerator.cs` | Model → Mermaid C4Container projection |
| `Services/ArchitectApiClient.cs` | Cloud project API client |
| `Services/LocalProjectStore.cs` | Browser-local storage |
| `Components/ModelEditor.razor` | CRUD UI for model data |
| `Pages/ProjectWorkspace.razor` | File/model editing interface |
| `Pages/Projects.razor` | Project listing & creation |

## Links

- [[Application-Accounts]] — App context registration for semantic search (other tools use this; Architect doesn't yet)
- [[AI-Provider-Strategy]] — Cross-tool BYOK/WebLLM/Ollama strategy (settled; ready to wire in)
- [[DjeLab]] — Similar BYOK pattern (reference implementation)
- [[Djehuti-Teacher]] — Another BYOK app (reference for architecture)
