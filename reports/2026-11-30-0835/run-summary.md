# Run summary — 2026-11-30-0835

Check: format only (`formats/FORMAT.MD`). Docs checked: 36. Passed: 7. Failed: 29.
No doc has `doc_type` frontmatter, so every doc has an **Add doc type** ticket.
`DOCUMENTED_FEATURES.md` was not available; goals came from each doc and the 2026-11-25-0828 reports.

| Doc | Doc type | Format check | Report |
|---|---|---|---|
| `docs/shared/configure-git-for-code-capsules.md` | How-to guide | fail | shared/format-configure-git-for-code-capsules.md |
| `docs/shared/connect-github.md` | How-to guide | fail | shared/format-connect-github.md |
| `docs/shared/create-a-discord-bot.md` | How-to guide | fail | shared/format-create-a-discord-bot.md |
| `docs/shared/create-a-space.md` | How-to guide | pass | shared/format-create-a-space.md |
| `docs/shared/create-an-account.md` | How-to guide | fail | shared/format-create-an-account.md |
| `docs/shared/fork-a-demo-repo.md` | How-to guide | fail | shared/format-fork-a-demo-repo.md |
| `docs/products/frontend-capsule/deploy.md` | Explanation | pass | products/frontend-capsule/format-deploy.md |
| `docs/products/frontend-capsule/container/deploy.md` | How-to guide | fail | products/frontend-capsule/container/format-deploy.md |
| `docs/products/frontend-capsule/static/deploy.md` | How-to guide | fail | products/frontend-capsule/static/format-deploy.md |
| `docs/frontend/static-html.md` | How-to guide | pass | frontend/format-static-html.md |
| `docs/platform/billing/how-do-i-change-my-billing-details.md` | How-to guide | pass | platform/billing/format-how-do-i-change-my-billing-details.md |
| `docs/platform/capsules/health-checks.md` | How-to guide | fail | platform/capsules/format-health-checks.md |
| `docs/full-stack/index.md` | Explanation | pass | full-stack/format-index.md |
| `docs/agentic-automation/index.md` | Explanation | pass | agentic-automation/format-index.md |
| `docs/backend/node.js/express.js.md` | How-to guide | pass | backend/node.js/format-express.js.md |
| `docs/backend/node.js/node.js-discord-bot.md` | How-to guide | fail | backend/node.js/format-node.js-discord-bot.md |
| `docs/backend/python/python-discord-bot.md` | How-to guide | fail | backend/python/format-python-discord-bot.md |
| `docs/database/mysql/django-+-mysql.md` | How-to guide | fail | database/mysql/format-django-+-mysql.md |
| `docs/tutorials/build-a-mern-job-board.md` | Tutorial | fail | tutorials/format-build-a-mern-job-board.md |
| `docs/tutorials/build-a-slackbot-with-node.js-to-monitor-your-applications.md` | Tutorial | fail | tutorials/format-build-a-slackbot-with-node.js-to-monitor-your-applications.md |
| `docs/products/docker-capsule/configure.md` | How-to guide | fail | products/docker-capsule/format-configure.md |
| `docs/products/docker-capsule/scale.md` | How-to guide | fail | products/docker-capsule/format-scale.md |
| `docs/products/docker-capsule/git/deploy.md` | How-to guide | fail | products/docker-capsule/git/format-deploy.md |
| `docs/products/agent-capsule/configure.md` | How-to guide | fail | products/agent-capsule/format-configure.md |
| `docs/products/agent-capsule/scale.md` | How-to guide | fail | products/agent-capsule/format-scale.md |
| `docs/products/wordpress-capsule/scale.md` | How-to guide | fail | products/wordpress-capsule/format-scale.md |
| `docs/products/storage-capsule/logs.md` | How-to guide | fail | products/storage-capsule/format-logs.md |
| `docs/products/alerting.md` | How-to guide | fail | products/format-alerting.md |
| `docs/products/database-capsule/documentdb/configure.md` | How-to guide | fail | products/database-capsule/documentdb/format-configure.md |
| `docs/products/database-capsule/documentdb/deploy.md` | How-to guide | fail | products/database-capsule/documentdb/format-deploy.md |
| `docs/products/database-capsule/mongodb/monitor.md` | How-to guide | fail | products/database-capsule/mongodb/format-monitor.md |
| `docs/products/database-capsule/mongodb/versions.md` | Reference | fail | products/database-capsule/mongodb/format-versions.md |
| `docs/products/database-capsule/mongodb/versions/upgrades/7-0-to-8-0.md` | How-to guide | fail | products/database-capsule/mongodb/versions/upgrades/format-7-0-to-8-0.md |
| `docs/products/database-capsule/postgresql/backups.md` | How-to guide | fail | products/database-capsule/postgresql/format-backups.md |
| `docs/products/database-capsule/postgresql/logs.md` | How-to guide | fail | products/database-capsule/postgresql/format-logs.md |
| `docs/products/database-capsule/redis/configure.md` | How-to guide | fail | products/database-capsule/redis/format-configure.md |

## Shared page tickets (pick up first)
- `shared-create-a-github-account`
- `shared-create-a-discord-account`
- `shared-deploy-a-docker-capsule` (possible duplicate of `shared-create-a-docker-capsule`)
- `shared-create-a-docker-capsule`
- `shared-create-an-agent-capsule`
- `shared-create-a-wordpress-capsule`
- `shared-create-a-persistent-storage-capsule`
- `shared-create-a-documentdb-capsule`
- `shared-create-a-redis-capsule`
- `shared-create-a-mongodb-capsule`
- `shared-back-up-a-mongodb-database`
- `shared-create-a-postgresql-capsule`

## Notes
- Stray `*-E` files (sed backups) exist in `docs/` and were ignored.
