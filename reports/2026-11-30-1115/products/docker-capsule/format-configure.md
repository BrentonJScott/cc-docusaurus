# Format report: configure

## Header
- Run timestamp: 2026-11-30-1115
- Doc file: `docs/products/docker-capsule/configure.md`
- Doc type: how-to (`doc_type: how-to` in frontmatter, matches the page)
- Template used: `formats/how_to_format.md`
- Feature and goal: Configure a Docker Container (GOAL: Expect to see updated capsule parameters and environment variables saved)
- Note: `DOCUMENTED_FEATURES.md` is not in the repo. The goal above comes from the run request.
- Format check: fail

## Content list

Under the title and description:
1. Update the capsule parameters and environment variables ... When you finish, your saved values appear on the **Config** tab. (`goal`, description, under `# Configure Your Docker Container`)

Under `## Prerequisites`:
2. Code Capsules account, `/docs/shared/create-an-account`. (`prerequisite`, card)
3. A Space, `/docs/shared/create-a-space`. (`prerequisite`, card)
4. Docker Capsule, `/docs/shared/deploy-a-docker-capsule`. (`prerequisite`, card)

Under `## Configure your Docker container`:
5. **Open Config**: in your Space, open the Docker Capsule and click the **Config** tab. (`goal`, step 1)
6. **Save the build parameters**: set **Docker File** and **Docker Build Context**, click **Save**, then confirm. Saving rebuilds and deploys. (`goal`, step 2)
7. **Save the runtime parameters**: set **Network port**, **Health Check**, and **Endpoint**, click **Save**, then confirm. Saving redeploys without a new build. (`goal`, step 3)
8. **Save the environment variables**: in **Key/Val Editor**, enter **Name** and **Value**, click **Save**. The capsule restarts, and **Config** shows the new values and variables. (`goal`, step 4, last step ends with the goal)

Under `## Troubleshooting`:
9. **Changes did not save**: refresh the page and confirm you clicked **Save** on the correct section. Some changes start a rebuild or redeploy that takes a few minutes. (`goal`, troubleshooting entry. Its body is fix first, cause second. See R25.)

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | pass | Items 5 to 8 are goal steps inside `## Configure your Docker container`. Items 2 to 4 are prerequisites inside `## Prerequisites`. No `remove` items. The last step shows the goal state. The description matches the goal. |
| Check 2: Prerequisites | pass | All three prerequisites are cards in `## Prerequisites`. Each links to a shared page that exists in `docs/shared/`. None is explained on the page. |
| Check 3: Links | pass | Internal links point to `docs/shared/create-an-account.md`, `create-a-space.md`, and `deploy-a-docker-capsule.md`, which all exist. No images. No live-site links. |
| Check 4: Format and style | fail | R25 fails. All other rules pass. |

## Check 4 rule checklist

Template and style rules, from `how_to_format.md` (H) and `writing_style.md` (W).

