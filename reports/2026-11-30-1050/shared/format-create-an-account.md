# Format report: create-an-account

- **Run timestamp:** 2026-11-30-1050
- **Doc file:** docs/shared/create-an-account.md
- **Doc type:** how-to (frontmatter `doc_type: how-to` matches the page)
- **Template used:** formats/how_to_format.md
- **Feature:** Create an account (taken from the doc title; no DOCUMENTED_FEATURES.MD entry)
- **Goal:** Sign up for Code Capsules and open your Personal Team (taken from the description)
- **Format check:** fail

## Content list (Check 1)

Under `# Create a Code Capsules Account`:
1. "Sign up for Code Capsules and open your Personal Team." (title description): goal
2. "Sign up for GitHub to store the code you deploy." (Prerequisites card, `/docs/shared/create-a-github-account`): prerequisite, correctly placed
3. "Open the Code Capsules login page and click **Create an account**." (`## Create your account`, step 1): goal
4. "On **Create your account**, enter your **First name**, **Last name**, **Email**, and **Password**, and choose a **Primary role** and **How did you find us?**." (`## Create your account`, step 1): goal
5. "Select the terms and conditions checkbox and click **Create account**." (`## Create your account`, step 1): goal
6. "After you sign up, open your **Personal Team**." (`## Create your account`, step 2): goal
7. "You see your Personal Team dashboard." (`## Create your account`, step 2): goal, end state
8. "You already have an account with that email address. Log in instead." (`## Troubleshooting`, fix body): troubleshooting, outside Steps, not a failure

## Check results

| Check | Applies | Status | Reason |
|---|---|---|---|
| Check 1: Content (goal steps) | yes | pass | All goal instructions are in `## Create your account`. The prerequisite is in `## Prerequisites`. The last step says the reader sees the Personal Team dashboard. Description matches the goal. |
| Check 2: Prerequisites | yes | pass | The one prerequisite (GitHub account) is a card in `## Prerequisites` linking to `/docs/shared/create-a-github-account`, which exists. Not explained on the page. |
| Check 3: Links | yes | pass | `/docs/shared/create-a-github-account` resolves to `docs/shared/create-a-github-account.md`. No images. |
| Check 4: Format and style | yes | fail | Step 1 description has four terminal punctuation marks (R17) and covers two screens with many actions (R19). |

### Check 4 rule checklist

Rules from how_to_format.md (HT), writing_style.md (WS), and the decision tests in FORMAT.MD. Card emoji are not checked, per FORMAT.MD.

