# Format report: create-a-persistent-storage-capsule

- Run: 2026-11-30-0900
- Doc: docs/shared/create-a-persistent-storage-capsule.md
- Doc type: How-to guide (`doc_type: how-to`, matches page)
- Template: formats/how_to_format.md
- Feature/goal: shared page. Goal from description: create a Persistent Storage Capsule so you have storage to view logs for.
- Format check: fail

## Content list
1. Sign up for a Code Capsules account - prerequisite - Prerequisites (card)
2. Create a Space - prerequisite - Prerequisites (card)
3. Start the capsule wizard (+, New Capsule) - goal - Steps
4. Choose capsule type, Team, Space - goal - Steps
5. Choose plan/resources - goal - Steps
6. Enter a Capsule Name and create the capsule - goal - Steps
7. Check the result - goal - Steps
8. Troubleshooting: capsule not created - n/a - Troubleshooting

## Check results
| Check | Status | Reason |
|---|---|---|
| Step 1 doc type | pass | matches |
| Check 1: Content | fail | plan unspecified |
| Check 2: Prerequisites | pass | account and Space linked, targets exist |
| Check 3: Links | pass | create-an-account and create-a-space exist |
| Check 4: Format and style | pass | sections and card list match template |

## Tickets
### create-a-persistent-storage-capsule-1
- **Type**: Format fix
- **Title**: State the exact values the capsule depends on
- **Problem**: Step 3 says "Choose a plan." with no plan named. Steps 3 and 4 do not name their wizard screen.
- **Rule**: `how_to_format.md`, Steps: every value the goal depends on must be stated exactly (plan, ...); do not write "your plan" or offer options. Check 1: value missing or unclear.
- **Change**: [ ] Name the exact plan to choose. [ ] Start steps 3 and 4 with their screen name in bold, e.g. "On **Plan**, ...".
- **Done when**: each value the capsule needs is named exactly and no step offers alternatives.

## Proposed outline
- Title and description
- Prerequisites: cards for account and Space
- Steps: Start the capsule wizard; Choose the capsule type, Team, and Space; Choose the plan (named); Create the capsule; Check the result
- Troubleshooting: capsule not created
