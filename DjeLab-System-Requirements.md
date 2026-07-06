# DjeLab System Requirements

This is the working requirements doc for DjeLab as a *system*, not just a language. See [[DjeLab DSL Language Reference|DjeLab-DSL-Language-Reference]] for the grammar/semantics of the language itself, and `research/DjeLab_Architecture_and_Specification_V2.md` (updated 2026-07-06 with the BYOK direction) for the original architecture spec this builds on. This doc exists to capture decisions reached through discussion before implementation, per the working style: confer first, build second.

## 1. What's already built (as of 2026-07-06)

- **Djehuti.DjeLab** (Blazor WebAssembly client), served at lagdaemon.com/math/, deployed through the standard static-build pipeline. Top nav with logo, mobile hamburger drawer, a page proving connectivity to Djehuti.Api.
- **Djehuti.DjeLab.Dsl** (F# class library): AST, FParsec-based parser, tree-walking evaluator. Arithmetic, booleans (with real short-circuit `&&`/`||`), `let`/`let rec` (recursion is the only repetition mechanism -- no loops exist in the grammar), lambdas, `if`/`then`/`else`, 1-D vectors with indexing, a small built-in math library (`sin cos tan sqrt abs exp ln floor ceil min max atan2 len pi e`). 101/101 tests passing, including recursion depth tests (factorial, fibonacci) that would catch a broken tie-the-knot implementation.
- Safe by construction: there is no expression form for file I/O, network access, reflection, or mutation anywhere in the grammar. This isn't a guardrail filtering dangerous constructs out of a general-purpose language -- the dangerous constructs simply have no representation.
- A bounded evaluation step budget (default 1,000,000 reductions) so a runaway recursive program fails with a clear error instead of hanging.

## 2. Not yet built

- Native tensors/matrices, complex numbers, explicit dimensional operators (element-wise vs. matrix), slicing.
- Namespaces/modules (see below).
- Storage (see below).
- The BYOK AI generation loop, the tool-calling layer (`search_math_references` + read/write/plot/run tools), the server-side AI-review + cost-estimate step, and the sandboxed execution backend.

## 3. System architecture decisions

### 3.1 Compilation is a real, separate step

Source text is parsed into an AST once ("compiled"); the AST itself becomes the artifact that matters from that point forward, not the source text. This is more than a caching optimization:

- **Provenance**: a stored, compiled AST is a durable, structurally-diffable record of a computation -- "what changed between run X and run Y" (an open question from the original Technical Analysis doc) becomes a real AST diff, not a vague notion.
- **Integrity**: if the AI-review step reviews and approves a compiled AST, and execution runs that exact same AST (not a re-parse of the original text), there is no gap where a parser inconsistency could let what runs differ from what was reviewed.
- **Backend independence**: the AST is not tied to one execution strategy. Today's tree-walking interpreter is the first backend; nothing prevents a later backend (a faster compiled path, or genuinely parallel execution -- e.g. mapping a solver across many initial conditions is embarrassingly parallel) from consuming the same AST without the language or the AI generation/review pipeline changing.
- **Memoization**: structurally comparable AST subtrees are a real strategy for the "now recompute only the affected branches" conversational-iteration workflow the Technical Analysis doc wanted.

### 3.2 Namespaces and modules

Flat built-in lookup (`sqrt`, `len`, ...) does not scale as the library grows to include vector higher-order functions (`map`/`reduce`/`filter`) and a solver library (`Solvers.rk4`, `Solvers.euler`). Namespaces are real values with dotted access (`Math.sqrt`), not a naming convention baked into flat string keys -- this also makes modules swappable (a DSL function can take "which solver" as a parameter, dependency-injection style, rather than hardcoding a call).

Two kinds of modules:
- **Native modules**: performance- and correctness-critical implementations written directly in F# (e.g. `Solvers.rk4`, `Solvers.euler`) -- same tier as today's built-ins, just organized and grown.
- **DSL-authored modules**: a standard library written in DjeLab itself (e.g. common vector helpers), compiled once and reused rather than every program re-deriving `dot` by hand.

Open questions, not yet decided:
- Module versioning, so a saved/compiled program referencing an older module version doesn't break as the library grows (reproducibility).
- Whether DSL-authored community/shared modules go through the same AI-review pipeline as user-submitted programs, or whether official/native modules are trusted by default. Leaning toward: yes, review applies uniformly, but not finalized.

### 3.3 Execution and security pipeline (from the architecture spec, reconciled with BYOK)

1. User's own AI (BYOK, client-side, their API key never reaches Djehuti's servers) generates DjeLab DSL source, grounded via a `search_math_references` tool call into Djehuti's existing LiteSemRAG semantic search (the DSL reference itself is indexed there under source type `djelab-dsl-reference` specifically so this tool call can retrieve it).
2. Source is compiled (parsed) server-side.
3. **Layer 1 (hard, structural)**: the grammar itself has no unsafe constructs -- nothing to guardrail against.
4. **Layer 2 (heuristic, advisory)**: Djehuti's own AI (its own budget, not the user's key) reviews the compiled AST for suspicious patterns the grammar wouldn't catch on its own (e.g. a data-dependent recursive blowup that's syntactically fine but practically expensive), and estimates likely compute cost/time, surfaced to the user as a heads-up ("this will likely exceed your free limit of X; compute beyond that is billed at Y per Z") before running.
5. **Layer 3 (hard enforcement)**: the sandbox itself enforces a real ceiling (wall-clock/CPU/memory) regardless of what Layer 2 estimated -- the AI's guess is advisory, never the actual limit.
6. Execution location (same-box sandboxed subprocess vs. infrastructure fully separate from production) is still an open decision -- revisit before building this layer.

