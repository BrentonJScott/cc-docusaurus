# Format check: docs/products/docker-capsule/configure.md

## Header

- Run timestamp: 2026-11-30-1153
- Doc file: docs/products/docker-capsule/configure.md
- Doc type: how-to (frontmatter `doc_type: how-to` matches the page; no Add doc type or Wrong doc type ticket)
- Template used: formats/how_to_format.md (with formats/writing_style.md)
- Feature and goal: Configure a Docker Container (GOAL: Expect to see updated capsule parameters and environment variables saved)
- Format check: fail

## Content list

Numbered in reading order. Labels: goal, prerequisite, remove, or troubleshooting (a required template section, so it is not a goal, prerequisite, or remove item).

Under `## Prerequisites`:
1. Card "Code Capsules account" (link /docs/shared/create-an-account): prerequisite
2. Card "A Space" (link /docs/shared/create-a-space): prerequisite
3. Card "Docker Capsule" (link /docs/shared/create-a-docker-capsule): prerequisite

Under `## Configure your Docker capsule`, Step 1 "Edit build settings (Git only)":
4. In Capsule Parameters, click Edit next to Build: goal
5. Set Docker File and Docker Build Context, as described in the capsule parameters reference: goal
6. Save to trigger a rebuild: goal

Step 2 "Edit runtime settings":
7. Click Edit next to Runtime: goal
8. Set Network port, Health Check, Endpoint, and, for Manual, Timeout (seconds) and Time to First Check (seconds): goal
9. Click Save, then confirm: goal
10. The capsule redeploys without a new build: goal

Step 3 "Set environment variables":
11. Open the Config tab, click Key/Val Editor or Text Editor in Environment Variables, enter Name and Value, then click Save: goal

Step 4 "Check your changes":
12. Capsule Parameters shows the new values, and Environment Variables lists the saved variables: goal (end state)

Under `## Troubleshooting`:
13. Changes did not save: refresh the Capsule page and confirm Save was clicked on the correct section: troubleshooting

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | pass | All steps are goal items inside `## Steps`. No prerequisite or remove items sit in the steps. Step 4 ends with the reader seeing the updated values and saved variables. `## Goal` is not in the how-to template, so it is not compared. |
| Check 2: Prerequisites | yes | pass | The three prerequisites are cards in `## Prerequisites`, each linked to a page in docs/shared/ that exists. None is explained on the page. |
| Check 3: Links | yes | pass | Internal links resolve: /docs/shared/create-an-account, /docs/shared/create-a-space, /docs/shared/create-a-docker-capsule, /docs/products/docker-capsule/configure-reference, /docs/products/docker-capsule/configure-concepts. The doc has no images. |
| Check 4: Format and style | yes | fail | Rule W8 fails: "Save to trigger a rebuild." is not bold. |

### Check 4 checklist

Template rules (how_to_format.md):
- R1: pass. Built-in pieces only; no style prop, custom component, or other file.
- R2: pass. Sections are Title and description, Prerequisites, Configure your Docker capsule, Troubleshooting, in that order, with no others.
- R3: pass. `import DocCardList from '@theme/DocCardList';` comes directly after the frontmatter.
- R4: pass. One `#` title.
- R5: pass. The description says the reader sees updated values and saved variables, which matches the goal.
- R6: pass. Between the title and `## Prerequisites` there is only the repeated description sentence.
- R7: pass. Prerequisites is one `<DocCardList>` with three items.
- R8: pass. Every item has `type: 'link'`.
- R9: pass. Every href is /docs/shared/<page>.
- R10: pass. Labels are "Code Capsules account" (3 words), "A Space" (2), "Docker Capsule" (2), each with one leading emoji.
- R11: pass. Each description is one line.
- R12: pass. Emoji follow the writing_style.md table (person for account, box for space, tool for how-to guide).
- R13: pass. No prerequisite is explained on the page.
- R14: pass. Heading "## Configure your Docker capsule" matches `## <Verb> your <Thing>`.
- R15: pass. Steps are one numbered list directly under the heading.
- R16: pass. Each step has a bold title alone on its first line. No "Step N:" labels.
- R17: pass. Step 1 has 3 sentences. Step 2 has a bulleted list of values, and its prose has 3 sentences ending in terminal punctuation. Steps 3 and 4 have 2 and 1 sentences.
- R18: pass (subjective, no contrary evidence). Steps contain only goal actions.
- R19: pass. Screens are named in bold: **Capsule Parameters**, **Config**, **Environment Variables**.
- R20: pass. No images, tips, or admonitions in the steps.
- R21: pass. Step 4 ends with the reader seeing the updated values and saved variables.
- R22: pass. Troubleshooting has one entry.
- R23: pass. The entry is one `<details>` block with a one-line `<summary>`.
- R24: pass. The body is two sentences: the cause (changes start a rebuild or redeploy), then the fix (refresh, confirm Save).
- R25: pass. Blank lines follow `</summary>` and precede `</details>`.

