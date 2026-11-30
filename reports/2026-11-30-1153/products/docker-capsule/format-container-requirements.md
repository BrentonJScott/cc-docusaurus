# Format check: Docker Container Runtime Requirements

- **Run timestamp:** 2026-11-30-1153
- **Doc file:** docs/products/docker-capsule/container-requirements.md
- **Doc type:** how-to (frontmatter `doc_type: how-to` matches the page: one task, one goal)
- **Template used:** formats/how_to_format.md (with formats/writing_style.md)
- **Feature and goal:** Docker Container Runtime Requirements (GOAL: Expect a container that meets the listed requirements to deploy and run)
- **Format check:** fail

## Content list

Under `# Make Your Container Ready for Code Capsules` (intro):
1. goal: "Make sure your container runs on a Code Capsules Docker Capsule: listen on the network port, bind to 0.0.0.0, start your app, and read the PORT variable." (description sentence)

Under `## Prerequisites`:
2. prerequisite: card "🛠️ Deploy from Git" linking /docs/shared/deploy-from-git
3. prerequisite: card "🛠️ Deploy from image" linking /docs/shared/deploy-from-image

Under `## Meet your container requirements`:
4. goal: step 1 **Listen on the network port**, including the note for images that ignore `PORT`
5. goal: step 2 **Bind to all interfaces**
6. goal: step 3 **Start on launch**
7. goal: step 4 **Read PORT**, first sentence ("Read the `PORT` environment variable when possible ...")
8. remove: step 4 second clause, "Node.js, Flask, and Gunicorn examples appear in this guide's history on the repository;"
9. goal: step 4, second sentence ("bind with `$PORT` or `process.env.PORT` / `os.environ["PORT"]`")
10. goal: step 5 **Deploy the capsule** (deploy with the chosen guide; check the app responds)

Under `## Troubleshooting`:
11. goal (fix for a step problem): "Confirm the app binds to `0.0.0.0` and the **Network port** matches the port the process listens on."
12. goal (pointer for the fix): link to [Logs](/docs/products/docker-capsule/logs/)

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content (goal steps) | fail | Item 8 is labelled `remove` and sits inside `## Meet your container requirements`. All other steps are goal steps and sit under the steps heading. |
| Check 2: Prerequisites | pass | Both prerequisites are cards in `## Prerequisites` and link to shared pages that exist in docs/shared/. Nothing is explained on the page. |
| Check 3: Links | pass | Targets matched by file path: docs/shared/deploy-from-git.md, docs/shared/deploy-from-image.md, docs/products/docker-capsule/configure-concepts.md (anchor `#network-port` not verified), docs/products/docker-capsule/logs.md. No images. |
| Check 4: Format and style | fail | R18 fails. All other rules pass. |

### Check 4 checklist (how_to_format.md and writing_style.md)

