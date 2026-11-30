# Format report: build-a-mern-job-board.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/tutorials/build-a-mern-job-board.md`
- **Doc type:** Tutorial (not declared in frontmatter)
- **Template:** `formats/tutorial_format.md`
- **Feature and goal source:** `## What you'll build` and the earlier report `reports/2026-11-25-0828/tutorials/format-build-a-mern-job-board.md`. Feature: Build a MERN Job Board. Goal: finished job board app deployed on Code Capsules after extending the MERN boilerplate.
- **Format check:** fail

## Content list

1. **prerequisite** - Cards: account, Space, GitHub, deployed MERN boilerplate, MongoDB Capsule, Node.js; React/JS sentence - `## Prerequisites`
2. **build** - Steps 1-4 clone, `.env` with `DATABASE_URL`, dotenv, build and run - `## Part 1`
3. **build** - Steps 5-9 `submitJob.js`, `viewJobs.js`, `App.js`, CSS (linked, not shown), rebuild - `## Part 2`
4. **build** - Steps 10-14 models, controller, routes, wiring - `## Part 3`
5. **build** - Steps 15-18 `.gitignore`, commit, push, open live URL - `## Part 4`
6. Troubleshooting entry (1)

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (build steps) | fail | CSS code missing (external link only); capsule `DATABASE_URL` never set; `.env` gets committed. |
| Check 2: Prerequisites | pass | All prerequisites are cards with links. |
| Check 3: Links | pass | `/docs/shared/*`, `/docs/full-stack`, `/docs/products/database-capsule/mongodb/monitor`, `/docs/products/frontend-capsule/deploy` all exist. No images. |
| Check 4: Format and style | fail | Emoji not in table, a card mislabelled as Reference, over-long step explanation. |

## Tickets

### build-a-mern-job-board-1

- **Type:** Add doc type
- **Title:** Add `doc_type: tutorial` to frontmatter.
- **Problem:** Frontmatter has no `doc_type`.
- **Rule:** `FORMAT.MD`, Doc type frontmatter.
- **Change:** Add `doc_type: tutorial`.
- **Done when:** Frontmatter contains `doc_type: tutorial`.

### build-a-mern-job-board-2

- **Type:** Format fix
- **Title:** Show the full CSS the reader adds.
- **Problem:** Step 8 "Style the job board" says "Copy the contents of [this CSS file](https://github.com/ritza-co/mern-job-board/blob/main/client/src/App.css) into `client/src/App.css`."
- **Rule:** `tutorial_format.md`, Parts: show the full code the reader adds, with the file path above each block.
- **Change:** Inline the CSS in a code block under `client/src/App.css` and remove the external link.
- **Done when:** Step 8 contains the full CSS and no external code link.

### build-a-mern-job-board-3

- **Type:** Missing goal step
- **Title:** Set `DATABASE_URL` on the capsule before the live check.
- **Problem:** Step 2 sets `DATABASE_URL` only in a local `.env`. Part 4 pushes code and opens the live URL, but never adds `DATABASE_URL` to the capsule **Config** tab. The Part 4 checkpoint ("Submit a job and it appears in the list") cannot be met.
- **Rule:** `FORMAT.MD`, Check 1 Tutorial: the last part ends with the result deployed; `tutorial_format.md`, Parts.
- **Change:** Add a step in Part 4 before pushing: on the capsule **Config** tab add `DATABASE_URL` with the MongoDB connection string, then save.
- **Done when:** A Part 4 step sets the capsule variable and the checkpoint is achievable.

### build-a-mern-job-board-4

- **Type:** Format fix
- **Title:** Stop committing the `.env` file and trim explanations.
- **Problem:** Step 15 ignores only `/client/build`; step 16 runs `git add -A`, which commits `.env` containing the database connection string. Step 5 explains in two sentences ("keeps the job fields in state and posts them to `/api/jobs/`, a relative URL because ...") and step 4 explains `client/src` and `client/build`.
- **Rule:** `tutorial_format.md`, Parts: one sentence of explanation at most per step; link an Explanation page for more.
- **Change:**
  - [ ] Add `.env` to the `.gitignore` lines in step 15.
  - [ ] Cut step 5's description to one sentence; same for step 4.
- **Done when:** `.env` is in `.gitignore` and steps 4 and 5 have one explanatory sentence.

### build-a-mern-job-board-5

- **Type:** Format fix
- **Title:** Use approved emoji and correct card types.
- **Problem:** `🍃 MongoDB Capsule` (Prerequisites) and `🍃 Monitor MongoDB` (Next steps) use an emoji not in the table. `📋 Frontend guides` in Next steps links `/docs/products/frontend-capsule/deploy`, a How-to guide, but 📋 means Reference. The MongoDB prerequisite links the **monitor** page, which does not explain how to create a MongoDB Capsule.
- **Rule:** `writing_style.md`, Page pieces emoji table; `tutorial_format.md`, Prerequisites: cards link to a page that gives the prerequisite.
- **Change:**
  - [ ] Use 🛠️ for the MongoDB card and the monitor card, or 📋 only for Reference pages.
  - [ ] Change `📋 Frontend guides` to 🛠️.
  - [ ] Point the MongoDB prerequisite at a page that creates a MongoDB Capsule (none exists in `docs/products/database-capsule/mongodb/` today; raise a how-to if needed).
- **Done when:** Every card emoji is in the table and matches its target type.

## Proposed outline

- Frontmatter: add `doc_type: tutorial`
- `# Build a MERN Job Board` plus description
- `## What you'll build`
- `## Prerequisites`: cards (account, Space, GitHub, deployed MERN boilerplate, MongoDB Capsule how-to, Node.js); sentence on JavaScript and React
- `## Part 1: Run the boilerplate locally` (steps 1-4) + Checkpoint
- `## Part 2: Build the frontend` (steps 5-9, with inline CSS) + Checkpoint
- `## Part 3: Build the backend` (steps 10-14) + Checkpoint
- `## Part 4: Deploy to Code Capsules` (ignore build and `.env`, set `DATABASE_URL` on capsule, commit, push, open live URL) + Checkpoint
- `## Summary`
- `## Next steps`: two or three cards with approved emoji
- `## Troubleshooting`