Style rules (writing_style.md):
- W1: pass. Frontmatter has slug, title, description, sidebar_label, doc_version: drift, and doc_type.
- W2: pass. One `#` title, with the description repeated directly under it.
- W3: pass. DocCardList is imported between the frontmatter and the title.
- W4: pass. Prerequisites link to docs/shared/ pages and do not repeat their steps.
- W5: pass. Steps address the reader as "you" and use imperatives ("In **Capsule Parameters**, click **Edit**"). Step 4 is descriptive, so this is treated as doubtful and passes.
- W6: pass. No "simply", "just", or "easy" (grep, no matches).
- W7: fail. UI labels must be bold. Step 1 reads "Save to trigger a rebuild." with "Save" unbolded. Steps 2 and 3 and the troubleshooting body bold "**Save**".
- W8: pass. Typed values use code format; none are shown in the doc.
- W9: pass. Controls are named by label ("Edit next to Build"), not by colour or position alone.
- W10: pass. No UI framework is named.
- W11: pass. Prerequisites and Next steps use DocCardList, not bullets.
- W12: pass. Card titles are 2 to 5 words and descriptions are one line.
- W13: pass. Emoji come from the writing_style.md table.
- W14: pass. Step lists use bold titles on their own line, a blank line, then indented descriptions.
- W15: pass. Troubleshooting is a plain `<details>` block with no style prop.
- W16: pass. Internal links use docs paths.
- W17: pass. Link text names the destination ("capsule parameters reference", "Docker Capsule settings explained"). No "here".
- W18: pass. No images or screenshots.
- W19: pass. The page is one type (how-to).

Result: 1 failed rule (W7).

## Tickets

### configure-1

- ID: configure-1
- Type: Format fix
- Title: Bold the Save label in the Build step
- Problem: In `## Configure your Docker capsule`, step 1 "Edit build settings (Git only)" reads: "Save to trigger a rebuild." The UI label "Save" is not bold.
- Rule: `writing_style.md`, Words: "Put UI labels in bold, exactly as they appear on screen."
- Change: Change "Save to trigger a rebuild." to "**Save** to trigger a rebuild." Make no other change.
- Done when: The word Save in step 1 is bold, the same as **Save** in steps 2 and 3 and in the troubleshooting entry, and the format check's W7 passes.

## Proposed outline

- Title: `# Configure Your Docker Container`, with the description sentence under it
- `## Prerequisites`: one DocCardList with three cards (Code Capsules account, A Space, Docker Capsule)
- `## Configure your Docker capsule`: numbered steps
  1. **Edit build settings (Git only)**: click Edit next to Build in Capsule Parameters; set Docker File and Docker Build Context; **Save** to trigger a rebuild
  2. **Edit runtime settings**: click Edit next to Runtime; set Network port, Health Check, Endpoint, and (for Manual) Timeout and Time to First Check; click Save, then confirm; the capsule redeploys
  3. **Set environment variables**: open the Config tab; click Key/Val Editor or Text Editor; enter Name and Value; click Save
  4. **Check your changes**: Capsule Parameters shows the new values; Environment Variables lists the saved variables
- `## Troubleshooting`: one details entry, "Changes did not save"