- R1 (HT line 7): Markdown and built-in pieces only, no custom components, CSS, `style` props, or other files. pass. Only `<DocCardList>` and plain `<details>`.
- R2 (HT 37-46): sections in order, none extra: Title and description, Prerequisites, `## <Verb> your <Thing>`, Troubleshooting. pass.
- R3 (HT 65): DocCardList import directly after frontmatter. pass (line 11).
- R4 (HT 66): one `#` title. pass.
- R5 (HT 67): one or two sentences under the title repeat the description and match the goal. pass.
- R6 (HT 68): nothing between title and `## Prerequisites`. pass.
- R7 (HT 73): prerequisites are one DocCardList, one item per prerequisite. pass.
- R8 (HT 75): item `type` is `'link'`. pass.
- R9 (HT 75): `href` is `/docs/shared/<page>`, never the live site. pass.
- R10 (HT 76): label is one emoji then two to four words. pass ("Deploy from Git" and "Deploy from image", 3 words each).
- R11 (HT 77): card description is one line. pass.
- R12 (HT 78, WS 31): emoji is from the writing_style table. pass (🛠️ is in the table). Cross-guide consistency not checkable from this doc.
- R13 (HT 79): prerequisites are not explained on the page. pass.
- R14 (HT 84): steps heading is `## <Verb> your <Thing>`. pass ("## Meet your container requirements").
- R15 (HT 85): steps are one numbered list directly under the heading. pass.
- R16 (HT 86, WS 46-52): each item has a bold title alone on its first line and no "Step N:". pass.
- R17 (HT 87): step descriptions are one to three short sentences. pass (max two per step).
- R18 (HT 88): steps contain only actions needed to reach the goal. **fail.** Step 4 **Read PORT** reads: "Node.js, Flask, and Gunicorn examples appear in this guide's history on the repository; bind with `$PORT` or ..."
- R19 (HT 89): each step is one action or one screen; visible screens are named in bold. pass (**Network port**, **Config**).
- R20 (HT 90): steps have no images, tips, or admonitions. pass.
- R21 (HT 91): last step ends with the reader seeing the goal. pass (step 5: "check that your app responds").
- R22 (HT 95): Troubleshooting has at least one entry. pass.
- R23 (HT 96): each entry is one `<details>` block. pass.
- R24 (HT 97): each `<summary>` is one line. pass.
- R25 (HT 98): each body is one or two sentences. pass (two sentences; cause-then-fix order is not clearly settled, so pass).
- R26 (HT 99): blank line after `</summary>` and before `</details>`. pass.
- R27 (WS 13): frontmatter has slug, title, description, sidebar_label, doc_version: drift. pass.
- R28 (WS 14): one `#` title, with a sentence under it repeating the description. pass.
- R29 (WS 15): DocCardList imported between frontmatter and title. pass.
- R30 (WS 16): shared prerequisites linked from docs/shared/, steps not repeated. pass.
- R31 (WS 19): reader addressed as "you", imperative steps. pass.
- R32 (WS 20): no "simply", "just", or "easy". pass.
- R33 (WS 21): UI labels bold as on screen. pass.
- R34 (WS 22): values typed or selected in code format. pass.
- R35 (WS 23): UI controls named by what they say or do. pass.
- R36 (WS 24): no UI framework named. pass.
- R37 (WS 29-30): card titles two to five words, descriptions one line. pass.
- R38 (WS 53-62): troubleshooting uses plain `<details>` with no `style` prop. pass.
- R39 (WS 65): internal links use the docs path. pass.
- R40 (WS 66): link text says where the link goes. pass.
- R41 (WS 67): no screenshots or images. pass.

## Tickets

### container-requirements-1
- **Type:** Remove content
- **Title:** Remove the repository-history sentence from step 4
- **Problem:** Under `## Meet your container requirements`, step 4 **Read PORT** says: "Node.js, Flask, and Gunicorn examples appear in this guide's history on the repository; bind with `$PORT` or `process.env.PORT` / `os.environ["PORT"]`."
- **Rule:** how_to_format.md, Steps: "Steps contain only the actions needed to reach the goal." Check 1 label `remove` (R18).
- **Change:** Delete "Node.js, Flask, and Gunicorn examples appear in this guide's history on the repository; " and change "bind" to "Bind" so the remaining sentence starts correctly. Leave the rest of the description unchanged.
- **Done when:** the step 4 description has no reference to the repository history or other examples, and a format check rerun marks R18 pass.

## Proposed outline

- Title and description: `# Make Your Container Ready for Code Capsules`, then the same one or two sentences as the description.
- `## Prerequisites`: one DocCardList with "🛠️ Deploy from Git" and "🛠️ Deploy from image".
- `## Meet your container requirements`: numbered list.
  1. **Listen on the network port**: listen on the capsule Network port, default `3000`; if the image ignores `PORT`, set the Network port to match.
  2. **Bind to all interfaces**: listen on `0.0.0.0`.
  3. **Start on launch**: define `CMD` or `ENTRYPOINT`.
  4. **Read PORT**: read `PORT` so the port can change in **Config** without rebuilding; bind with `$PORT` or `process.env.PORT` / `os.environ["PORT"]`.
  5. **Deploy the capsule**: deploy with the chosen prerequisite guide; open the URL and check the app responds.
- `## Troubleshooting`: one `<details>` entry, "The capsule URL does not respond", with the fix and a link to Logs.
