# Doc vs Code Check Instructions

Run this check on every How-to guide and Tutorial that passed the format check in `FORMAT.MD`. It compares what the doc says against the code, using an agent. It is a read-only review. Don't open the browser or Playwright for this check.

Reference pages and Explanations are not checked here.

## Code location
- Code repo path: `TODO: add the path to the code repo`
- Until the path is filled in, don't run this check. Tell the user it is blocked and stop.

## Setup
- Sync git.
- The doc's goal is its frontmatter `description` (for a Tutorial, its `## What you'll build` section).
- Run one agent per doc. Give each agent the doc path, the goal, and the code repo path.

## Ground rules
- Don't edit docs or code. Every finding becomes a ticket in a report.
- Don't commit directly to any repo or branch. Reports are delivered through a pull request.
- Run every check, even after the first problem, so the report lists every mismatch.
- Quote the code (file path and line) for every finding. Don't report a mismatch from memory or guesswork.

## Step 1: Extract the doc's claims
Read the doc top to bottom and list every claim it makes about the product, numbered in order, with the heading it sits under. A claim is one of:

- A UI label, button, option or field name the reader is told to use.
- A value the reader must enter or choose (plan, build command, output directory, port, branch).
- A default, limit or supported version.
- A command or code snippet the reader runs or adds.
- A result the reader should see.

## Step 2: Find the code
For each claim, find the code that implements it in the code repo. Record the file path and line. If you can't find it, mark the claim `not found`.

## Step 3: Compare
Label each claim:

- `match`: the code agrees with the doc.
- `mismatch`: the code disagrees with the doc. Record what the code does.
- `outdated`: the code no longer has the feature, option or value.
- `not found`: no code found. Say where you looked.

The check fails if any claim is `mismatch` or `outdated`. Treat `not found` as a finding to confirm, not an automatic fail: raise a ticket that says what to verify.

## Step 4: Check the goal is reached
Follow the steps in order against the code, starting from a reader who has every card in `## Prerequisites`.

- The check fails if a step depends on something no earlier step or prerequisite provides, or if the last step doesn't reach the goal. Raise a **Missing goal step** ticket that names the gap.
- Only report gaps that stop the reader. Don't report steps you'd write differently.

## Tickets
Each ticket is one piece of work someone can pick up on its own. Use these types:

- **Fix mismatch**: change a value, label or step in the doc to match the code.
- **Remove outdated**: remove a claim about something the code no longer does.
- **Verify claim**: a `not found` claim that someone must confirm.
- **Missing goal step**: the steps don't reach the goal from the prerequisites (Step 4).

Each ticket must have:
- **ID**: `<doc-name>-code-<n>`, for example `deploy-web-app-code-1`.
- **Type**: one of the types above.
- **Title**: a short imperative summary, such as "Change default Node version to 20."
- **Problem**: what the doc says, quoting its text and heading.
- **Evidence**: the code file path and line, and what the code does.
- **Change**: exactly what to change in the doc.
- **Done when**: how a reviewer can confirm the fix.

## What each code report must include
- **Header**: run timestamp, doc file, doc type, goal, code repo path, and `Code check: pass` or `Code check: fail`.
- **Claims list**: the numbered list from Step 1, each with its label, heading, and code reference.
- **Tickets**: every ticket, or "None" if the doc passed.

## Report files
- Only write a report for a doc that failed or has tickets. Save each one as `reports/<datetime>/<doc folder>/code-<doc-name>.md`.
- `<datetime>` and `<doc folder>` follow the same rules as in `FORMAT.MD`.
- Add a `Code check` column to the run summary report next to the type and `Format check` columns.

## Deliver
- Put all code reports in the same pull request as the run's format reports.
