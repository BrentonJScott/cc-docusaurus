# Format report: deploy.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/products/frontend-capsule/deploy.md`
- **Doc type:** Explanation
- **Template:** `formats/explanation_format.md`
- **Format check:** pass

## Content list

1. explain: what Frontend Capsules and the framework guides are, `## Overview`
2. explain: why one hosting path helps, `## Why it matters`
3. explain: build command and output directory flow, `## How it works`
4. explain: when to use plus table and Docker Capsule alternative, `## When to use it`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | pass | Understanding only; no steps or fact-list sections. |
| Check 2: Prerequisites | not applicable | Explanation. |
| Check 3: Links | pass | Static deploy, container deploy, static-html, and docker-capsule/git/deploy all exist; three Related cards. |
| Check 4: Format and style | pass | Required sections in order; Related is one DocCardList. |

## Tickets

### deploy-1

- **Type:** Add doc type
- **Title:** Add `doc_type: explanation` to frontmatter.
- **Problem:** The frontmatter of `docs/products/frontend-capsule/deploy.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter: every doc must declare its type.
- **Change:** Add `doc_type: explanation` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: explanation`.

## Proposed outline

Not needed: the doc passes every check except `doc_type`.
