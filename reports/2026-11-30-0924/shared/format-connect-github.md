# Format report: connect-github

- **Run:** 2026-11-30-0924
- **Doc file:** `docs/shared/connect-github.md`
- **Doc type:** How-to guide (frontmatter `doc_type: how-to`, matches the page)
- **Template:** `formats/how_to_format.md`
- **Feature:** Connect GitHub to Code Capsules (from the doc's title; this docs site has no `DOCUMENTED_FEATURES` entry for its docs)
- **Goal:** Install the Code Capsules GitHub app and grant it access so your fork appears in the capsule wizard's **Repository** dropdown (from the doc's `description`)
- **Format check: fail**

## Content list

| # | Instruction or statement | Heading | Label |
|---|---|---|---|
| 1 | Have a Code Capsules account: "Sign up and open your Personal Team." (card) | `## Prerequisites` | prerequisite |
| 2 | Have a fork of the demo repo: "Fork the repository you want to deploy." (card) | `## Prerequisites` | prerequisite |
| 3 | "In the capsule wizard, connect GitHub and install the Code Capsules GitHub app on your GitHub account." | `## Connect your GitHub account` (step 1) | goal |
| 4 | "Give the app access to your fork. Your fork now appears in the **Repository** dropdown." | `## Connect your GitHub account` (step 2) | goal |
| 5 | "Code Capsules doesn't have access to your fork. Add the repository to the Code Capsules GitHub app, then reopen the capsule wizard." | `## Troubleshooting` | goal (troubleshooting fix, allowed by the template) |

Not in the doc, but needed:

| # | Instruction | Where it belongs | Label |
|---|---|---|---|
| A | Have a Space to open the capsule wizard in | `## Prerequisites` | prerequisite (missing) |
| B | Open the capsule wizard and get to the screen with the **Repository** dropdown | `## Connect your GitHub account` | goal (missing) |

## Check results

| Check | Status | Reason |
|---|---|---|
| Step 1: Doc type | pass | `doc_type: how-to` is set and the page walks through one task to one goal. |
| Check 1: Content (goal steps) | fail | Step 1 starts "In the capsule wizard", but no step opens the wizard. A reader who has every listed prerequisite and is logged in can't reach the goal from the steps as written. |
| Check 2: Prerequisites | fail | Opening the capsule wizard needs a Space, which isn't in `## Prerequisites`. The shared page `docs/shared/create-a-space.md` already exists. |
| Check 3: Links | pass | `/docs/shared/create-an-account` and `/docs/shared/fork-a-demo-repo` both exist under `docs/shared/`. No images. No links to the live product site. |
| Check 4: Format and style | pass | Sections, headings, card list, step list, and troubleshooting block all follow `how_to_format.md`'s **must** rules. Two non-**must** Steps rules are broken; they're listed in ticket `connect-github-2`. |

## Tickets

### connect-github-1
- **Type:** Missing goal step
- **Title:** Add a step that opens the capsule wizard.
- **Problem:** Under `## Connect your GitHub account`, step 1 **Install the Code Capsules GitHub app** says "In the capsule wizard, connect GitHub and install the Code Capsules GitHub app on your GitHub account." No step tells the reader how to open the capsule wizard or which wizard screen to go to.
- **Rule:** `FORMAT.MD`, Check 1 (How-to guide): fails if "the steps, as written, stop before the goal." `how_to_format.md`, Steps: "Steps contain only the actions needed to reach the goal, starting from a reader who has every prerequisite and is logged in."
- **Change:** Add a new step 1, **Open the capsule wizard**, before the current steps: open your Space, start a new capsule, and go to the wizard screen that shows the **Repository** dropdown. Name that screen in bold. Renumber the current steps to 2 and 3.
- **Done when:** The first step under `## Connect your GitHub account` opens the capsule wizard from the Space and names the screen with the **Repository** dropdown. A reader who has only the prerequisites can follow the steps to the goal.

### connect-github-2
- **Type:** Format fix
- **Title:** Add the Space prerequisite and tighten the steps.
- **Problem:** `## Prerequisites` has two cards, "👤 Code Capsules account" and "🍴 A forked demo repo". The capsule wizard is opened from a Space, but there's no Space card. Under `## Connect your GitHub account`, step 1 ("In the capsule wizard, connect GitHub and install the Code Capsules GitHub app on your GitHub account.") covers two actions on two screens: connecting GitHub in the wizard, then installing the app on GitHub. It doesn't name the wizard screen in bold.
- **Rule:** `how_to_format.md`, Prerequisites: "List everything the reader must have or do first that isn't part of the goal." `FORMAT.MD`, Check 2: fails if "a prerequisite is missing from `## Prerequisites`." `how_to_format.md`, Steps: "Each step is one action or one screen. If the step happens on a page or screen with a visible name, name it in bold."
- **Change:**
  - [ ] Add a third card to the `DocCardList` in `## Prerequisites`: `{type: 'link', href: '/docs/shared/create-a-space', label: '📦 A Space', description: 'Create a Space to deploy into.'}`.
  - [ ] Split the current step 1 into two steps: one that starts the GitHub connection on the named wizard screen (in bold), and one that installs the Code Capsules GitHub app on your GitHub account.
- **Done when:** `## Prerequisites` has a 📦 card linking to `/docs/shared/create-a-space`. Each step under `## Connect your GitHub account` is one action or one screen, and every named screen is in bold.

## Proposed outline

- Frontmatter (unchanged, keeps `doc_type: how-to`), `DocCardList` import
- `# Connect GitHub to Code Capsules`
  - Install the Code Capsules GitHub app and grant it access so your fork appears in the capsule wizard's **Repository** dropdown.
- `## Prerequisites` (cards)
  - 👤 Code Capsules account → `/docs/shared/create-an-account`
  - 🍴 A forked demo repo → `/docs/shared/fork-a-demo-repo`
  - 📦 A Space → `/docs/shared/create-a-space`
- `## Connect your GitHub account`
  1. **Open the capsule wizard**: open your Space, start a new capsule, and go to the screen with the **Repository** dropdown.
  2. **Start the GitHub connection**: on that screen, connect GitHub.
  3. **Install the Code Capsules GitHub app**: install the app on your GitHub account.
  4. **Grant access to your fork**: give the app access to your fork. Your fork now appears in the **Repository** dropdown.
- `## Troubleshooting`
  - Your fork is missing from the Repository dropdown: cause and fix (unchanged)
