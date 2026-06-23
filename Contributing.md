# Contributing to Djehuti

Thank you for your interest in contributing. Djehuti is a research-grade tool for measuring and visualizing LLM conversation dynamics using Information Space Dynamics (ISD) theory.

---

## Before You Start

- Read the [[Application Overview]] to understand what Djehuti is and what it is not
- Read the [[Branching Strategy]] — all work flows through feature branches into `develop`
- Open an issue or discussion first for significant changes

---

## Setting Up Locally

**Prerequisites:** .NET 9 SDK, Node.js 22+, OpenAI API key

```bash
git clone https://github.com/wwestlake/djehuti.git
cd djehuti
git checkout develop

# Start the API
cd src/Djehuti.Api
OPENAI_API_KEY=your-key dotnet run

# In another terminal, start the dashboard
cd src/Djehuti.Dashboard
npm install
npm run dev
```

Dashboard runs at http://localhost:5173. API runs at http://localhost:5008.

---

## Making a Contribution

1. **Fork** the repository on GitHub
2. **Create a branch** off `develop` following the [[Branching Strategy#naming-conventions|naming conventions]]
3. **Make your changes** — keep commits focused
4. **Test** — verify your change works end-to-end locally
5. **Open a PR** into `develop` — see [[Pull Request Guidelines]]

---

## What We Welcome

- Bug fixes with clear reproduction steps
- New measurement visualizations grounded in ISD theory
- Improvements to the analyst AI prompt and tour narration quality
- Performance improvements with benchmarks
- Documentation improvements

## What We Will Decline

- Changes that break the pure-observability constraint
- UI changes without a clear functional motivation
- Speculative features without a corresponding issue or discussion

---

## Code Style

- F# backend: follow existing module patterns, keep functions pure where possible
- TypeScript/React: functional components, typed props
- No comments explaining *what* code does — only *why* when non-obvious

---

## Questions

Open a [GitHub Discussion](https://github.com/wwestlake/djehuti/discussions) for questions about theory, architecture, or direction. Use [Issues](https://github.com/wwestlake/djehuti/issues) for bugs and concrete feature requests.
