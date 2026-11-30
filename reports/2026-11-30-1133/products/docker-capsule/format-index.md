# Format report: docs/products/docker-capsule/index.md

- Run timestamp: 2026-11-30-1133
- Doc file: docs/products/docker-capsule/index.md
- Doc type: reference (frontmatter has no `doc_type`, see docker-capsule-index-3)
- Template used: formats/reference_format.md (with formats/writing_style.md)
- Feature and goal: Docker Container Hosting (GOAL: Expect every link on the page to open an existing page)
- Format check: fail

## Content list

1. "Run containerized apps on Code Capsules with a Dockerfile in Git or a public container image." (fact), under the `#` title
2. "Docker Capsules host applications you package as containers." (fact), under `## Overview`
3. "Code Capsules handles networking, scaling, and operations." (fact), under `## Overview`
4. "You choose Git repository builds or a Container image source when you create the capsule... you cannot switch later without creating a new capsule." (fact), under `## Overview`
5. Comparison table rows You provide, Who builds it, First deploy ("Starts automatically when the capsule is created"), Updates ("Auto-deploy on push to your branch"; "Pull & Deploy for a newer tag"), Best for (fact), under `## Choose how to deploy`
6. First deploy row: "Click **Pull & Deploy** after create" (instruction), under `## Choose how to deploy`
7. "On the **Source** step of the wizard, select **Git repository** or **Container image**." (instruction), under `## Choose how to deploy`
8. Documentation table, 10 rows, topic and what it covers (fact), under `## Documentation`
9. Guides table, 5 rows, guide and what it deploys (fact), under `## Guides`
10. Related cards: Deploy from Git, Backend Capsule, Docker tutorials (fact, links), under `## Related`

Labels: instruction = items 6, 7. Remove = none.

## Check results

| Check | Applies to Reference | Status | Reason |
|---|---|---|---|
| Step 1: Doc type | yes | fail | `doc_type` missing from frontmatter. Type decided as reference. Otherwise no mix of types. |
| Check 1: Content | yes | fail | Items 6 and 7 are instructions on a Reference page (R7). |
| Check 2: Prerequisites | no | not applicable | Reference page. |
| Check 3: Links | yes | fail | Seven internal link targets have no matching file path in docs/. Slug matching could not be completed (see tickets 5 to 7). Related has three links, so the two-link minimum is met. No images in the doc. |
| Check 4: Format and style | yes | fail | R3 (Overview has three sentences) and R7 (steps in the page). |

## Check 3 link results

Confirmed by file path in docs/products/docker-capsule/:
- /products/docker-capsule/git/deploy/ (git/deploy.md)
- /products/docker-capsule/image/deploy/ (image/deploy.md)
- /products/docker-capsule/container-requirements/
- /products/docker-capsule/git/builds/
- /products/docker-capsule/image/updates/
- /products/docker-capsule/deployments/
- /products/docker-capsule/configure/
- /products/docker-capsule/scale/
- /products/docker-capsule/monitor/
- /products/docker-capsule/logs/

Not confirmed (no matching file path in docs/; slug not checked):
- /products/alerting/
- /products/backend-capsule
- /backend/docker/flask-docker-app/
- /backend/docker/docker-php-app/
- /backend/docker/docker-laravel-app/
- /backend/docker/caddy-docker-site/
- /backend/docker/

## Check 4 checklist

Templates: reference_format.md rules R1 to R13, writing_style.md rules W1 to W18.

reference_format.md:
- R1 Section order is Title and description, Overview, subject sections, Examples (optional), Related: pass. Headings are Overview, Choose how to deploy, Documentation, Guides, Related.
- R2 One `#` title, with one or two sentences on what the page lists: pass.
- R3 Overview holds "the one or two facts that apply to everything on the page": fail. Text: "Docker Capsules host applications you package as containers. Code Capsules handles networking, scaling, and operations. You choose Git repository builds or a Container image source when you create the capsule..." Three sentences.
- R4 Overview has no steps, opinions, or marketing: pass.
- R5 One `##` section per subject, each mostly a table: pass.
- R6 Each value has its unit: pass. Text absent for numeric values.
- R7 Never include steps. Link the How-to guide in Related: fail. Text: "On the **Source** step of the wizard, select **Git repository** or **Container image**." and "Click **Pull & Deploy** after create".
- R8 Optional short sentence before a table; extra detail in bullets: pass.
- R9 Examples are optional: pass. Text absent.
- R10 Related is one DocCardList of two to five cards: pass. Three cards.
- R11 Each Related card description says why to go there in a few words: pass.
- R12 Title pattern "<Subject> Reference" in the template: pass. The template pattern is not a sentence rule and the heading test does not cover titles.
- R13 Same columns in the same order where subjects allow: pass.

writing_style.md:
- W1 Frontmatter has slug, title, description, sidebar_label, doc_version: drift: pass.
- W2 One `#` title, followed by one or two sentences repeating the description: pass.
- W3 DocCardList imported directly after frontmatter: pass.
- W4 One page is one type: pass. The two instructions are handled under R7 and tickets 1 and 2.
- W5 Addresses the reader as "you": pass.
- W6 No "simply", "just", or "easy": pass. Text absent.
- W7 UI labels in bold as on screen: pass. **Git repository**, **Container image**, **Source**, **Pull & Deploy**.
- W8 Typed or selected values in code format: pass. Text absent.
- W9 UI frameworks not named: pass.
- W10 Related is a DocCardList of cards, not bullets: pass.
- W11 Card format (type, href, label with emoji and title of two to five words, one-line description): pass.
- W12 Card emoji taken from the table: pass. 🛠️ and 📋 are in the table.
- W13 Every card has a link: pass.
- W14 Troubleshooting entries use the plain details block: pass. Text absent.
- W15 Internal links use the docs path, not the live site: pass.
- W16 Link text says where the link goes, never "here": pass.
- W17 No screenshots or other images: pass.
- W18 Shared prerequisite pages: pass. Not applicable.

