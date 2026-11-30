# Format check: scale

- **Run timestamp:** 2026-11-30-1050
- **Doc file:** `docs/products/docker-capsule/scale.md`
- **Doc type:** How-to guide (`doc_type: how-to` in frontmatter matches the page)
- **Template used:** `formats/how_to_format.md`
- **Feature and goal:** Scale a Docker Container (GOAL: Expect to see new resources saved in the scale tab). Taken from the run request. `DOCUMENTED_FEATURES.md` does not exist in the repo, so the goal could not be matched against it.
- **Format check:** fail

## Content list

1. `goal`: Open your Docker Capsule and select the **Scale** tab. Under `## Scale your Docker Capsule`, step 1.
2. `goal`: On **Scale**, click **Edit**. Adjust **CPU**, **RAM**, **Storage**, **Replicas**, and **GPU** (when shown). Under `## Scale your Docker Capsule`, step 2.
3. `goal`: On **Scale**, click **Save** and confirm. The new resources are saved and show on **Scale**. Under `## Scale your Docker Capsule`, step 3.
4. `prerequisite`: Code Capsules account, A Space, Docker Capsule. Listed as cards under `## Prerequisites`, each linked to a shared page.
5. `troubleshooting`: Save is disabled. Cause: some capsule types need a paid plan or a stopped capsule before scaling storage. Fix: check the message on the Scale tab. Under `## Troubleshooting`. Required by the template, not a goal step.
6. `remove`: none.

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content | yes | pass | All three steps are `goal` and sit under `## Scale your Docker Capsule`. The last step says the new resources are saved and show on **Scale**, which is the goal. Prerequisites are all in `## Prerequisites`. No `remove` items. |
| Check 2: Prerequisites | yes | pass | Each prerequisite is one linked card to a shared page. The three shared pages (`docs/shared/create-an-account.md`, `create-a-space.md`, `deploy-a-docker-capsule.md`) exist with matching slugs. |
| Check 3: Links | yes | pass | All three internal links point to existing shared pages. No images. No links to the live product site. Not a Reference or Explanation, so the `## Related` rule does not apply. |
| Check 4: Format and style | yes | fail | One rule fails (R21 below): the UI label "Scale" in the troubleshooting entry is not bold. |

### Check 4 checklist

Sources: `how_to_format.md` (H), `writing_style.md` (W). Rules with no decision in the doc text are marked pass under the subjective-rule test.

