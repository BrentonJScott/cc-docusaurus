# Format report: index.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/agentic-automation/index.md`
- **Doc type:** Explanation
- **Template:** `formats/explanation_format.md`
- **Format check:** pass

## Content list

1. explain: framework overview, `## Overview`
2. explain: problem and audience, `## Why it matters`
3. explain: determinism, microservice agents, git as source of truth, `## How it works`
4. explain: when to use plus comparison table, `## When to use it`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | pass | Understanding only; no steps. |
| Check 2: Prerequisites | not applicable | Explanation. |
| Check 3: Links | pass | Both Related links (agent-capsule/configure, agent-capsule/scale) exist; two cards. |
| Check 4: Format and style | pass | Required sections in order; Related is one DocCardList. |

## Tickets

### index-1

- **Type:** Add doc type
- **Title:** Add `doc_type: explanation` to frontmatter.
- **Problem:** The frontmatter of `docs/agentic-automation/index.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter: every doc must declare its type.
- **Change:** Add `doc_type: explanation` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: explanation`.

## Proposed outline

Not needed: the doc passes every check except `doc_type`.
