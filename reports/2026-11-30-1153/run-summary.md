# Run summary: 2026-11-30-1153

- Scope: the 14 features in `cc-site/DOCUMENTED_FEATURES.MD`, run on the `docs-format-check-2026-11-30-1133` branch, which includes the ticket fixes from the previous run (commit 571a089).
- Mode: code and docs only. No browser, no sign-in. Browser testing was skipped, as you asked.
- Code repo for the code check: `cc-site/create-content` (temporary test path). That folder holds a small content app and has almost no Code Capsules platform terms, so most claims come back `not found`. Treat the code results as a test of the pipeline, not as a product check.

## Results

| Feature | Doc | Doc type | Format check | Code check | Reports |
|---|---|---|---|---|---|
| Host an Angular Application | `docs/frontend/angular.md` | how-to | pass | fail | `frontend/code-angular.md` |
| Host a Next.js Application | `docs/frontend/next.js.md` | how-to | pass | fail | `frontend/code-next.js.md` |
| Deploy a Docker Capsule | `docs/products/docker-capsule/deploy.md` | how-to | pass | fail | `products/docker-capsule/code-deploy.md` |
| Deploy a Dockerfile From Git | `docs/products/docker-capsule/git/deploy.md` | how-to | pass | pass | none |
| Deploy an Existing Docker Image | `docs/products/docker-capsule/image/deploy.md` | how-to | pass | pass | none |
| Docker Container Hosting | `docs/products/docker-capsule/index.md` | reference | pass | not applicable | none |
| Docker Container Runtime Requirements | `docs/products/docker-capsule/container-requirements.md` | how-to | fail | not run | `products/docker-capsule/format-container-requirements.md` |
| Configure a Docker Container | `docs/products/docker-capsule/configure.md` | how-to | fail | not run | `products/docker-capsule/format-configure.md` |
| Scale a Docker Container | `docs/products/docker-capsule/scale.md` | how-to | pass | pass | none |
| Monitor a Docker Container | `docs/products/docker-capsule/monitor.md` | how-to | pass | pass | none |
| View Logs for a Docker Container | `docs/products/docker-capsule/logs.md` | how-to | pass | pass | none |
| Manage Docker Container Deployments | `docs/products/docker-capsule/deployments.md` | how-to | pass | pass | none |
| Build and Auto-Deploy a Dockerfile From Git | `docs/products/docker-capsule/git/builds.md` | how-to | pass | fail | `products/docker-capsule/git/code-builds.md` |
| Keep a Deployed Docker Image Up to Date | `docs/products/docker-capsule/image/updates.md` | how-to | pass | fail | `products/docker-capsule/image/code-updates.md` |

Totals:
- Format check: 12 pass, 2 fail (container requirements, configure).
- Code check: 6 pass, 5 fail. Two guides were not run because they failed the format check.
- Pass-only report files were deleted, per the rule that a report exists only for a failure or a ticket.

## Notes

- Shared-page and link checks were not repeated in this run. The docs site build from the previous run reported no broken links from `docs/`.
- The code-check failures are mostly `not found` claims against the `create-content` folder, because it does not contain the platform UI. Re-run once the real code repo path is set.