- R1 (H7) Built-in pieces only, no custom components, CSS, `style` props, or other files: pass. Text: `<DocCardList .../>` and plain `<details>`, no `style=`.
- R2 (H37, H46) Sections in order, no others: pass. Title and description, `## Prerequisites`, `## Configure your Docker container`, `## Troubleshooting`. No Goal, Screenshots, Setup, Next steps, or Video guides.
- R3 (H65) `import DocCardList` directly after frontmatter: pass. Text: `import DocCardList from '@theme/DocCardList';`
- R4 (H66) One `#` title: pass. Text: `# Configure Your Docker Container`.
- R5 (H67) One or two sentences under the title repeat the description and match the goal: pass. Text: "Update the capsule parameters and environment variables ... your saved values appear on the **Config** tab."
- R6 (H68) Nothing between title and `## Prerequisites` except that paragraph: pass.
- R7 (H73) Prerequisites are one `DocCardList`, one item per prerequisite: pass. Three items.
- R8 (H75, W65) Card `href` is `/docs/shared/<page>`, never the live site: pass.
- R9 (H76, W30) Card label is one emoji then two to five words: pass. Text: "👤 Code Capsules account", "📦 A Space", "🛠️ Docker Capsule".
- R10 (H77, W30) Card description is one line: pass.
- R11 (H78, W31) Emoji comes from the `writing_style.md` table (👤 account, 📦 workspace, 🛠️ How-to guide): pass.
- R12 (H79) Prerequisites are not explained on the page: pass.
- R13 (H80) Shared pages linked by a prerequisite exist: pass. See Check 2.
- R14 (H84) Heading is `## <Verb> your <Thing>`: pass. Text: `## Configure your Docker container`.
- R15 (H85) Steps are one numbered list directly under the heading: pass.
- R16 (H86, W46) Each step title is bold alone on its first line, with no "Step N:": pass. Text: `**Open Config**`, `**Save the build parameters**`, `**Save the runtime parameters**`, `**Save the environment variables**`.
- R17 (H87, sentence-count test) Step descriptions are one to three sentences, or a bulleted list of values: pass. Prose sentences are at most three per step. Multi-value steps 2 to 4 use bullets.
- R18 (H88) Steps contain only goal actions: pass.
- R19 (H89) Each step is one action or screen, and visible screen names are bold: pass. Text: `**Capsule Parameters**`, `**Config**`, `**Key/Val Editor**`.
- R20 (H90) Steps have no images, tips, or admonitions: pass.
- R21 (H91) Last step ends with the reader seeing the goal: pass. Text: "...**Config**, **Capsule Parameters** shows your new **Build** and **Runtime** values and the environment variables list shows your new names and values."
- R22 (H95) Troubleshooting has at least one entry: pass.
- R23 (H96, W53) Each entry is one plain `<details>` block: pass.
- R24 (H97) `<summary>` is one line: pass. Text: `<summary>Changes did not save</summary>`.
- R25 (H98) Body is one or two sentences, cause and then fix: **fail**. Text: "Refresh the Capsule page and confirm you clicked **Save** on the correct section. Some changes start a rebuild or redeploy that takes a few minutes." The first sentence is the fix. The cause comes second.
- R26 (H99) Blank line after `</summary>` and before `</details>`: pass.
- R27 (H103 to H111, W13) Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`: pass. Non-empty.
- R28 (W14) One `#` title, with the description repeated under it: pass.
- R29 (W15) `DocCardList` import between frontmatter and title: pass.
- R30 (W16) Prerequisite pages are linked from `docs/shared/`, not repeated: pass.
- R31 (W19) Reader is addressed as "you", and steps are imperative: pass.
- R32 (W21) UI labels are bold: pass.
- R33 (W22) Typed or selected values are in code format: pass. Text: `/Dockerfile`, `/`, `3000`.
- R34 (W24) No UI framework names: pass.
- R35 (W23) Controls are named by what they say or do: pass.
- R36 (W20) No "simply", "just", or "easy": pass. Text absent.
- R37 (W65 to W66) Internal links use docs paths, and link text is never "here": pass. Text absent.
- R38 (W67) No screenshots or images: pass.

## Tickets

### configure-1
- **Type:** Format fix
- **Title:** Reorder the troubleshooting body to give the cause before the fix
- **Problem:** Under `## Troubleshooting`, `<summary>Changes did not save</summary>` has the body "Refresh the Capsule page and confirm you clicked **Save** on the correct section. Some changes start a rebuild or redeploy that takes a few minutes." The fix comes first and the cause comes second.
- **Rule:** `how_to_format.md`, Troubleshooting: "Body: one or two sentences, the cause and then the fix." (line 98, checklist R25)
- **Change:** Replace the body with: "Some changes start a rebuild or redeploy that takes a few minutes. Refresh the Capsule page and confirm you clicked **Save** on the correct section." Keep the two sentences, the order, and the `<details>` structure.
- **Done when:** The first body sentence states the cause, the second states the fix, and checklist R25 passes on re-check.

## Proposed outline

- Frontmatter: `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: how-to`. Keep as is.
- `import DocCardList from '@theme/DocCardList';`
- `# Configure Your Docker Container`, then the description sentences. Keep as is.
- `## Prerequisites`: one `DocCardList` with three cards (account, Space, Docker Capsule). Keep as is.
- `## Configure your Docker container`: numbered steps, each with a bold title: **Open Config**, **Save the build parameters**, **Save the runtime parameters**, **Save the environment variables**. Keep as is.
- `## Troubleshooting`: one `<details>` entry, "Changes did not save", with the body reordered per configure-1.
