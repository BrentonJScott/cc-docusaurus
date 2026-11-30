# Format report: docs/full-stack/index.md

- **Run timestamp:** 2026-11-30-0924
- **Doc file:** `docs/full-stack/index.md`
- **Doc type:** Explanation (frontmatter `doc_type: explanation`, matches the page)
- **Template used:** `formats/explanation_format.md` (with `formats/writing_style.md`)
- **Feature and goal:** not applicable to an Explanation. This docs site has no `DOCUMENTED_FEATURES.md` entry for its docs, so the setup step was skipped. The page's topic, from its title, is "Full-Stack Application Hosting".
- **Format check: fail**

## Content list

| # | Statement | Label | Heading |
|---|---|---|---|
| 1 | Description (frontmatter and under the title): "Deploy full-stack applications on Code Capsules with guides for MEAN, MERN, Next.js, Flask, and more." | instruction | `# Full-Stack Application Hosting` |
| 2 | "Full-stack hosting on Code Capsules means running the parts of one application as two or more capsules in the same Space." | explain | `## Overview` |
| 3 | "A typical setup is a database or storage capsule plus a Backend Capsule deployed from GitHub." | explain | `## Overview` |
| 4 | "Some applications add a Frontend or Docker Capsule." | explain | `## Overview` |
| 5 | "Full-stack applications have more than one moving part: a data store, an API or server, and often a separate user interface." | explain | `## Why it matters` |
| 6 | "Hosting them in one Space keeps those parts together, so you can deploy, configure, and scale each one on its own." | explain | `## Why it matters` |
| 7 | "It is for developers who deploy stacks such as MEAN, MERN, Flask with HTMX, or Next.js." | explain | `## Why it matters` |
| 8 | "Each part of the application runs in its own capsule, and all of the capsules sit in one Space." | explain | `## How it works` |
| 9 | "A database capsule, such as MongoDB, or a storage capsule holds your application's data. The Backend Capsule connects to it." | explain | `### Database or storage capsule` |
| 10 | "A Backend Capsule builds and runs your server code from a GitHub repository." | explain | `### Backend Capsule` |
| 11 | "Some stacks serve the user interface from a separate Frontend Capsule, or run the whole application from a Docker Capsule." | explain | `### Frontend or Docker Capsule` |
| 12 | "Code Capsules has demo repositories for these stacks: `codecapsules-io/mean-stack` ..., `codecapsules-io/mern-stack` ..., and `codecapsules-io/demo-flask-htmx` ..." | fact (one sentence, not a whole section) | `### Frontend or Docker Capsule` |
| 13 | "Use a full-stack setup when your application needs a data store and server code that you want to deploy and scale separately." | explain | `## When to use it` |
| 14 | "A MEAN or MERN stack suits applications with a MongoDB database and a JavaScript front end. Flask with HTMX suits server-rendered pages that keep state in persistent storage." | explain | `## When to use it` |
| 15 | "A single capsule is simpler when your application has no separate database or front end." | explain | `## When to use it` |
| 16 | "The trade-off is that a full-stack setup has more capsules to create and configure, and each capsule has its own plan and cost." | explain | `## When to use it` |
| 17 | Card: "🎓 Build a MERN job board" → `/docs/tutorials/build-a-mern-job-board` | explain (link) | `## Related` |
| 18 | Card: "🛠️ Host Express.js" → `/docs/backend/node.js/express.js` | explain (link) | `## Related` |
| 19 | Card: "🛠️ Django with MySQL" → `/docs/database/mysql/django-+-mysql` | explain (link) | `## Related` |
| 20 | Card: "🛠️ Frontend framework guides" → `/docs/products/frontend-capsule/deploy` | explain (link) | `## Related` |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: explanation` is set and the page explains a topic with no steps. |
| Check 1: Content (understanding only) | fail | Item 1, the description, is an instruction ("Deploy full-stack applications ...") and doesn't say what the topic is. All three of `## Why it matters`, `## How it works`, and `## When to use it` have content. |
| Check 2: Prerequisites | not applicable | Explanation. |
| Check 3: Links | pass | All four `## Related` targets exist in `docs/` by slug (`/tutorials/build-a-mern-job-board`, `/backend/node.js/express.js`, `/database/mysql/django-+-mysql`, `/products/frontend-capsule/deploy`). No images. No links to the live product site. `## Related` has four links. |
| Check 4: Format and style | fail | `##` headings match the template in order, and Overview, How it works (three `###` parts), When to use it, and Related (one `DocCardList`, four cards) follow their rules. Fails on the title-and-description rule (see Check 1) and on the Related card "🛠️ Frontend framework guides", which uses the How-to emoji for a page whose `doc_type` is `explanation`. |

