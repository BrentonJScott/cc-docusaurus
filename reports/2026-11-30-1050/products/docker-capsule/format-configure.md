# Format report: configure

- Run timestamp: 2026-11-30-1050
- Doc file: `docs/products/docker-capsule/configure.md`
- Doc type: how-to (frontmatter `doc_type: how-to` matches the page)
- Template used: `formats/how_to_format.md` (with `formats/writing_style.md`)
- Feature and goal: Configure a Docker Container (GOAL: Expect to see updated capsule parameters and environment variables saved)
- Format check: fail

Note: `DOCUMENTED_FEATURES.md` does not exist in the repo. The feature and goal above come from the run input.

## Content list (Check 1)

1. Under title, description: "Update the capsule parameters and environment variables ... your saved values appear on the **Config** tab." Label: description. Heading: `# Configure Your Docker Container`.
2. "Sign up and open your Personal Team." Label: prerequisite. Heading: `## Prerequisites` (card: Code Capsules account).
3. "Create a Space to deploy into." Label: prerequisite. Heading: `## Prerequisites` (card: A Space).
4. "Create the Capsule first." Label: prerequisite. Heading: `## Prerequisites` (card: Docker Capsule).
5. "In your Space, open the Docker Capsule and click the **Config** tab." Label: goal. Heading: `## Configure your Docker container`, step 1 **Open Config**.
6. Build parameters: set **Docker File** and **Docker Build Context**, click **Save**, confirm, saving rebuilds and deploys. Label: goal. Heading: `## Configure your Docker container`, step 2 **Save the build parameters**.
7. Runtime parameters: set **Network port**, set **Health Check** and **Endpoint**, click **Save**, confirm, saving redeploys. Label: goal. Heading: `## Configure your Docker container`, step 3 **Save the runtime parameters**.
8. Environment variables: click **Key/Val Editor**, enter **Name** and **Value**, click **Save**, the capsule restarts. Label: goal. Heading: `## Configure your Docker container`, step 4 **Save the environment variables**.
9. End state: "**Capsule Parameters** and the environment variables now show the values you saved." Label: goal (end of last step). Heading: `## Configure your Docker container`, step 4.
10. Troubleshooting entry "Changes did not save": refresh and confirm Save, some changes start a rebuild. Label: troubleshooting (required section, not a step). Heading: `## Troubleshooting`.

## Check results

| Check | Applies to how-to | Status | Reason |
|---|---|---|---|
| Check 1: Content | yes | pass | Steps 1-4 reach the goal. The last step shows the saved values. No prerequisite or remove items sit in Steps. No `## Goal` section. |
| Check 2: Prerequisites | yes | pass | Three cards in `## Prerequisites`. Each links to an existing page in `docs/shared/`: `create-an-account`, `create-a-space`, `deploy-a-docker-capsule`. |
| Check 3: Links | yes | pass | All three internal links resolve to existing shared pages. No images. No live-site links. |
| Check 4: Format and style | yes | fail | R16 fails for steps 2, 3 and 4 (see checklist). |

## Check 4 checklist

Rule sources: `how_to_format.md` (H) and `writing_style.md` (W). Emoji table rules are not checked, per FORMAT.MD.

- R1 (H, Built-in pieces): pass. Uses `DocCardList` and plain `<details>`. No custom components, CSS, or `style` props.
- R2 (H, Sections): pass. `## Prerequisites`, `## Configure your Docker container`, `## Troubleshooting`, in order. No other sections.
- R3 (H, Steps heading): pass. `## Configure your Docker container` matches `## <Verb> your <Thing>`.
- R4 (H, Title and description): pass. `import DocCardList from '@theme/DocCardList';` directly after frontmatter.
- R5 (H, Title and description): pass. One `#` title.
- R6 (H, Title and description): pass. Two sentences under the title repeat the description. They match the goal.
- R7 (H, Title and description): pass. Nothing between the title and `## Prerequisites`.
- R8 (H, Prerequisites): pass. One `<DocCardList>` with three items, one per prerequisite.
- R9 (H, Prerequisites): pass. Every item has `type: 'link'`.
- R10 (H, Prerequisites): pass. Every `href` is `/docs/shared/<page>`.
- R11 (H, Prerequisites): pass. Labels are 2-3 words after the emoji: "Code Capsules account", "A Space", "Docker Capsule".
- R12 (H, Prerequisites): pass. Each description is one line.
- R13 (H, Prerequisites): pass. No prerequisite is explained on the page.
- R14 (H, Steps): pass. One numbered list directly under the heading.
- R15 (H, Steps): pass. Each item starts with a bold title on its own line. No "Step N:".
- R16 (H, Steps): **fail.** The rule is "one to three short sentences, or a short bulleted list when the reader enters several values on one screen." Counted by terminal punctuation:
  - Step 2 "Save the build parameters" has 4 sentences: "In **Capsule Parameters**, click **Edit** next to **Build**." / "Set **Docker File** ... (the default is `/`)." / "Click **Save**, then confirm." / "Saving rebuilds and deploys the capsule."
  - Step 3 "Save the runtime parameters" has 5 sentences: "In **Capsule Parameters**, click **Edit** next to **Runtime**." / "Set **Network port** ... (the default is `3000`)." / "Set **Health Check** and enter the **Endpoint** your application responds to." / "Click **Save**, then confirm." / "Saving redeploys the capsule without a new build."
  - Step 4 "Save the environment variables" has 4 sentences: "In the environment variables section of **Config**, click **Key/Val Editor**." / "Enter the variable **Name** and **Value**, then click **Save**." / "The capsule restarts with the new values." / "**Capsule Parameters** and the environment variables now show the values you saved."
  - Steps 2, 3 and 4 each enter several values on one screen, so the short bulleted list is allowed in their place. The doc uses prose instead.
