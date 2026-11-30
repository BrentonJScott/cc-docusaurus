# Format report: create-a-documentdb-capsule

- Run: 2026-11-30-0900
- Doc: docs/shared/create-a-documentdb-capsule.md
- Doc type: How-to guide (`doc_type: how-to`, matches page)
- Template: formats/how_to_format.md
- Feature/goal: shared page. Goal from description: create a MongoDB-compatible DocumentDB Capsule so you have a database to configure.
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
| Check 1: Content | fail | plan and resource values missing |
| Check 2: Prerequisites | pass | account and Space linked, targets exist |
| Check 3: Links | pass | create-an-account and create-a-space exist |
| Check 4: Format and style | pass | sections and card list match template |

## Tickets
### create-a-documentdb-capsule-1
- **Type**: Format fix
- **Title**: State the exact values the capsule depends on
- **Problem**: Step 3 "Choose plan and resources": "choose a **Plan** and configure **CPU**, **RAM**, **Storage**, and **Replicas**." No plan or values are given. Step 4 repeats **Plan & Deploy**, the same screen as step 3.
- **Rule**: `how_to_format.md`, Steps: every value the goal depends on must be stated exactly (plan, ...); do not write "your plan" or offer options. Check 1: value missing or unclear.
- **Change**: [ ] Name the exact plan and the CPU, RAM, Storage and Replicas values. [ ] Merge steps 3 and 4 into one step for the **Plan & Deploy** screen, or explain why they are separate. [ ] Keep the last step saying the build is in progress.
- **Done when**: each value the capsule needs is named exactly and no step offers alternatives.

## Proposed outline
- Title and description
- Prerequisites: cards for account and Space
- Steps: Start the capsule wizard; Choose the capsule type, Team, and Space; Choose the plan (named); Create the capsule; Check the result
- Troubleshooting: capsule not created
