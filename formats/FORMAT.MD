# Doc Format Check Instructions

Run this check on every doc. It is a read-only review of the doc file. Don't open the browser or Playwright for this check.

The format check is about **structure only**: does the doc have the sections, pieces, and markup its template requires? Whether the steps are correct or complete is checked later, in `CODE_COMPARE.md`.

Every doc is checked against the template for its type. A doc that fails gets a format report with tickets that describe how to fix it, and that report goes into the run's pull request.

## Templates
There are four doc types. Each has its own template.

| Doc type | Template | The reader wants to… |
|---|---|---|
| How-to guide | `how_to_format.md` | get one task done |
| Tutorial | `tutorial_format.md` | learn by building something |
| Reference | `reference_format.md` | look up a fact |
| Explanation | `explanation_format.md` | understand a topic |

A doc of any type can live in any folder inside `docs/`. The folder is never part of the check.

## The rules are the templates
- The template for the doc's type is the only source of format rules. This file says how to run the check; it adds no format rules of its own.
- **Only rules marked must count.** A doc fails if, and only if, it breaks a rule marked **must** in its template, or one of the checks below.
- Rules not marked **must** are guidance for writers. Don't raise tickets for them, don't write reports for them, and don't list them as failures. If the doc passes, the check is over, even if you would write it differently.
- Don't look for problems beyond what the **must** rules and the checks below ask for. Don't judge whether steps are clear, specific, or complete enough. That's not part of this check.

## Setup
- Sync git.
- Read all four templates and `writing_style.md` in full before checking any doc.
- Find the most recent earlier run folder in `reports/` that has a format report for each doc. You'll use it in Step 3.

## Ground rules
- Don't edit docs. Every finding becomes a ticket in a report.
- Don't commit directly to any repo or branch. Reports are delivered through a pull request.
- Run every check that applies to the doc's type, even after the first problem, so the doc can be fixed in one pass.
- A doc passes only if every check that applies to it passes.

## Step 1: Decide the doc type
Decide the type from what the page does, not which folder it's in.

- If the frontmatter has `doc_type` and it matches what the page does, use it.
- If `doc_type` is there but doesn't match the page, raise a **Wrong doc type** ticket.
- If `doc_type` is missing, decide the type from the "reader wants to" column above and raise an **Add doc type** ticket.
- If the doc mixes types, such as a Reference page with deployment steps, raise a **Wrong doc type** ticket that says how to split it and which part goes to which template.
- If the doc fails this step, still run the remaining checks against the template for the type it **should** be.

## Step 2: Run the checks

| Check | How-to guide | Tutorial | Reference | Explanation |
|---|---|---|---|---|
| Check 1: Template | yes | yes | yes | yes |
| Check 2: Content type | no | no | yes | yes |
| Check 3: Links | yes | yes | yes | yes |

### Check 1: Template
Check the doc against the **must** rules in the template for its type, using a fixed checklist so two reviewers get the same result.

1. Before reading the doc, open the template and write the checklist: one line per **must** or **must not** rule, numbered `R1, R2, …`. Don't add rules that aren't marked **must**.
2. Go through the doc once per rule, in order. For every rule, write `Rn: pass` or `Rn: fail` plus the exact doc text (or "text absent") that decided it.
3. Only a rule marked `fail` becomes a finding. Put the full checklist, with its pass/fail lines, in the report under **Check results** so the next run can compare against it.
4. This check passes when no rule fails. A doc that passes every checklist rule passes Check 1, whatever else you notice.

Decision tests (use these, not judgment):
- **Heading order and names:** compare the doc's `##` headings with the template's section table, in order. A heading fails only if it's missing, extra, out of order, or doesn't match the pattern the template gives, such as `## <Verb> your <Thing>`. Optional sections can be missing.
- **Steps:** each step has a bold title alone on its line and a description. No "Step N:". Don't fail a step for being brief.
- **Troubleshooting:** each entry is a `<details>` block with a one-line `<summary>` and a body.
- **Card emoji:** not checked. Don't raise a finding about which emoji a card uses.
- **Doubtful rules:** if a rule can't be settled by reading the quoted text, mark it `pass`. A doubtful rule is never a finding.
- A finding must name the rule number, the template line it comes from, and the exact doc text. If you can't quote both, drop it.

### Check 2: Content type
**Reference pages and Explanations only.** These types must not tell the reader what to do.

- Reference: the check fails if the page contains steps (an instruction the reader follows to do something). Raise a **Move to another doc** ticket for each.
- Explanation: the check fails if the page contains steps, or if a whole section is a list of values that belongs in a Reference page. Raise a **Move to another doc** ticket for each.
- A sentence that mentions an action in passing, such as "You can change this later on the **Config** tab," is not a step.