## Tickets

### index-1
- **Type:** Move to another doc
- **Title:** Replace the instruction in the description with what full-stack hosting is.
- **Problem:** The frontmatter `description` and the sentence under `# Full-Stack Application Hosting` read: "Deploy full-stack applications on Code Capsules with guides for MEAN, MERN, Next.js, Flask, and more." This tells the reader to deploy and points to guides, rather than saying what the topic is. The page also doesn't link MEAN, Next.js, or Flask guides.
- **Rule:** `FORMAT.MD`, Check 1, Explanation: understanding only (no `instruction` statements). `explanation_format.md`, Sections table row 1: "one or two sentences on what the topic is."
- **Change:** Remove the deploy instruction from the description and the sentence under the title. The deployment tasks belong to the How-to guides and Tutorial already linked from `## Related` (Host Express.js, Django with MySQL, Build a MERN job board). Replace both with the same one or two sentences on what the topic is, for example: "Full-stack hosting runs the parts of one application, such as a database, a backend, and a frontend, as separate capsules in one Space."
- **Done when:** The frontmatter `description` and the sentence under the `#` title match, describe what full-stack hosting is, and contain no imperative instruction.

### index-2
- **Type:** Format fix
- **Title:** Match the Related card emoji to the linked page's type.
- **Problem:** Under `## Related`, the card `label: '🛠️ Frontend framework guides'` links to `/docs/products/frontend-capsule/deploy`, whose frontmatter is `doc_type: explanation`. 🛠️ marks a How-to guide.
- **Rule:** `writing_style.md`, Page pieces: the card emoji comes from the emoji table, where 🛠️ is for a How-to guide and 💡 is for an Explanation.
- **Change:**
  - [ ] Change the label to `'💡 Frontend framework guides'`, or point the card at a Frontend Capsule How-to guide and keep 🛠️.
- **Done when:** Every card in `## Related` uses the emoji from the table that matches the `doc_type` of the page it links to.

## Proposed outline

- Frontmatter: `slug: "/full-stack"`, `title`, `description` (one or two sentences on what full-stack hosting is), `sidebar_label`, `doc_version: drift`, `doc_type: explanation`
- `import DocCardList from '@theme/DocCardList';`
- `# Full-Stack Application Hosting`
  - The same one or two sentences as the description.
- `## Overview`
  - The parts of one application run as two or more capsules in the same Space.
  - Typical setup: a database or storage capsule plus a Backend Capsule; some add a Frontend or Docker Capsule.
- `## Why it matters`
  - Problem: several moving parts (data store, server, user interface) that need deploying and scaling on their own.
  - Who it's for: developers deploying MEAN, MERN, Flask with HTMX, or Next.js stacks.
- `## How it works`
  - All capsules sit in one Space.
  - `### Database or storage capsule`
  - `### Backend Capsule`
  - `### Frontend or Docker Capsule`
  - Demo repositories for the stacks.
- `## When to use it`
  - Choose it when the data store and server code need separate deploys and scaling.
  - Which stack suits which app.
  - Alternative: a single capsule; trade-offs of more capsules to configure and a plan and cost per capsule.
- `## Related`
  - One `DocCardList`: 🎓 Build a MERN job board, 🛠️ Host Express.js, 🛠️ Django with MySQL, 💡 Frontend framework guides.