- R17 (H, Steps): pass. Every step is a goal action.
- R18 (H, Steps): pass. Each step is one action or one screen. Visible screen names are bold.
- R19 (H, Steps): pass. No images, tips, or admonitions in Steps.
- R20 (H, Steps): pass. The last step ends with the saved values showing.
- R21 (H, Troubleshooting): pass. One entry.
- R22 (H, Troubleshooting): pass. Entry is a `<details>` block with a one-line `<summary>`.
- R23 (H, Troubleshooting): pass. Body is two sentences.
- R24 (H, Troubleshooting): pass. Blank line after `</summary>` and before `</details>`.
- R25 (W, Every doc): pass. Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`.
- R26 (W, Every doc): pass. One `#` title, with the description repeated under it.
- R27 (W, Every doc): pass. Page with cards imports `DocCardList` after the frontmatter.
- R28 (W, Words): pass. Steps are imperative and address "you".
- R29 (W, Words): pass. No "simply", "just", or "easy".
- R30 (W, Words): pass. UI labels are bold (**Config**, **Capsule Parameters**, **Edit**, **Save**, **Key/Val Editor**, and others).
- R31 (W, Words): pass. Default values are in code format (`/`, `3000`).
- R32 (W, Words): pass. No UI framework names.
- R33 (W, Page pieces): pass. Cards are `{type, href, label, description}`. Prerequisites is not a bullet list.
- R34 (W, Page pieces): pass. Troubleshooting uses plain `<details>` with no `style` prop.
- R35 (W, Links and images): pass. Internal links use `/docs/...` paths. No "here" link text.
- R36 (W, Links and images): pass. No screenshots or images.
- R37 (W, Every doc): pass. Prerequisite pages are in `docs/shared/` and linked, not repeated.
- R38 (W, Every doc): pass. One how-to type. No mixed content.

## Tickets

### configure-1
- **Type:** Format fix
- **Title:** Cut the Steps descriptions to one to three sentences, or use a bulleted list of values
- **Problem:** Under `## Configure your Docker container`, step 2 **Save the build parameters** has 4 sentences. Step 3 **Save the runtime parameters** has 5 sentences. Step 4 **Save the environment variables** has 4 sentences. Each is prose with several values entered on one screen.
- **Rule:** `how_to_format.md`, Steps: "A description under it ... one to three short sentences, or a short bulleted list when the reader enters several values on one screen."
- **Change:**
  - Step 2: keep the bullets and move the default values into them. Use one bulleted list for Docker File and Docker Build Context, then one sentence to click **Save**, confirm, and say that saving rebuilds the capsule.
  - Step 3: use one bulleted list for Network port, Health Check, and Endpoint. Then one sentence to click **Save**, confirm, and say that saving redeploys without a new build.
  - Step 4: use one bulleted list for **Name** and **Value**. Then one or two sentences to click **Save** and say that the capsule restarts and the values appear.
  - Keep the step titles, the goal wording, and the Troubleshooting section as they are.
- **Done when:** Each step's description has at most three sentences by terminal punctuation, or is a short bulleted list of values. Re-running Check 4 on R16 gives pass.

## Proposed outline

- `# Configure Your Docker Container`
  - Description sentences (unchanged).
- `## Prerequisites`
  - One `DocCardList`: Code Capsules account, A Space, Docker Capsule (unchanged).
- `## Configure your Docker container`
  1. **Open Config**: one sentence on opening the Docker Capsule and clicking **Config** (unchanged).
  2. **Save the build parameters**: bulleted list (**Docker File**, **Docker Build Context**), then one sentence on **Edit**, **Save**, and rebuild.
  3. **Save the runtime parameters**: bulleted list (**Network port**, **Health Check**, **Endpoint**), then one sentence on **Save** and redeploy.
  4. **Save the environment variables**: bulleted list (**Name**, **Value**), then one or two sentences on **Key/Val Editor**, **Save**, the restart, and the saved values showing.
- `## Troubleshooting`
  - One `<details>` entry, "Changes did not save" (unchanged).