## 4. Storage

Saving a program is **opt-in** -- running code never requires storing it. This is a distinct, explicit user action ("Save"), separate from the execute pipeline above.

- **What's stored**: source text and the compiled AST together, one saved-program record per save. Storing both is cheap at this scale (DSL programs are text, not images -- a rich saved program is plausibly a few KB, not MB, which is a very different storage-cost conversation than the earlier avatar/portrait S3 work) and preserves the integrity/provenance value of the compiled artifact.
- **S3 key structure**: `djelab/{userId}/{programId}`, keyed by the user's immutable account UUID, not username (usernames can change; the MUD portrait system already established this same reasoning for room UUIDs vs. room names).
- **Quota tracking**: a dedicated table (not reusing the generic `media` table, since saved programs are structured text/JSON meant for retrieval and re-execution, not display) with a `size_bytes` column per saved program, matching the pattern already used for the `media` table. Quota checks are `SUM(size_bytes) WHERE user_id = ...` against Postgres, not an S3 ListObjects call -- cheaper and consistent with how this project already tracks storage.
- **Tiering**: quota scales with the user's existing Patreon tier, following the exact same `tier -> number` mapping pattern already in production for MUD roster slots (`paidSlotsForTier`). Free tier can be comparatively generous given the text-scale storage cost. Exact per-tier numbers not yet decided.

## 5. Open questions / decisions still needed

- Per-tier storage quota numbers (free and paid).
- Same-box sandboxed execution vs. fully separate execution infrastructure.
- Module versioning scheme.
- Whether community/DSL-authored module review is mandatory or native modules are trusted by default.

## 6. Rough build order (once this doc is settled)

1. Namespace/module support in the DSL (real dotted-access values, not string-key sugar).
2. `Vector` module (map/reduce/filter) -- unblocks the ODE-across-initial-conditions pattern without a native solver yet.
3. `Solvers` native module (Euler, RK4).
4. Storage: saved-program table + S3 wiring + quota enforcement.
5. The BYOK generation loop + tool-calling layer in the Blazor client.
6. Server-side AI-review + cost-estimate endpoint.
7. Sandboxed execution backend (location TBD per open question above).
