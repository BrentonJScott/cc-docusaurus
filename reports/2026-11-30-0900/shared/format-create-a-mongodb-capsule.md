# Format report: create-a-mongodb-capsule

- Run: 2026-11-30-0900
- Doc: docs/shared/create-a-mongodb-capsule.md
- Doc type: How-to guide (`doc_type: how-to`, matches page)
- Template: formats/how_to_format.md
- Feature/goal: shared page. Goal from description: create a MongoDB Capsule so you have a database to monitor or upgrade.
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
| Check 1: Content | fail | database type, plan and version unspecified; offers options |
| Check 2: Prerequisites | pass | account and Space linked, targets exist |
| Check 3: Links | pass | create-an-account and create-a-space exist |
| Check 4: Format and style | pass | sections and card list match template |

## Tickets
### create-a-mongodb-capsule-1
- **Type**: Format fix
- **Title**: State the exact values the capsule depends on
- **Problem**: Step 2 says "choose the MongoDB database type (Dedicated or Shared)" (an option, not one path). Step 3 says "Choose a plan and a MongoDB version." with no plan or version named.
- **Rule**: `how_to_format.md`, Steps: every value the goal depends on must be stated exactly (plan, ...); do not write "your plan" or offer options. Check 1: value missing or unclear.
- **Change**: [ ] Pick one database type (Dedicated or Shared) and state it. [ ] Name the exact plan and MongoDB version. [ ] Start steps 3 and 4 with their screen name in bold.
- **Done when**: each value the capsule needs is named exactly and no step offers alternatives.

## Proposed outline
- Title and description
- Prerequisites: cards for account and Space
- Steps: Start the capsule wizard; Choose the capsule type, Team, and Space; Choose the plan (named); Create the capsule; Check the result
- Troubleshooting: capsule not created
