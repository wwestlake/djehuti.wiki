# Djehuti Architect (DjeArch)

**Status: design in progress.** Two commits of scaffold/first-feature exist on `develop` (not yet merged to `main`). This page captures decisions made so far so work can pick back up without re-deriving them.

## What this is

A web-based technical architecture design tool. The distinguishing idea: an AI reads a codebase and produces the architecture views itself, rather than a human hand-authoring a model and the tool just rendering it. BYOK (bring your own AI provider key) is built in for this, following the same pattern as [[Djehuti Teacher|Djehuti-Teacher]].

Underlying principle carried from the existing scaffold: diagrams and documentation are always **generated views of a single source-of-truth model**, never hand-maintained separately.

## Confirmed so far

- **Shell:** Blazor WebAssembly (`Djehuti.Architect` project), same architecture family as DjeLab/Teacher.
- **Data model** (`Models/ArchitectureModel.cs`) — deliberately coarse, container-level shape:
  - `ArchitectureComponent` — a module/service/library/external system/database/UI node. Nests via `ParentId` (the same list serves as both container view and component view at different depths).
  - `ArchitectureConnection` — a directed relationship between two components (calls/reads/writes/publishes/subscribes/depends-on), with optional protocol.
  - `DeploymentNode` — a place components run (server/container/region), also nests via `ParentId`.
  - `ArchitectureModel` — name, description, schema version, the three lists above, `GeneratedAt`, and `SourceRepository` (a local path or GitHub URL — present in the schema already, but nothing populates it yet).
- **Diagram generation** (`Services/MermaidGenerator.cs`) — pure projection: model → Mermaid C4Container text → rendered SVG. Verified live in-browser against a hand-authored sample model of djehuti's own architecture. Sanitizes ids/labels since they're expected to eventually come from AI-generated or repo-derived data, not just hand-typed JSON. Scoped to the container view only so far — no actor/person element yet (the model has no end-user concept, and reading a repo alone can't discover "the user" from source).
- Every model built so far is hand-authored in `Services/SampleModels.cs` — no AI generation, no persistence, exist yet.

## Resolved: AI provider strategy

**BYOK scope is settled (2026-07-18): Architect uses the standard cross-tool [[AI Provider Strategy|AI-Provider-Strategy]]**, not a bespoke scheme. WebLLM first (free, no key, browser-only — fails on older browsers/no WebGPU), Ollama as a free local fallback/direct choice, BYOK (OpenAI officially supported, other providers best-effort) always available. Whether the small local WebLLM model is actually capable enough for code-scanning tasks specifically (vs. needing to steer users toward Ollama/BYOK for that workload) is still open — see below.

## Open questions (unresolved — do not assume answered)

- **How does the AI get the source code?** Candidates: paste a GitHub repo URL and clone/read server-side, upload a zip through the browser, or direct filesystem/git access on the server (as Cyberscope already has for its own analysis). Could be more than one over time — which comes first?
- **Class diagrams need a schema the current model doesn't have.** `ArchitectureComponent`/`ArchitectureConnection` are container-level only — no classes, fields, methods, inheritance, or interface implementation. One unified model spanning both container and class-level detail, or a separate deeper-zoom model that only populates when a specific component is drilled into?
- **What "a language built in to help it build architecture" means, precisely.** Two live interpretations, not yet disambiguated with the user:
  - (a) the AI is given a set of tools to explore a codebase interactively (list files, read a file, search for a symbol) so it can navigate a large repo instead of needing the whole thing dumped into one prompt — reuses the BYOK plumbing from Teacher; or
  - (b) an actual architecture description language (in the spirit of Structurizr's DSL) that the AI writes to as its output format, distinct from the tool-access question entirely.
- **Whether WebLLM's small local model is viable for code-scanning specifically.** The AI Provider Strategy is settled at the cross-tool level, but code-scanning/diagram-generation is a heavier reasoning task than DjeLab/Teacher's existing WebLLM use cases — may need to lean on Ollama/BYOK more heavily for this particular feature. Not yet decided.

## Not yet designed

- Persistence: no save/load, no API endpoint, no database table. Every model today is an in-memory C# object. The original scaffold commit called this "storage format refinement," ordered after diagrams/UI (done) and before industry-format export — never elaborated beyond that phrase.
- Additional diagram/view types beyond C4 container (class, sequence, deployment diagrams — "et al").
- Deployment path/URL prefix and the corresponding deploy-workflow entry (DjeLab is `/math/`, Teacher is `/learn/`, Dashboard is `/djehuti/` — Architect's prefix not yet chosen).
- Industry-format export (mentioned in the original roadmap note, no detail on target formats).