### Check 3: Links
**All doc types.**

- For every internal link, confirm the target page exists in `docs/` by matching its slug or file path. Don't assume a page exists because the link looks right.
- For every image, confirm the file exists in `static/`.
- This check fails if an internal link or image points to something that doesn't exist, or if a link points to the live product site instead of a page in `docs/`.
- If a prerequisite card should link to a shared page that doesn't exist, raise a **Shared page** ticket. Check `reports/` (every run folder) and the open pull requests first. If a ticket for that shared page already exists, reference it instead of raising a new one.
- Don't check whether a link goes to the best page. Only whether it exists.

## Step 3: Compare with the last run
Before writing tickets, open the doc's format report from the most recent earlier run, if there is one.

- If a ticket from the last run has been done, don't raise it or anything that replaces it again.
- Don't raise a new ticket for something the last run saw and didn't ticket, unless it breaks a **must** rule.
- If a ticket from the last run hasn't been done, raise it again with the same ID and title.
- If the doc now passes every check, it passes. Don't look for new issues to replace the fixed ones.

## If the doc fails
- Write a format report for it (see below) with one ticket per fix.
- In the run summary, mark the doc `Format check: fail` and link the format report.

## If the doc passes
- If the doc passes every check and has no tickets, don't write a format report. Record the pass and the doc type as a row in the run summary.
- A missing `doc_type` is a ticket, so that doc still gets a report with the **Add doc type** ticket and `Format check: pass`.

## Doc type frontmatter
Every doc must declare its type in its frontmatter so later reviews don't have to work it out:

```yaml
---
doc_type: how-to
---
```

Allowed values: `how-to`, `tutorial`, `reference`, `explanation`. An **Add doc type** ticket uses the type decided in Step 1 as the value, and is done when the doc's frontmatter contains `doc_type` with that value.

## Tickets
Each ticket is one piece of work someone can pick up on its own. Raise a ticket only for a broken **must** rule or a failed check. Use these types:

- **Format fix**: change the doc to meet its template's **must** rules. One ticket per doc, with a checklist of every change.
- **Add doc type**: add `doc_type` to the doc's frontmatter.
- **Wrong doc type**: rewrite the doc to the right template, or split it into one doc per type.
- **Move to another doc**: move steps out of a Reference or Explanation into a How-to guide, or a list of values into a Reference page, and link it from `## Related`.
- **Broken link**: fix or remove a link or image that points to something that doesn't exist.
- **Shared page**: create a shared page in `docs/shared/` that doesn't exist yet, so docs can link to it.

Each ticket must have:
- **ID**: `<doc-name>-<n>`, for example `deploy-web-app-1`. Shared page tickets use `shared-<page-name>`, for example `shared-create-an-account`, so every doc that needs the page points to the same ticket. Keep the same ID for a ticket raised again from the last run.
- **Type**: one of the types above.
- **Title**: a short imperative summary, such as "Move the steps to a How-to guide."
- **Problem**: what the doc does now, quoting its text and heading.
- **Rule**: the template file and the **must** rule, or the check, it breaks.
- **Change**: exactly what to change. For a shared page, give the proposed file path, slug, and a short outline.
- **Done when**: how a reviewer can confirm the fix.

## What each format report must include
- **Header**: run timestamp, doc file, doc type, template used, and `Format check: pass` or `Format check: fail`.
- **Last run**: the earlier report you compared with, and which of its tickets are done and which are raised again. Write "None" if there was no earlier report.
- **Check results**: a table with one row per check that applies to the doc type, its status (`pass` or `fail`), and a short reason. List checks that don't apply as `not applicable`.
- **Tickets**: every ticket, in the format above. Write "None" only if the doc passed every check.

## Report files
- Only write a report for a doc that failed a check or has tickets. Save each one as `reports/<datetime>/<doc folder>/format-<doc-name>.md`.
- `<datetime>` is the run's start time as `YYYY-MM-DD-HHmm`. Use the same value for every report in the run, so one run is one folder and file names don't need a date.
- `<doc folder>` is the doc's folder under `docs/`, so the reports mirror the docs structure. A report for `docs/cli/readme/commands/<doc-name>.md` goes in `reports/<datetime>/cli/readme/commands/`. Create the folders if they don't exist.
- Add a format column to the run summary report so each doc shows its type and `Format check` result side by side.

## Deliver
- Put all format reports in one pull request.
- List the shared page tickets in the pull request description so they can be picked up first.

## Next check
How-to guides and Tutorials that pass this check continue to the doc vs code check in `CODE_COMPARE.md`, which checks that the steps are correct and reach the goal. Reference pages and Explanations are done.
