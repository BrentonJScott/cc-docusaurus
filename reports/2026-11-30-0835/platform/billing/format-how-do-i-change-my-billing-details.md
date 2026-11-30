# Format report: how-do-i-change-my-billing-details.md

- **Run:** 2026-11-30-0835
- **Doc file:** `docs/platform/billing/how-do-i-change-my-billing-details.md`
- **Doc type:** How-to guide
- **Template:** `formats/how_to_format.md`
- **Feature / goal source:** the doc's own intro (no `## Goal` section) plus `reports/2026-11-25-0828/platform/billing/format-how-do-i-change-my-billing-details.md` (Feature: Change billing details; Goal: Expect saved billing contact details to match what the reader entered).
- **Format check:** pass

## Content list

1. prerequisite: Code Capsules account card, `## Prerequisites`
2. goal: Click **Billing**, `## Update your billing details` step 1
3. goal: **Billing Details** > **Edit**, update details, step 2
4. goal: **Save**; section shows updated information, step 3
5. troubleshooting entry (1), `## Troubleshooting`

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | pass | Steps reach the goal and the last step states what the reader sees. |
| Check 2: Prerequisites | pass | Account linked to existing docs/shared/create-an-account. |
| Check 3: Links | pass | Link resolves; no images. |
| Check 4: Format and style | pass | Steps heading is `## Update your billing details`; sections match template. |

## Tickets

### how-do-i-change-my-billing-details-1

- **Type:** Add doc type
- **Title:** Add `doc_type: how-to` to frontmatter.
- **Problem:** The frontmatter of `docs/platform/billing/how-do-i-change-my-billing-details.md` has no `doc_type` field.
- **Rule:** `FORMAT.MD`, Doc type frontmatter: every doc must declare its type.
- **Change:** Add `doc_type: how-to` to the frontmatter.
- **Done when:** The frontmatter contains `doc_type: how-to`.

## Proposed outline

Not needed: the doc passes every check except `doc_type`.
