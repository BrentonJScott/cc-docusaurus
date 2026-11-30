# Run summary: 2026-11-30-1133

- Scope: format check for the 14 features in `cc-site/DOCUMENTED_FEATURES.MD` (Angular, Next.js, and the Docker Capsule guides).
- Mode: code and docs only. No browser, no sign-in to test-platform.codecapsules.io.
- Code check: not run. No guide passed the format check, and `formats/CODE_COMPARE.md` says only passing How-to guides and Tutorials go to it. The code repo path was set to `cc-site/create-content` as a temporary test path.

## Results

| Feature | Doc | Doc type | Format check | Code check | Format report |
|---|---|---|---|---|---|
| Host an Angular Application | `docs/frontend/angular.md` | how-to | fail | not run | `frontend/format-angular.md` |
| Host a Next.js Application | `docs/frontend/next.js.md` | how-to | fail | not run | `frontend/format-next.js.md` |
| Deploy a Docker Capsule | `docs/products/docker-capsule/deploy.md` | how-to | fail | not run | `products/docker-capsule/format-deploy.md` |
| Deploy a Dockerfile From Git | `docs/products/docker-capsule/git/deploy.md` | how-to | fail | not run | `products/docker-capsule/git/format-deploy.md` |
| Deploy an Existing Docker Image | `docs/products/docker-capsule/image/deploy.md` | how-to | fail | not run | `products/docker-capsule/image/format-deploy.md` |
| Docker Container Hosting | `docs/products/docker-capsule/index.md` | reference | fail | not applicable | `products/docker-capsule/format-index.md` |
| Docker Container Runtime Requirements | `docs/products/docker-capsule/container-requirements.md` | how-to | fail | not run | `products/docker-capsule/format-container-requirements.md` |
| Configure a Docker Container | `docs/products/docker-capsule/configure.md` | how-to | fail | not run | `products/docker-capsule/format-configure.md` |
| Scale a Docker Container | `docs/products/docker-capsule/scale.md` | how-to | fail | not run | `products/docker-capsule/format-scale.md` |
| Monitor a Docker Container | `docs/products/docker-capsule/monitor.md` | how-to | fail | not run | `products/docker-capsule/format-monitor.md` |
| View Logs for a Docker Container | `docs/products/docker-capsule/logs.md` | how-to | fail | not run | `products/docker-capsule/format-logs.md` |
| Manage Docker Container Deployments | `docs/products/docker-capsule/deployments.md` | how-to | fail | not run | `products/docker-capsule/format-deployments.md` |
| Build and Auto-Deploy a Dockerfile From Git | `docs/products/docker-capsule/git/builds.md` | how-to | fail | not run | `products/docker-capsule/git/format-builds.md` |
| Keep a Deployed Docker Image Up to Date | `docs/products/docker-capsule/image/updates.md` | how-to | fail | not run | `products/docker-capsule/image/format-updates.md` |

Totals: 14 run, 14 fail, 0 pass, 0 blocked. Each fail has a format report, and each report was checked for a fail result and at least one ticket.

## Common findings

- No guide has a `doc_type` in its frontmatter, so every guide has an **Add doc type** ticket.
- Shared pages that don't exist yet are referenced by several guides. The PR description lists them so they can be picked up first.

## Shared page tickets

| Ticket | Occurrences across format reports |
|---|---|
| `shared-create-an-account` | 9 |
| `shared-create-a-space` | 10 |
| `shared-create-a-docker-capsule` | 5 |
| `shared-configure-git-for-code-capsules` | 4 |
| `shared-fork-a-demo-repo` | 2 |
| `shared-container-requirements` | 2 |
| `shared-deploy-from-git` | 1 |
| `shared-deploy-from-image` | 1 |
