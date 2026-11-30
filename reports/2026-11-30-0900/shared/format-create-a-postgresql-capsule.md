# Format report: Create a PostgreSQL Capsule

- Run: 2026-11-30-0900
- Doc: docs/shared/create-a-postgresql-capsule.md
- Doc type: how-to (from `doc_type` frontmatter; matches the page)
- Template: formats/how_to_format.md
- Feature and goal: Create a PostgreSQL Capsule (GOAL: database capsule build in progress on Builds)
- Format check: fail

## Content list
1. (Prerequisites) Code Capsules account card: prerequisite, under `## Prerequisites`
2. (Prerequisites) A Space card: prerequisite, under `## Prerequisites`
3. (Steps) Start the wizard, click + and select New Capsule: goal
4. (Steps) On Capsule Details choose PostgreSQL, Team, Space: goal
5. (Steps) "Choose a plan. Click **Next**.": goal, plan value unclear
6. (Steps) Enter a Capsule Name and click Create Capsule: goal
7. (Steps) Open Deploy > Builds; build in progress: goal
8. (Troubleshooting) Capsule not created entry: troubleshooting

## Check results
| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | pass | `doc_type: how-to` matches |
| Check 1: Content | fail | Step 3 "Choose a plan." gives no plan; a value the goal depends on is unclear |
| Check 2: Prerequisites | pass | Account and Space are cards linking existing shared pages |
| Check 3: Links | pass | /docs/shared/create-an-account and /docs/shared/create-a-space exist |
| Check 4: Format and style | pass | Sections, order, bold step titles and details blocks follow the template |

## Tickets

### create-a-postgresql-capsule-1
- **Type**: Format fix
- **Title**: State the exact plan in the plan step
- **Problem**: Under `## Create your ...`, step 3 **Choose the plan** reads "Choose a plan. Click **Next**." No plan is named.
- **Rule**: `how_to_format.md`, Steps: "Every value the goal depends on must be stated exactly: plan... Don't write 'your plan'." Also FORMAT.MD Check 1, how-to.
- **Change**: Name the plan to select on **Plan** (for example the smallest/default plan the capsule needs), and start the description with the screen name in bold.
- **Done when**: Step 3 names a specific plan and nothing in the steps says "a plan".

## Proposed outline
- Frontmatter (unchanged), DocCardList import, `# ` title, one-sentence description
- `## Prerequisites`: cards for account and Space
- `## Create your ...`: 1 Start the wizard; 2 Choose type, Team, Space; 3 Choose the plan (named plan, on **Plan**); 4 Create the capsule; 5 Final check showing the goal
- `## Troubleshooting`: one details entry