- HT1 (built-in pieces only, no custom components, CSS, or inline style): pass. Only DocCardList and plain `<details>`.
- HT2 (sections in order, none extra): pass. Title and description, `## Prerequisites`, `## Create your account`, `## Troubleshooting`.
- HT3 (import DocCardList directly after frontmatter): pass. Line 11.
- HT4 (one `#` title): pass. Line 13.
- HT5 (description matches the feature goal): pass. "Sign up for Code Capsules and open your Personal Team." Matches the goal in the title and description.
- HT6 (nothing between title and `## Prerequisites`): pass. Text absent.
- HT7 (Prerequisites is one DocCardList, one item per prerequisite): pass. One DocCardList, one item.
- HT8 (type always 'link'): pass. `type: 'link'`.
- HT9 (href is `/docs/shared/<page>`): pass. `/docs/shared/create-a-github-account`.
- HT10 (label: one emoji, then two to four words): pass. `'🛠️ A GitHub account'`.
- HT11 (card description is one line): pass. "Sign up for GitHub to store the code you deploy."
- HT12 (same emoji for same prerequisite, from table): pass. Emoji not checked per FORMAT.MD.
- HT13 (don't explain a prerequisite on the guide page): pass. Text absent.
- HT14 (heading `## <Verb> your <Thing>`): pass. `## Create your account`.
- HT15 (steps are one numbered list directly under heading): pass. Items 1 and 2.
- HT16 (bold title alone on first line, no "Step N:"): pass. `**Sign up**`, `**Open your Personal Team**`.
- HT17 (description one to three short sentences, or a bulleted list when several values are entered on one screen): **fail**. Step 1 reads "Open the Code Capsules login page and click **Create an account**. On **Create your account**, enter ... **How did you find us?**. Select the terms and conditions checkbox and click **Create account**." Terminal marks outside code: `.`, `?`, `.`, `.`, which is four. The values are written as a sentence, not a bulleted list.
- HT18 (steps contain only actions needed for the goal): pass. Subjective, not failed.
- HT19 (each step is one action or one screen; name the screen in bold): **fail**. Step 1 covers the login page (click **Create an account**) and the **Create your account** screen (form, checkbox, submit). That is two screens and more than one action.
- HT20 (no images, tips, or admonitions in steps): pass. Text absent.
- HT21 (last step ends with the reader seeing the goal): pass. "You see your Personal Team dashboard."
- HT22 (at least one troubleshooting entry): pass. One entry.
- HT23 (each entry is one `<details>` block): pass.
- HT24 (`<summary>` is one line, the symptom): pass. "Sign-up says the email address is already in use".
- HT25 (body is one or two sentences, cause then fix): pass. Two sentences.
- HT26 (blank line after `</summary>` and before `</details>`): pass.
- WS1 (frontmatter has slug, title, description, sidebar_label, doc_version: drift): pass.
- WS2 (one `#` title; one or two sentences repeat the description): pass.
- WS3 (cards page imports DocCardList between frontmatter and title): pass.
- WS4 (shared pages in docs/shared, linked, steps not repeated): pass.
- WS5 (address reader as "you"; imperative steps): pass.
- WS6 (no "simply", "just", or "easy"): pass. Text absent.
- WS7 (UI labels in bold): pass. Subjective, not failed.
- WS8 (typed or selected values in code format): pass. No typed values given.
- WS9 (controls named by what they say or do): pass.
- WS10 (no UI framework names): pass.
- WS11 (cards are `{type, href, label, description}`): pass.
- WS12 (card title two to five words): pass. "A GitHub account".
- WS13 (emoji from table): pass. 🛠️.
- WS14 (a card needs a link): pass.
- WS15 (bold title, blank line, indented description): pass.
- WS16 (no "Step N:" headings): pass.
- WS17 (troubleshooting as plain collapsed `<details>`, no style prop): pass.
- WS18 (internal links use docs path): pass.
- WS19 (link text says where it goes, never "here"): pass.
- WS20 (no screenshots or images): pass.
- WS21 (one page is one type): pass.
- FORMAT.MD doc type frontmatter (`doc_type` present, allowed value): pass. `doc_type: how-to`.

## Tickets

### create-an-account-1
- **Type:** Format fix
- **Title:** Split the sign-up step to match the How-to template
- **Problem:** Under `## Create your account`, step 1 **Sign up** has a description of four sentences ("Open the Code Capsules login page and click **Create an account**. On **Create your account**, enter your **First name**, ... **How did you find us?**. Select the terms and conditions checkbox and click **Create account**."). It covers the login page and the **Create your account** screen in one step.
- **Rule:** `how_to_format.md`, Steps: "one to three short sentences, or a short bulleted list when the reader enters several values on one screen" (HT17). `how_to_format.md`, Steps: "Each step is one action or one screen" (HT19).
- **Change:**
  1. Keep step 1 as **Open the sign-up page** with one sentence: "Open the Code Capsules login page and click **Create an account**."
  2. Make step 2 **Enter your details**. Write "On **Create your account**, enter:" then a bulleted list of **First name**, **Last name**, **Email**, **Password**, **Primary role**, and **How did you find us?**, each with its value to choose or type.
  3. Make step 3 **Accept the terms and create your account**. Write "Select the terms and conditions checkbox and click **Create account**." as one sentence.
  4. Keep step 4 **Open your Personal Team** and the goal-ending sentence unchanged.
  5. Keep the Prerequisites, Troubleshooting, and frontmatter unchanged.
- **Done when:** Every step description has at most three terminal punctuation marks, or is a bulleted list. Each step is on one screen. The last step still ends with "You see your Personal Team dashboard." Re-running Check 4 gives HT17 and HT19 pass, and no other rule changes.

## Proposed outline

- `# Create a Code Capsules Account`. One-line description: "Sign up for Code Capsules and open your Personal Team."
- `## Prerequisites`. One `DocCardList`, one card: `🛠️ A GitHub account` linking to `/docs/shared/create-a-github-account`.
- `## Create your account`
  1. **Open the sign-up page**: one sentence, click **Create an account**.
  2. **Enter your details**: "On **Create your account**, enter:" then a bulleted list of the six fields and values.
  3. **Accept the terms and create your account**: one sentence, check the terms and click **Create account**.
  4. **Open your Personal Team**: open the Personal Team. End with "You see your Personal Team dashboard."
- `## Troubleshooting`: one `<details>` block, "Sign-up says the email address is already in use", with its body unchanged.
