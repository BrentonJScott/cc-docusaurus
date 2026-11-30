# Format report: build-a-slackbot-with-node.js-to-monitor-your-applications.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/tutorials/build-a-slackbot-with-node.js-to-monitor-your-applications.md`
- **Doc type:** Tutorial (not declared in frontmatter)
- **Template:** `formats/tutorial_format.md`
- **Feature and goal source:** `## What you'll build` and the earlier report `reports/2026-11-25-0828/tutorials/format-build-a-slackbot-with-node.js-to-monitor-your-applications.md`. Feature: Build a Slackbot with Node.js to Monitor your Applications. Goal: Node.js app on Code Capsules that posts a startup message and answers `/stats` with signature verification.
- **Format check:** fail

## Content list

1. **prerequisite** - Cards: account, Space, GitHub connected, Git, Node.js, Slack workspace; JavaScript sentence - `## Prerequisites`
2. **build** - Steps 1-5 create repo, npm init, install packages, files, push - `## Part 1`
3. **build** - Steps 6-9 Backend Capsule, Slack app, scope, slash command - `## Part 2`
4. **build** - Steps 10-17 token, channel ID, startup code, start script, push - `## Part 3`
5. **build** - Steps 18-25 handler, push, try command, raw body, signature check, secret, wire in, push - `## Part 4`
6. Troubleshooting entry (1)

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (build steps) | fail | Step 6 leaves the plan unstated; step 9 gives an option. |
| Check 2: Prerequisites | pass | All prerequisites are cards with links. |
| Check 3: Links | pass | Shared pages and `/docs/tutorials/build-a-mern-job-board`, `/docs/full-stack`, `/docs/products/frontend-capsule/deploy` exist. No images. |
| Check 4: Format and style | fail | Title mismatch, emoji not in table, card mislabelled. |

## Tickets

### build-a-slackbot-with-node.js-to-monitor-your-applications-1

- **Type:** Add doc type
- **Title:** Add `doc_type: tutorial` to frontmatter.
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: tutorial`.
- **Done when:** Frontmatter contains `doc_type: tutorial`.

### build-a-slackbot-with-node.js-to-monitor-your-applications-2

- **Type:** Format fix
- **Title:** One path and exact values in Parts 2 and 3.
- **Problem:** Step 6 says "Choose your payment plan, give Code Capsules access to the _slackbot_ repository..., choose it" with no plan named. Step 9 says "enter a description such as _Returns key stats from the app_" (an option). Step 14 says "@ mention the name you gave the bot".
- **Rule:** `tutorial_format.md`, Parts: give one path only, don't offer alternatives or options.
- **Change:**
  - [ ] Name the exact plan in step 6 and split it into screen-by-screen actions.
  - [ ] Replace "such as" in step 9 with the exact description text.
  - [ ] Use the exact bot name (`Serverbot`) in step 14.
- **Done when:** No step leaves a value or choice to the reader.

### build-a-slackbot-with-node.js-to-monitor-your-applications-3

- **Type:** Format fix
- **Title:** Align the title, emoji and card types.
- **Problem:** Frontmatter `title`/`sidebar_label` is "Build a Monitoring Slackbot" but the `#` title is "Build a Slackbot with Node.js to Monitor your Applications". `💬 Slack workspace` is not an approved emoji. `📋 Full-stack guides` and `📋 Frontend guides` in Next steps link to a section index and a How-to guide, not Reference pages. `🎓` is used correctly for the MERN tutorial.
- **Rule:** `tutorial_format.md`, Title and description (`Build a <Thing>`); `writing_style.md`, emoji table.
- **Change:**
  - [ ] Make the frontmatter title and the `#` title the same.
  - [ ] Use 💻 or 🛠️ for the Slack workspace card, or add 💬 to the approved table.
  - [ ] Change the two 📋 cards to 🛠️.
- **Done when:** Titles match and all emoji are in the table and match their target type.

## Proposed outline

- Frontmatter: add `doc_type: tutorial`; matching `title` and `#` title
- `## What you'll build`
- `## Prerequisites`: cards (account, Space, GitHub, Git, Node.js, Slack workspace); JavaScript sentence
- `## Part 1: Create the repository and base project` (steps 1-5) + Checkpoint
- `## Part 2: Create the capsule and Slack app` (steps 6-9, exact plan) + Checkpoint
- `## Part 3: Send a startup message` (steps 10-17) + Checkpoint
- `## Part 4: Add the /stats command with verification` (steps 18-25) + Checkpoint ending on the deployed app
- `## Summary`
- `## Next steps`: three cards with approved emoji
- `## Troubleshooting`
