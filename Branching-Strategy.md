# Branching Strategy

Djehuti uses a three-tier branching model: feature branches feed into `develop`, which releases to `main` via a reviewed pull request.

---

## Branch Tiers

| Branch | Purpose | Deploys? |
|--------|---------|----------|
| `main` | Production — always stable | Yes — auto on merge |
| `develop` | Integration — accumulates reviewed features | No |
| `feature/*` `fix/*` `chore/*` | Individual work items | No |

---

## Naming Conventions

All branches are cut from `develop` and merge back into `develop` via PR.

| Prefix | Use for | Example |
|--------|---------|---------|
| `feature/` | New capabilities | `feature/live-lab-streaming` |
| `fix/` | Bug fixes | `fix/tour-async-state` |
| `chore/` | Tooling, deps, config, docs | `chore/update-driver-js` |
| `refactor/` | Code restructuring, no behavior change | `refactor/extract-chart-components` |
| `experiment/` | Exploratory spikes — may never merge | `experiment/phase-space-webgpu` |

Use lowercase kebab-case. Append an issue number if useful: `feature/data-driven-tours-42`.

---

## Day-to-Day Workflow

```bash
# Start new work
git checkout develop
git pull origin develop
git checkout -b feature/my-thing

# Push and open a PR into develop
git push -u origin feature/my-thing
gh pr create --base develop --title "feat: my thing" --body "..."
```

---

## Release Process

When `develop` has a stable set of features ready to ship:

1. Open a PR from `develop` to `main` on GitHub
2. Title it with the release intent: `Release: tour narration + AWS deploy`
3. Review the diff, approve and merge
4. GitHub Actions deploys automatically to https://kwestkarz.com/djehuti

**Never push directly to `main`.** Branch protection enforces a required PR review.

---

## Hotfixes

For urgent production fixes that cannot wait for the next `develop` cycle:

```bash
git checkout main
git pull origin main
git checkout -b fix/critical-thing
git push -u origin fix/critical-thing
gh pr create --base main --title "fix: critical thing"
```

After merging to `main`, back-merge into `develop`:

```bash
git checkout develop
git merge main
git push origin develop
```
