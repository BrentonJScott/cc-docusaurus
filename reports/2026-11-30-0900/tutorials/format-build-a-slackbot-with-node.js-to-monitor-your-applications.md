# Format report: build-a-slackbot-with-node.js-to-monitor-your-applications.md

- **Run:** 2026-11-30-0900
- **Doc file:** `docs/tutorials/build-a-slackbot-with-node.js-to-monitor-your-applications.md`
- **Doc type:** Tutorial (`doc_type: tutorial` declared, matches the page)
- **Template:** `formats/tutorial_format.md`
- **Feature and goal:** Build a Monitoring Slackbot. Goal (from `## What you'll build`): a Node.js Express app on Code Capsules that posts a startup message to Slack and answers `/stats`, with Slack signature verification.
- **Format check:** fail

## Content list

1. **prerequisite** - Cards: account, Space, GitHub connected, Git, Node.js, Slack workspace; JavaScript sentence - `## Prerequisites`
2. **build** - Create GitHub repo, clone - Part 1, step 1 (needs a GitHub account, not carded)
3. **build** - `npm init` - Part 1, step 2
4. **build** - Install packages - Part 1, step 3
5. **build** - Add `index.js`, `.gitignore` - Part 1, step 4
6. **build** - Push base project - Part 1, step 5
7. **build** - Create Backend Capsule - Part 2, step 6
8. **build** - Create Slack app - Part 2, step 7
9. **build** - Add `chat:write` scope - Part 2, step 8
10. **build** - Create `/stats` command - Part 2, step 9
11. **build** - Install app, copy token - Part 3, step 10
12. **build** - Add `SLACK_BOT_TOKEN` - Part 3, step 11
13. **build** - Get channel ID - Part 3, step 12
14. **build** - Add `SLACK_CHANNEL_ID` - Part 3, step 13
15. **build** - Invite bot - Part 3, step 14
16. **build** - Startup code in `index.js` - Part 3, step 15
17. **build** - `start` script in `package.json` - Part 3, step 16
18. **build** - Push to deploy - Part 3, step 17
19. **build** - Slash command handler - Part 4, step 18
20. **build** - Push handler - Part 4, step 19
21. **build** - Try `/stats` - Part 4, step 20
22. **build** - Raw body saver - Part 4, step 21
23. **build** - `signing.js` - Part 4, step 22
24. **build** - `SLACK_SIGNING_SECRET` - Part 4, step 23
25. **build** - Use check in `index.js` - Part 4, step 24
26. **build** - Push final version - Part 4, step 25

Every part has a checkpoint with visible results. The last part ends with the final deploy on Code Capsules.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: tutorial` matches the page. |
| Check 1: Content (build steps) | pass | All build steps are inside parts; checkpoints say what to see; code has paths; last part ends deployed. |
| Check 2: Prerequisites | fail | A GitHub account is needed for Part 1 step 1 but is not carded, though `docs/shared/create-a-github-account` exists. |
| Check 3: Links | pass | All `/docs/...` targets exist (`/docs/shared/*`, `/docs/tutorials/build-a-mern-job-board`, `/docs/full-stack`, `/docs/products/frontend-capsule/deploy`). No images. |
| Check 4: Format and style | pass | Headings and order match the template. |

## Tickets

### build-a-slackbot-with-node.js-to-monitor-your-applications-1

- **Type:** Move to prerequisites
- **Title:** Add a GitHub account card to Prerequisites.
- **Problem:** Part 1 step 1 says "Create a new repository on GitHub named _slackbot_, then clone it", which needs a GitHub account. The Prerequisites cards have no GitHub account entry.
- **Rule:** `FORMAT.MD` Check 2: every prerequisite must be a linked bullet in `## Prerequisites`; `tutorial_format.md`, Prerequisites.
- **Change:**
  - [ ] Add `{type: 'link', href: '/docs/shared/create-a-github-account', label: '🐙 GitHub account', description: 'Sign up for a GitHub account.'}` to the `DocCardList`.
- **Done when:** The cards include a GitHub account entry that links to an existing page.

## Proposed outline

- Frontmatter, import, `# Build a Monitoring Slackbot`, description sentence
- `## What you'll build`
- `## Prerequisites`: cards for account, Space, GitHub account (new), GitHub connected, Git, Node.js, Slack workspace; JavaScript sentence
- `## Part 1: Create the repository and base project` (steps 1-5, Checkpoint)
- `## Part 2: Create the capsule and Slack app` (steps 6-9, Checkpoint)
- `## Part 3: Send a startup message` (steps 10-17, Checkpoint)
- `## Part 4: Add the /stats command with verification` (steps 18-25, Checkpoint)
- `## Summary`
- `## Next steps`: three cards
- `## Troubleshooting`
