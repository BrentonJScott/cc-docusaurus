# Format report: create-a-discord-account

- Run: 2026-11-30-0900
- Doc: docs/shared/create-a-discord-account.md
- Doc type: How-to guide (`doc_type: how-to`, matches page)
- Template: formats/how_to_format.md
- Feature/goal: shared page. Goal from description: sign up for Discord so you can own a bot and add it to a server.
- Format check: fail

## Content list
1. Have an email address you can open - prerequisite - Prerequisites (plain sentence, no link)
2. Open discord.com/register and enter details, click Continue - goal - Create your Discord account
3. Verify email via Discord's email; Discord signs you in - goal - Create your Discord account
4. Troubleshooting: resend verification email - n/a - Troubleshooting

## Check results
| Check | Status | Reason |
|---|---|---|
| Step 1 doc type | pass | matches |
| Check 1: Content | pass | steps reach the goal and end with the signed-in app |
| Check 2: Prerequisites | fail | the email prerequisite is plain text with no link |
| Check 3: Links | pass | only an external discord.com sign-up link (not a Code Capsules link); no internal links |
| Check 4: Format and style | fail | `## Prerequisites` is a sentence, not one `DocCardList` |

## Tickets
### create-a-discord-account-1
- **Type**: Format fix
- **Title**: Replace the Prerequisites sentence with a DocCardList or remove the prerequisite
- **Problem**: Under `## Prerequisites`: "You need an email address you can open to receive Discord's verification email." It is not a card and has no link.
- **Rule**: `how_to_format.md`, Prerequisites: must be one `<DocCardList items={[...]} />` with a `link` item per prerequisite. FORMAT.MD Check 2: a prerequisite with no link fails.
- **Change**: [ ] Replace the sentence with a `DocCardList`. An email address has no page to link, so either link a suitable shared page or drop the sentence (the email is needed in step 1 only to receive the code, and step 1 already asks for it). [ ] Keep the `## Prerequisites` heading and the `DocCardList` import.
- **Done when**: `## Prerequisites` contains one `DocCardList` with linked items, or the maintainers have decided the prerequisite is removed.

## Proposed outline
- Title and description
- Prerequisites: DocCardList (or removed prerequisite)
- Create your Discord account: 1 Register; 2 Verify your email address (ends with Discord open and signed in)
- Troubleshooting: verification email doesn't arrive
