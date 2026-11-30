# Format report: create-a-github-account

- Run: 2026-11-30-0900
- Doc: docs/shared/create-a-github-account.md
- Doc type: How-to guide (`doc_type: how-to`, matches page)
- Template: formats/how_to_format.md
- Feature/goal: shared page. Goal from description: sign up for GitHub so you can fork and store the code you deploy.
- Format check: fail

## Content list
1. Have an email address you can open - prerequisite - Prerequisites (plain sentence, no link)
2. Open github.com and click Sign up - goal - Create your GitHub account
3. Enter email, password, username, click Continue, complete the puzzle - goal - Create your GitHub account
4. Enter the code GitHub emails; GitHub signs you in to your dashboard - goal - Create your GitHub account
5. Troubleshooting: username not available - n/a - Troubleshooting

## Check results
| Check | Status | Reason |
|---|---|---|
| Step 1 doc type | pass | matches |
| Check 1: Content | pass | steps reach the goal and end with the dashboard |
| Check 2: Prerequisites | fail | the email prerequisite is plain text with no link |
| Check 3: Links | pass | only an external github.com link; no internal links |
| Check 4: Format and style | fail | `## Prerequisites` is a sentence, not one `DocCardList` |

## Tickets
### create-a-github-account-1
- **Type**: Format fix
- **Title**: Replace the Prerequisites sentence with a DocCardList or remove the prerequisite
- **Problem**: Under `## Prerequisites`: "You need an email address you can open to receive GitHub's verification code." It is not a card and has no link.
- **Rule**: `how_to_format.md`, Prerequisites: must be one `<DocCardList items={[...]} />`. FORMAT.MD Check 2: a prerequisite with no link fails.
- **Change**: [ ] Replace the sentence with a `DocCardList` with linked items, or drop the sentence (step 2 already asks for the email address). [ ] Keep the heading and the import.
- **Done when**: `## Prerequisites` contains one `DocCardList` with linked items, or the maintainers have decided the prerequisite is removed.

## Proposed outline
- Title and description
- Prerequisites: DocCardList (or removed prerequisite)
- Create your GitHub account: 1 Start the sign-up; 2 Enter your details; 3 Verify your email address (ends with the dashboard open)
- Troubleshooting: username isn't available
