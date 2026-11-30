# Format report: build-a-mern-job-board.md

- **Run:** 2026-11-30-0900
- **Doc file:** `docs/tutorials/build-a-mern-job-board.md`
- **Doc type:** Tutorial (`doc_type: tutorial` declared, matches the page)
- **Template:** `formats/tutorial_format.md`
- **Feature and goal:** Build a MERN Job Board. Goal (from `## What you'll build`): a job board where users submit and browse jobs, with a React frontend and an Express/MongoDB API, deployed on Code Capsules in one capsule.
- **Format check:** fail

## Content list

1. **prerequisite** - Cards: account, Space, GitHub, deployed MERN boilerplate, MongoDB capsule, Node.js; knowledge sentence - `## Prerequisites`
2. **build** - Clone and install (`npm install`) - Part 1, step 1
3. **build** - `.env` with `DATABASE_URL` - Part 1, step 2
4. **build** - Install `dotenv`, edit `index.js` - Part 1, step 3
5. **build** - Build client and run `node index.js` - Part 1, step 4
6. **build** - Add `submitJob.js` - Part 2, step 5
7. **build** - Add `viewJobs.js` - Part 2, step 6
8. **build** - Replace `App.js` - Part 2, step 7
9. **build** - Replace `App.css` - Part 2, step 8
10. **build** - Rebuild frontend - Part 2, step 9
11. **build** - Add `app/models/index.js` - Part 3, step 10
12. **build** - Add `job.model.js` - Part 3, step 11
13. **build** - Add `job.controller.js` - Part 3, step 12
14. **build** - Add `job.routes.js` - Part 3, step 13
15. **build** - Switch `index.js` to job routes - Part 3, step 14 (file named in prose, no path line)
16. **build** - Update `.gitignore` - Part 4, step 15
17. **build** - Set `DATABASE_URL` on the capsule - Part 4, step 16
18. **build** - Commit and push - Part 4, steps 17-18
19. **build** - Open the live job board - Part 4, step 19

Every part has a `### Checkpoint` (`:::tip[Checkpoint]`) with visible results. The last part ends deployed on Code Capsules.

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: tutorial` matches the page. |
| Check 1: Content (build steps) | fail | Part 3 step 14 edits `index.js` with no file path on its own line above the code. |
| Check 2: Prerequisites | fail | The MongoDB card links to the monitor page, not a page that creates the capsule. The "Deployed MERN boilerplate" card links to the full-stack index. Part 1 needs a fork and Part 4 needs Git, neither is carded. |
| Check 3: Links | pass | All `/docs/...` targets exist (`/docs/shared/*`, `/docs/full-stack`, `/docs/products/database-capsule/mongodb/monitor`, `/docs/products/frontend-capsule/deploy`). No images. |
| Check 4: Format and style | fail | Same file-path issue as Check 1. Section order and headings otherwise match the template. |

## Tickets

### build-a-mern-job-board-1

- **Type:** Format fix
- **Title:** Add the file path to the Part 3 step 14 code.
- **Problem:** Step 14 "Use the job routes" says "In `index.js` in the root folder, find this line" and shows two code blocks with no file path in code format on its own line above.
- **Rule:** `tutorial_format.md`, Parts: "with the file path in code format on its own line above each code block."
- **Change:**
  - [ ] Put `index.js` on its own line above the "find this line" block and above the replacement block.
- **Done when:** Every code block the reader adds or changes has a path line above it.

### build-a-mern-job-board-2

- **Type:** Format fix
- **Title:** Point prerequisite cards at pages that explain them.
- **Problem:** `🛠️ MongoDB Capsule` links to `/docs/products/database-capsule/mongodb/monitor`, a monitoring page. `🛠️ Deployed MERN boilerplate` links to `/docs/full-stack`, an index. Part 1 step 1 says "Clone your forked repository" and Part 4 uses `git`, but there is no fork or Git card.
- **Rule:** `tutorial_format.md`, Prerequisites: one card per prerequisite, each linked to a shared page, How-to guide or download site; `FORMAT.MD` Check 2.
- **Change:**
  - [ ] Repoint the MongoDB card to `/docs/shared/create-a-mongodb-capsule`.
  - [ ] Repoint the boilerplate card to the specific MERN deploy How-to guide (or `/docs/shared/fork-a-demo-repo` if the guide is not available) and add a `🍴` fork card if the fork is a separate step.
  - [ ] Add a `💻 Git installed` card (for example `https://git-scm.com/downloads`).
- **Done when:** Each thing the reader needs before Part 1 has one card with a working link to a page about it.

## Proposed outline

- Frontmatter, import, `# Build a MERN Job Board`, description sentence
- `## What you'll build`: job board with submit form, list, Express API, MongoDB, one capsule
- `## Prerequisites`: cards for account, Space, GitHub connected, fork, deployed MERN boilerplate (How-to guide), MongoDB capsule (`shared/create-a-mongodb-capsule`), Node.js, Git; sentence on JavaScript/React
- `## Part 1: Run the boilerplate locally` (steps 1-4, Checkpoint)
- `## Part 2: Build the frontend` (steps 5-9, Checkpoint)
- `## Part 3: Build the backend` (steps 10-14 with `index.js` path lines, Checkpoint)
- `## Part 4: Deploy to Code Capsules` (steps 15-19, Checkpoint)
- `## Summary`
- `## Next steps`: three cards
- `## Troubleshooting`
