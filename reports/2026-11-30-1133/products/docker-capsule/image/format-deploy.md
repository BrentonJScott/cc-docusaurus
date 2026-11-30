# Format report: docs/products/docker-capsule/image/deploy.md

- **Run timestamp:** 2026-11-30-1133
- **Doc file:** docs/products/docker-capsule/image/deploy.md
- **Doc type:** how-to (decided in Step 1; `doc_type` missing from frontmatter)
- **Template used:** formats/how_to_format.md
- **Feature and goal:** Deploy an Existing Docker Image (GOAL: Expect to see Pull & Deploy started on the Deploy tab)
- **Format check:** fail

## Content list

Check 1 items, in document order.

1. Card: 👤 Code Capsules account. Label: prerequisite. Heading: ## Prerequisites.
2. Card: 📦 A Space. Label: prerequisite. Heading: ## Prerequisites.
3. Card: 📋 Container requirements. Label: prerequisite. Heading: ## Prerequisites.
4. Step 1, **Open the capsule wizard**. Label: goal. Heading: ## Deploy your Docker image.
5. Step 2, **Choose Docker Capsule**. Label: goal. Heading: ## Deploy your Docker image.
6. Step 3, **Choose plan**. Label: goal. Heading: ## Deploy your Docker image.
7. Step 4, **Select container image source**. Label: goal. Heading: ## Deploy your Docker image.
8. Step 5, **Name the capsule**. Label: goal. Heading: ## Deploy your Docker image.
9. Step 6, **Pull and deploy**. Label: goal. Heading: ## Deploy your Docker image.
10. Step 7, **Verify and manage updates** (opens the capsule URL, sets Network port, links to Image Updates and Deployments). Label: remove. Heading: ## Deploy your Docker image.
11. Troubleshooting entry, "Image deploy fails". Allowed content, not labelled. Heading: ## Troubleshooting.

## Check results

| Check | Applies to how-to | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | fail | Item 10 (Step 7) is labelled remove and sits inside ## Deploy your Docker image. Step 7 is also the last step, so the steps do not end with the reader seeing the goal. Step 6 is the goal step. |
| Check 2: Prerequisites | yes | fail | Card 3 links to /products/docker-capsule/container-requirements, a product page, not a shared page in docs/shared/. |
| Check 3: Links | yes | not verified | The shell check that confirms each link target exists was blocked by the permission system. No other doc was read to substitute. Targets still to confirm: /docs/shared/create-an-account, /docs/shared/create-a-space, /products/docker-capsule/container-requirements, /products/docker-capsule/configure/#network-port, /products/docker-capsule/image/updates/, /products/docker-capsule/deployments/. No images. |
| Check 4: Format and style | n/a (applies) | fail | See the checklist below. Failed rules: R8, R17, R20, R25, W4. |

## Check 4 checklist

Rules come from how_to_format.md (R) and writing_style.md (W). Only rules marked fail become findings.

