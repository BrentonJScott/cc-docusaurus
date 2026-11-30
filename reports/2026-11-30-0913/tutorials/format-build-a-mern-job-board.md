# Format report: build-a-mern-job-board.md

- **Run:** 2026-11-30-0913
- **Doc file:** `docs/tutorials/build-a-mern-job-board.md`
- **Doc type:** Tutorial (`doc_type: tutorial`)
- **Template:** `formats/tutorial_format.md`
- **Feature and goal:** Build a MERN Job Board. Goal: a job board (React frontend, Express API, MongoDB) deployed on Code Capsules.
- **Format check:** fail

## Content list

1. prerequisite - Cards: account, Space, GitHub connected, fork boilerplate, MongoDB Capsule, Git, Node.js; knowledge sentence - `## Prerequisites`
2. build - Clone and install - Part 1, step 1
3. build - Set `DATABASE_URL` in `.env` - Part 1, step 2
4. build - Install dotenv, add `require` to `index.js` - Part 1, step 3
5. build - Build client and start app - Part 1, step 4
6. build - SubmitJob, ViewJobs, App.js, App.css, rebuild - Part 2, steps 5-9
7. build - Job model, controller, routes, `index.js` change - Part 3, steps 10-14
8. build - `.gitignore` - Part 4, step 15
9. build - Set `DATABASE_URL` on "the capsule" (assumed to exist) - Part 4, step 16
10. build - Commit, push, open live board - Part 4, steps 17-19

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (build steps) | fail | No step creates or deploys the Code Capsules capsule; steps 16 and 19 refer to "the capsule" as if it already exists. Otherwise parts, checkpoints, code and file paths are present. |
| Check 2: Prerequisites | fail | The capsule that the final part relies on is neither created in a part nor listed as a prerequisite card (the template calls for a "Deployed MERN boilerplate" card linked to a How-to guide). No such How-to guide exists in `docs/`. |
| Check 3: Links | pass | All shared links and Next steps targets exist (`/docs/full-stack`, `/docs/products/frontend-capsule/deploy`, `/docs/products/database-capsule/mongodb/monitor`). No images. |
| Check 4: Format and style | pass | Headings match the template order; numbering continues across parts; each part has an intro and a Checkpoint. |

## Tickets

### build-a-mern-job-board-1

- **Type:** Missing goal step
- **Title:** Add the step that creates the capsule the tutorial deploys to.
- **Problem:** Part 4 step 16 says "In your Space, open the capsule. On the **Config** tab..." and step 19 says "open the capsule and wait for the build to finish", but no step or prerequisite creates a capsule connected to the forked repository.
- **Rule:** `tutorial_format.md`, Parts: the last part ends with the app deployed on Code Capsules; `FORMAT.MD` Check 1, Tutorial: the last part must end with the result deployed.
- **Change:**
  - [ ] Either add a Part 4 step before step 16 that creates a Backend Capsule from the forked repo (Capsule Details, Plan, Source Code, Build and Deploy Settings, Create Capsule), numbered continuing from 15, or
  - [ ] Add a prerequisite card for a deployed MERN boilerplate and link a How-to guide that creates it (see ticket 2).
- **Done when:** A reader following only the page has a capsule to configure, and the Part 4 checkpoint can be reached.

### build-a-mern-job-board-2

- **Type:** Shared page
- **Title:** Reference or create the page for the deployed MERN boilerplate prerequisite (only if the prerequisite route is chosen in ticket 1).
- **Problem:** No How-to guide or shared page for deploying the MERN boilerplate exists in `docs/`. `reports/` has no existing shared-page ticket for it.
- **Rule:** `FORMAT.MD` Check 2; `tutorial_format.md`, Prerequisites.
- **Change:** Skip if ticket 1 adds the capsule-creation step. Otherwise create `docs/shared/deploy-the-mern-boilerplate.md` (slug `/shared/deploy-the-mern-boilerplate`) covering: create a Backend Capsule from the forked MERN boilerplate and confirm the first build, then add a card `🛠️ Deployed MERN boilerplate` to `## Prerequisites`.
- **Done when:** The page exists and the card links to it, or ticket 1 is done and this ticket is closed as not needed.

## Proposed outline

- Frontmatter, import, `# Build a MERN Job Board`, description sentence
- `## What you'll build` (unchanged)
- `## Prerequisites`: existing cards, plus the deployed-boilerplate card if that route is chosen; knowledge sentence
- `## Part 1: Run the boilerplate locally` (steps 1-4, Checkpoint)
- `## Part 2: Build the frontend` (steps 5-9, Checkpoint)
- `## Part 3: Build the backend` (steps 10-14, Checkpoint)
- `## Part 4: Deploy to Code Capsules` (step 15 `.gitignore`, new capsule-creation step if chosen, config, commit, push, open live board, Checkpoint)
- `## Summary`
- `## Next steps` (three cards)
- `## Troubleshooting`