- **H1** (Built-in pieces only, no custom components, CSS, `style` props, or other files): pass. No custom markup in the doc.
- **H2** (Sections in order, no others: title and description, Prerequisites, `## <Verb> your <Thing>`, Troubleshooting): pass. Headings are `## Prerequisites`, `## Scale your Docker Capsule`, `## Troubleshooting`.
- **H3** (Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version`): pass. All present, plus `doc_type`.
- **H4** (`import DocCardList from '@theme/DocCardList';` directly after frontmatter): pass. Line 11.
- **H5** (One `#` title): pass. Line 13.
- **H6** (One or two sentences under the title repeat the description): pass. Line 15 matches the description, one sentence.
- **H7** (Nothing between title and `## Prerequisites`): pass.
- **H8** (Prerequisites is one `DocCardList`, one item per prerequisite): pass. One list, three items.
- **H9** (Item `type` is `'link'`): pass.
- **H10** (`href` is a `/docs/shared/<page>` path): pass. All three.
- **H11** (`label` is one emoji then two to four words): pass. "Code Capsules account" (3), "A Space" (2), "Docker Capsule" (2).
- **H12** (`description` is one line stating what the reader does on that page): pass.
- **H13** (Steps heading is `## <Verb> your <Thing>`): pass. `## Scale your Docker Capsule`.
- **H14** (Steps are one numbered list directly under the heading): pass.
- **H15** (Each step: bold title alone on its first line, then a description): pass. Titles are **Open Scale**, **Edit resources**, **Save**.
- **H16** (No "Step N:" wording): pass.
- **H17** (Descriptions are one to three short sentences, or a bulleted list for several values on one screen): pass. Step 1 has 1 sentence, step 2 has 2, step 3 has 2.
- **H18** (Steps contain only actions needed for the goal, from a logged-in reader with every prerequisite): pass.
- **H19** (One action or screen per step; visible screen names in bold): pass. **Scale**, **Edit**, **Save** are bold.
- **H20** (Steps must not contain images, tips, or admonitions): pass.
- **H21** (Last step ends with the reader seeing the goal): pass. "The new resources are saved and show on **Scale**."
- **H22** (Troubleshooting has at least one entry): pass. One entry.
- **H23** (Each entry is one `<details>` block, one-line `<summary>`, body of one or two sentences, cause then fix; blank lines after `</summary>` and before `</details>`): pass. Body is two sentences. Blank lines at lines 45 and 47.
- **H24** (Description matches the goal: states what the reader has or sees at the end, does not contradict the goal): pass. The description says the reader ends with more replicas or allocated CPU, memory, and GPU. It does not mention the Scale tab, but the decision test fails only when the end state is missing or contradicted.
- **H25** (Shared prerequisites linked, not explained on the page): pass.
- **H26** (Same emoji for the same prerequisite across guides): pass under the subjective-rule test. Cross-guide consistency is not checked in this run.
- **W1** (Frontmatter keys as in H3): pass.
- **W2** (One `#` title, one or two sentences repeating the description): pass.
- **W3** (`DocCardList` imported between frontmatter and title): pass.
- **W4** (Shared prerequisite pages in `docs/shared/`, linked, not repeated): pass.
- **W5** (Address the reader as "you", imperative steps): pass. "Open your Docker Capsule...", "click **Edit**".
- **W6** (Don't use "simply," "just," or "easy"): pass. Grep found none.
- **R21 / W7** (Put UI labels in bold, exactly as they appear on screen): **fail**. Troubleshooting body: "Check the message on the Scale tab." The UI label "Scale" is not bold here. Step 1 bolds the same label as **Scale**.
- **W8** (Values the reader types or selects go in code format): pass. The doc has no typed values.
- **W9** (Name UI controls by what they say or do, not colour or position): pass.
- **W10** (Don't name UI frameworks): pass.
- **W11** (Card titles two to five words; descriptions one line; every card has a link): pass.
- **W12** (Card emoji from the table): pass. Card emoji is not checked (decision tests: "Not checked").
- **W13** (Numbered steps: bold title alone on first line, blank line, description indented): pass.
- **W14** (Troubleshooting is a collapsed plain `<details>` block with no `style` prop): pass.
- **W15** (Internal links use docs paths, never the live product site): pass.
- **W16** (Link text says where the link goes, never "here"): pass.
- **W17** (No screenshots or images): pass.

## Tickets

### scale-1
- **Type:** Format fix
- **Title:** Bold the UI label in the Save troubleshooting entry
- **Problem:** In `## Troubleshooting`, the entry "Save is disabled" says "Check the message on the Scale tab." The UI label **Scale** is not bold, while step 1 writes it as **Scale**.
- **Rule:** `writing_style.md`, Words: "Put UI labels in bold, exactly as they appear on screen." (Check 4 rule R21.)
- **Change:** In the `<details>` body, change "Check the message on the Scale tab." to "Check the message on the **Scale** tab."
- **Done when:** Every UI label named in the doc is in bold, and the `Scale` word in the troubleshooting body matches the bold style used in the steps. A re-run of Check 4 marks R21 pass.

## Proposed outline

- `# Scale Your Docker Container`
- Description sentence (unchanged)
- `## Prerequisites`: one `DocCardList` with three cards: account, Space, Docker Capsule (unchanged)
- `## Scale your Docker Capsule`
  1. **Open Scale**: open the Docker Capsule and select the **Scale** tab
  2. **Edit resources**: click **Edit** and adjust **CPU**, **RAM**, **Storage**, **Replicas**, **GPU**
  3. **Save**: click **Save** and confirm; the new resources show on **Scale**
- `## Troubleshooting`
  - Save is disabled: cause and fix (ticket scale-1 bolds the label)
