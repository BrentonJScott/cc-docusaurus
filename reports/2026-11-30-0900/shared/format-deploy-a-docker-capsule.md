# Format report: Deploy a Docker Capsule

- Run: 2026-11-30-0900
- Doc: docs/shared/deploy-a-docker-capsule.md
- Doc type: how-to (from `doc_type` frontmatter; matches the page)
- Template: formats/how_to_format.md
- Feature and goal: Deploy a Docker Capsule (GOAL: running capsule to configure, latest build finished)
- Format check: fail

## Content list
1. (Prerequisites) Account, Space, GitHub connected cards: prerequisite, under `## Prerequisites`
2. (Steps) "Follow [Host Your Dockerfile From Git](...) from the first step to the last.": remove (link to another guide; no goal action stated), under `## Deploy your Docker Capsule`
3. (Steps) Open the Docker Capsule, Deploy > Builds, confirm latest build finished: goal
4. (Troubleshooting) Build fails immediately: troubleshooting

## Check results
| Check | Status | Reason |
|---|---|---|
| Step 1: doc type | pass | `doc_type: how-to` matches |
| Check 1: Content | fail | Step 1 delegates to another guide instead of giving the goal steps; repo, branch, plan, Dockerfile location not stated |
| Check 2: Prerequisites | pass | Three linked cards; targets exist |
| Check 3: Links | pass | /docs/shared/connect-github, create-an-account, create-a-space and /docs/products/docker-capsule/git/deploy all exist |
| Check 4: Format and style | fail | Step 1 contains an inline link to another guide; steps must only contain goal actions with exact values |

## Tickets

### deploy-a-docker-capsule-1
- **Type**: Missing goal step
- **Title**: Write out the Docker Capsule deploy steps
- **Problem**: Under `## Deploy your Docker Capsule`, step 1 **Deploy the capsule** reads "Follow Host Your Dockerfile From Git from the first step to the last." The goal steps (capsule type, Team, Space, plan, repo, branch, Dockerfile location, build context, create) are not on this page.
- **Rule**: FORMAT.MD Check 1 how-to: goal instructions must be in `## Steps`, "remove" includes links to other guides; `how_to_format.md`, Steps: one step per wizard screen with exact values.
- **Change**: Replace step 1 with one step per wizard screen (Capsule Details, Plan, Git repository and branch, Docker settings, Create), stating each value exactly, then keep the final confirm step.
- **Done when**: The steps reach a finished build with no link to another guide inside `## Steps`.

### deploy-a-docker-capsule-2
- **Type**: Remove content
- **Title**: Remove the inline guide link from step 1
- **Problem**: Step 1 links to `/docs/products/docker-capsule/git/deploy`.
- **Rule**: FORMAT.MD Check 1: links to other guides are `remove` inside Steps.
- **Change**: Delete the link (optionally move it out of the page).
- **Done when**: `## Steps` contains no link to another guide.

## Proposed outline
- Frontmatter, DocCardList import, title, description
- `## Prerequisites`: account, Space, GitHub connected cards
- `## Deploy your Docker Capsule`: 1 Start the capsule wizard; 2 Choose type, Team, Space; 3 Choose the plan (named); 4 Connect the repository and branch; 5 Set Dockerfile location and build context; 6 Create the capsule; 7 Confirm the build finished
- `## Troubleshooting`: details entries
