# Pull Request Guidelines

All code changes enter the codebase through pull requests.

---

## Target Branch

| Your PR goes into | When |
|-------------------|------|
| `develop` | All normal feature, fix, chore, and refactor work |
| `main` | Release PRs only (from `develop`) or hotfixes |

**Never open a PR directly into `main` for feature work.**

---

## PR Title Format

`<type>: <short description>`

| Type | Use for |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `chore` | Tooling, deps, config |
| `refactor` | Restructuring without behavior change |
| `docs` | Documentation only |
| `perf` | Performance improvement |

Examples:
- `feat: data-driven ISD tour narration`
- `fix: tour not firing due to async state`
- `chore: update driver.js to 1.4`

---

## PR Body Template

```markdown
## What
- Brief bullet describing the change

## Why
Motivation or link to issue.

## Verify
1. Steps to confirm the change works
```

---

## Review Process

- PRs into `develop` require 1 approving review
- PRs into `main` (releases) require 1 approving review
- The repository owner can self-approve
- Automated deploy to production fires automatically on merge to `main`

---

## Forking vs Branching

**Core contributors** with write access: branch directly in the repo following the [[Branching Strategy#naming-conventions|naming conventions]].

**External contributors**: fork the repo, make your changes on a branch in your fork, then open a PR from `your-fork:feature/thing` into `wwestlake/djehuti:develop`.