## Tickets

### docker-capsule-index-1
- Type: Move to another doc
- Title: Move the Pull & Deploy instruction out of the comparison table
- Problem: `## Choose how to deploy`, row **First deploy**, cell "Click **Pull & Deploy** after create".
- Rule: `reference_format.md`, Subject sections: "Never include steps. If the reader needs to do something, link the How-to guide in **Related**."
- Change: Replace the cell with a fact, such as "Requires **Pull & Deploy** after create." Move the instruction to the How-to guide `docs/products/docker-capsule/image/deploy.md`. Add a card for that guide to `## Related`.
- Done when: the table has no imperative sentence, the image deploy guide holds the Pull & Deploy step, and `## Related` links to image/deploy.

### docker-capsule-index-2
- Type: Move to another doc
- Title: Move the Source step instruction to the deploy guides
- Problem: `## Choose how to deploy`, "On the **Source** step of the wizard, select **Git repository** or **Container image**."
- Rule: `reference_format.md`, Subject sections: "Never include steps."
- Change: Replace the sentence with a fact, such as "The source type is set when you create the capsule." Move the instruction to `docs/products/docker-capsule/git/deploy.md` and `docs/products/docker-capsule/image/deploy.md`. Link both from `## Related`.
- Done when: the sentence is gone from the index, both deploy guides contain the Source step, and `## Related` links to both.

### docker-capsule-index-3
- Type: Add doc type
- Title: Add `doc_type: reference` to the frontmatter
- Problem: The frontmatter has no `doc_type`.
- Rule: `FORMAT.MD`, Doc type frontmatter: every doc must declare its type.
- Change: Add `doc_type: reference` to the frontmatter.
- Done when: the frontmatter contains `doc_type: reference`.

### docker-capsule-index-4
- Type: Format fix
- Title: Cut the Overview to one or two facts
- Problem: `## Overview` has three sentences: "Docker Capsules host applications you package as containers. Code Capsules handles networking, scaling, and operations. You choose Git repository builds or a Container image source when you create the capsule... you cannot switch later without creating a new capsule."
- Rule: `reference_format.md`, Overview: "The one or two facts that apply to everything on the page."
- Change: Merge or drop sentences so the Overview has one or two sentences. Keep the source-choice constraint, since it applies to the whole page.
- Done when: the Overview has no more than two sentences.

### docker-capsule-index-5
- Type: Broken link
- Title: Confirm or fix the Alerting link
- Problem: `## Documentation`, row "Alerting" links to /products/alerting/. No matching file path exists in docs/. Slug matching was not completed.
- Rule: `reference_format.md`, Check 3: internal links must point to a page in docs/.
- Change: Confirm a page with that slug or file path exists. If none does, create the page or remove the row.
- Done when: the link resolves to a page in docs/.

### docker-capsule-index-6
- Type: Broken link
- Title: Confirm or fix the Backend Capsule link
- Problem: `## Related`, card "📋 Backend Capsule" links to /products/backend-capsule. No matching file path exists in docs/products/. Slug matching was not completed.
- Rule: `reference_format.md`, Check 3: internal links must point to a page in docs/.
- Change: Confirm a page with that slug or file path exists. If none does, create the page or remove the card, keeping Related at two to five cards.
- Done when: the link resolves to a page in docs/ and Related still has two to five cards.

### docker-capsule-index-7
- Type: Broken link
- Title: Confirm or fix the Docker guide links
- Problem: Guides table links to /backend/docker/flask-docker-app/, /backend/docker/docker-php-app/, /backend/docker/docker-laravel-app/, /backend/docker/caddy-docker-site/, and the "All Docker deployment guides" row links to /backend/docker/. `## Related` card "📋 Docker tutorials" links to /backend/docker. No docs/backend folder exists and no matching file path was found. Slug matching was not completed.
- Rule: `reference_format.md`, Check 3: internal links must point to a page in docs/.
- Change: Confirm each target by slug or file path. Fix the href or remove the row or card for any target that doesn't exist.
- Done when: every link in the Guides table and Related resolves to a page in docs/.

## Proposed outline

- # Docker Container Hosting
  - One or two sentences matching the description.
- ## Overview
  - Docker Capsules host containerized apps. Code Capsules handles networking, scaling, and operations.
  - The source (Git repository or Container image) is set when you create the capsule and can't be changed later.
- ## Choose how to deploy
  - Table: rows You provide, Who builds it, First deploy (starts automatically when created, or requires Pull & Deploy after create), Updates, Best for. No instructions.
- ## Documentation
  - Table: Topic, What it covers (same rows as today, minus any link that fails ticket 5).
- ## Guides
  - Table: Guide, What it deploys (rows that pass ticket 7).
- ## Related
  - One DocCardList of two to five cards: Deploy from Git, Deploy from image, Backend Capsule (if it passes ticket 6), Docker tutorials (if it passes ticket 7).