- R1 (no custom components, CSS, inline style props, or extra files): pass. No style props in doc.
- R2 (one # title): pass. "# Deploy Your Existing Container Image".
- R3 (description under title must match the goal): pass. "When you finish, **Pull & Deploy** has started on the **Deploy** tab."
- R4 (nothing between title and ## Prerequisites except the sentences): pass.
- R5 (sections in order, no others): pass. Prerequisites, Deploy your Docker image, Troubleshooting.
- R6 (Prerequisites is one DocCardList): pass.
- R7 (card type always 'link'): pass.
- R8 (card href must be a docs/shared page, never the product site): fail. Card 3, `href: '/products/docker-capsule/container-requirements'`.
- R9 (card label is one emoji then 2 to 4 words): pass.
- R10 (card description is one line): pass.
- R11 (same emoji for same prerequisite, from the table): pass.
- R12 (prerequisites not explained on the page): pass.
- R13 (heading is ## <Verb> your <Thing>): pass. "## Deploy your Docker image".
- R14 (steps are one numbered list directly under heading): pass.
- R15 (bold title alone on first line, no "Step N:"): pass.
- R16 (one to three short sentences per step): pass.
- R17 (steps contain only actions needed to reach the goal): fail. Step 7, "**Verify and manage updates**".
- R18 (one action or one screen per step, visible screens in bold): pass.
- R19 (steps have no images, tips, or admonitions): pass.
- R20 (last step ends with the reader seeing the goal): fail. Last step is Step 7, which does not end at the goal.
- R21 (Troubleshooting has at least one entry): pass.
- R22 (each entry is one details block, one-line summary, one or two sentence body): pass.
- R23 (blank line after summary and before </details>): pass.
- R24 (frontmatter keys present: slug, title, description, sidebar_label, doc_version): pass.
- R25 (frontmatter must declare doc_type): fail. Text absent: no `doc_type` key in frontmatter.
- R26 (import DocCardList directly after frontmatter): pass.
- R27 (one or two sentences directly under the title): pass.
- W1 (frontmatter keys, doc_version: drift): pass.
- W2 (one # title with the description under it): pass.
- W3 (pages with cards import DocCardList): pass.
- W4 (shared prerequisite pages live in docs/shared/ and are linked, not repeated): fail. Same text as R8, card 3.
- W5 (address reader as "you", imperative steps): pass.
- W6 (no "simply", "just", "easy"): pass.
- W7 (UI labels bold as on screen): pass.
- W8 (typed or selected values in code format): pass. `nginx:1.27`, `ghcr.io/org/app:v1`.
- W9 (name controls by what they say or do): pass.
- W10 (no UI framework names): pass.
- W11 (card title 2 to 5 words, one-line description, emoji from table): pass.
- W12 (numbered steps with bold title alone on first line): pass.
- W13 (troubleshooting as plain details block, no style prop): pass.
- W14 (internal links use docs path, not the live product site): pass.
- W15 (link text says where it goes, not "here"): pass. "Image deploy fails".
- W16 (no screenshots or images): pass.

## Tickets

### deploy-1: Add doc type
- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to the frontmatter.
- **Problem:** The frontmatter (lines 1 to 8) has no `doc_type` key.
- **Rule:** FORMAT.MD, "Doc type frontmatter": every doc must declare its type.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

### deploy-2: Remove content
- **Type:** Remove content
- **Title:** Remove the "Verify and manage updates" step from the steps.
- **Problem:** Step 7, "**Verify and manage updates**" under "## Deploy your Docker image", says to open the capsule URL on Details, set Network port, and use Image Updates and Deployments for later changes. It is labelled remove and comes after the goal.
- **Rule:** how_to_format.md, Steps: "Steps contain only the actions needed to reach the goal" and "The last step must end with the reader seeing the goal." FORMAT.MD, Check 1: remove instructions must not be inside Steps.
- **Change:** Delete Step 7. Step 6, "**Pull and deploy**", becomes the last step and already ends with the goal.
- **Done when:** The numbered list under "## Deploy your Docker image" ends at Step 6, and no link to Image Updates, Deployments, or Network port remains in the steps.

### shared-container-requirements
- **Type:** Shared page
- **Title:** Create the shared Container requirements page.
- **Problem:** Card 3 in "## Prerequisites" points to a product page, not to docs/shared/. Check 2 requires a shared page for each prerequisite.
- **Rule:** how_to_format.md, Prerequisites: "`href`: the shared page that explains how to do it." writing_style.md: "Shared prerequisite pages live in `docs/shared/`."
- **Change:** Create `docs/shared/container-requirements.md`. Outline, from the card's description "Port and listen address.": the port the container must listen on, the listen address it must bind to, and what to check before deploying. Reports and open pull requests were not checked for an existing ticket for this page (not in scope for this run).
- **Done when:** `docs/shared/container-requirements.md` exists, has a valid slug, and Card 3 links to it.

### deploy-3: Format fix
- **Type:** Format fix
- **Title:** Point the Container requirements card at the shared page.
- **Problem:** Card 3 `href: '/products/docker-capsule/container-requirements'` is not a page in docs/shared/.
- **Rule:** how_to_format.md, Prerequisites, R8. writing_style.md, W4.
- **Change:** Change the card 3 `href` to `'/docs/shared/container-requirements'`. Depends on shared-container-requirements.
- **Done when:** Card 3's href begins with `/docs/shared/`, and the page it points to exists (Check 3 confirms it).

## Proposed outline

- **# Deploy Your Existing Container Image**
- Intro, two sentences: as in the current doc (the run ends with Pull & Deploy started on the Deploy tab). No images or tips.
- **## Prerequisites**: one DocCardList with three cards: 👤 Code Capsules account (/docs/shared/create-an-account), 📦 A Space (/docs/shared/create-a-space), 📋 Container requirements (/docs/shared/container-requirements).
- **## Deploy your Docker image**: numbered steps 1 to 6 as in the current doc. Step 6 is the last step.
- **## Troubleshooting**: one details entry, "Image deploy fails", as in the current doc.
