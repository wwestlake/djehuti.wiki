# AI Provider Strategy (cross-tool)

**Status: confirmed direction, 2026-07-18.** This is the standard AI backend model for every Djehuti tool (DjeLab, Djehuti Teacher, Djehuti Architect, and any future tool) — not something each tool designs separately. If a new tool needs AI, it follows this model rather than inventing its own.

## The three tiers

A user is never required to have an API key or a paid account. Every tool offers the same three options, in this priority order for a first-run/automatic experience, but all three remain directly selectable at any time:

1. **WebLLM (primary, free, no key, no setup)** — a small model runs directly in the browser via WebLLM/WebGPU. The model file itself (currently Qwen2.5-0.5b, ~265 MB) is hosted on S3 and delivered via CDN — see [[DjeLab S3 Migration Infrastructure|DjeLab-S3-Migration-Infrastructure]] for the bucket layout and delivery path. The browser downloads and caches it once. **Known limitation: requires WebGPU support, so it doesn't work on older browsers** (confirmed firsthand — this is why the fallback tiers below exist, not a hypothetical edge case).
2. **Ollama (local, free, no key, requires one-time setup)** — if WebLLM is unavailable or fails, the user can run a local Ollama server for free. This is always offered as a direct choice, not only as a fallback suggestion after WebLLM fails.
3. **BYOK — Bring Your Own Key (cloud, always available)** — the user supplies their own API key for a major provider and pays that provider directly. Keys are stored client-side only and never touch Djehuti's servers. OpenAI is the officially tested/supported provider; other providers (Anthropic, Google Gemini, Mistral) are accepted for user convenience but treated as best-effort/placeholder until specifically tested — see [[DjeLab Multi-Provider API Keys|DjeLab-MultiProvider-APIKeys]] for the provider abstraction and key-storage design.

## How the tiers connect

- **Automatic path:** WebLLM is attempted first, silently. If it fails, a decision-tree guidance engine (design: [[DjeLab Helper System Architecture|DjeLab-HelperSystem-Architecture]]) surfaces plain-language guidance offering Ollama setup or BYOK setup — never a dead-end error.
- **Manual path:** a provider selector lets a user pick WebLLM / Ollama / a specific BYOK provider directly at any time, independent of whether WebLLM happened to work.
- **No tier is mandatory.** A user with no technical setup and no API key still gets a working experience via WebLLM, provided their browser supports WebGPU. A user whose browser can't run WebLLM is never stuck — they're guided to Ollama (still free) or BYOK.

## Applies to

- **DjeLab** — original implementation of this pattern.
- **Djehuti Teacher** — adopted the same pattern.
- **Djehuti Architect** — adopts this same pattern; this resolves the "BYOK scope" open question on [[Djehuti Architect|Djehuti-Architect]]. Architect's AI (source-code scanning, diagram generation) uses the same WebLLM → Ollama → BYOK model as every other tool, not a separate scheme. Whether a tiny local WebLLM model is actually *capable enough* for code-scanning tasks (vs. needing a larger BYOK/Ollama model for that specific workload) is a separate, still-open implementation question — the provider *strategy* is settled; per-task model-capability requirements are not.
- **Djehuti Cyberscope AI+ — not yet migrated, on the roadmap (2026-07-18).** Today the embedded analyst uses a single server-held `OPENAI_API_KEY` (see [[AI Connections]]) — the operator pays for all usage; there's no WebLLM, no Ollama, no user-supplied key. This is a confirmed direction, not yet built: move the analyst to this same three-tier model. Tracked as two separate roadmap items (may be sequenced or done together): "Move Djehuti Cyberscope AI+ analyst to full BYOK" and "Redesign Djehuti Cyberscope AI+ as Blazor WebAssembly" (Cyberscope is currently a React 19 + Vite + TypeScript SPA — `src/Djehuti.Dashboard` — the one tool not on the shared Blazor stack DjeLab/Teacher/Architect all use).
- Any future Djehuti tool needing AI should follow this same three-tier model.

## Prior art (tool-specific implementation detail)

These were originally written for DjeLab/Teacher and contain the concrete design (classes, storage keys, UI mockups) behind the strategy above:

- [[DjeLab Helper System Architecture|DjeLab-HelperSystem-Architecture]] — condition/decision-tree engine that detects WebLLM failure and picks fallback guidance.
- [[DjeLab Multi-Provider API Keys|DjeLab-MultiProvider-APIKeys]] — provider abstraction, per-provider key storage, provider selector UI.
- [[DjeLab S3 Migration Infrastructure|DjeLab-S3-Migration-Infrastructure]] — where the WebLLM model file lives (S3) and how it's delivered (CDN).
