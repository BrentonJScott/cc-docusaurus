# Format check: build-a-slackbot-with-node.js-to-monitor-your-applications

- Run timestamp: 2026-11-30-1050
- Doc file: `docs/tutorials/build-a-slackbot-with-node.js-to-monitor-your-applications.md`
- Doc type: tutorial (from `doc_type` frontmatter, matches the page)
- Template used: `formats/tutorial_format.md` (with `formats/writing_style.md`)
- Feature and goal: Build a Monitoring Slackbot (GOAL: Expect the guide's described outcome on test-platform.codecapsules.io). Note: `DOCUMENTED_FEATURES.md` was not found in the working tree or on local `main`, so the goal was taken from the run brief.
- Format check: fail

## Content list

Build steps (Check 1). Every instruction sits inside a Part, so no prerequisite or remove items were found.

1. `build`: Create the GitHub repository. Under `## Part 1: Create the repository and base project`.
2. `build`: Run `npm init`. Under Part 1.
3. `build`: Run `npm install express body-parser superagent`. Under Part 1.
4. `build`: Create `index.js` and `.gitignore`. Under Part 1.
5. `build`: Commit and push the base project. Under Part 1.
6. `build`: Create a Backend Capsule. Under `## Part 2: Create the capsule and Slack app`.
7. `build`: Create the Slack app. Under Part 2.
8. `build`: Add the `chat:write` bot scope. Under Part 2.
9. `build`: Create the `/stats` slash command. Under Part 2.
10. `build`: Get the bot token. Under `## Part 3: Send a startup message`.
11. `build`: Add `SLACK_BOT_TOKEN` to the capsule. Under Part 3.
12. `build`: Get the channel ID. Under Part 3.
13. `build`: Add `SLACK_CHANNEL_ID` to the capsule. Under Part 3.
14. `build`: Invite the bot to the channel. Under Part 3.
15. `build`: Add the startup code to `index.js`. Under Part 3.
16. `build`: Add the `start` script to `package.json`. Under Part 3.
17. `build`: Commit and push to deploy. Under Part 3.
18. `build`: Add the `require` and the `/stats` handler to `index.js`. Under `## Part 4: Add the /stats command with verification`.
19. `build`: Commit and push the handler. Under Part 4.
20. `build`: Try `/stats` in Slack. Under Part 4.
21. `build`: Add `rawBodySaver` and change the `bodyParser` line in `index.js`. Under Part 4.
22. `build`: Add `signing.js`. Under Part 4.
23. `build`: Add `SLACK_SIGNING_SECRET` to the capsule. Under Part 4.
24. `build`: Import and use the check in `index.js`. Under Part 4.
25. `build`: Commit and push the final version. Under Part 4.

Prerequisites (Check 2). Seven cards under `## Prerequisites`, plus one knowledge sentence ("You also need basic knowledge of JavaScript."). The cards are labelled `prerequisite`, and none is explained inside the steps.

Checkpoints: one `:::tip[Checkpoint]` after the list in each of Parts 1 to 4. The Part 4 checkpoint says what the reader sees at the end.

## Check results

| Check | Status | Reason |
|---|---|---|
| Check 1: Content | pass | Every build step is inside a Part. No prerequisite or remove instructions sit inside a Part. Each Part has a checkpoint that says what the reader sees. Code the reader adds has a file path. Part 4 ends with `/stats` working on the deployed capsule. No alternatives are offered. |
| Check 2: Prerequisites | pass | All four shared pages exist: `docs/shared/create-an-account.md`, `create-a-space.md`, `create-a-github-account.md`, `connect-github.md`. No Shared page ticket is needed. |
| Check 3: Links | pass | All internal links resolve: the four `/docs/shared/*` pages above, `/docs/tutorials/build-a-mern-job-board` (`docs/tutorials/build-a-mern-job-board.md`), `/docs/full-stack` (`docs/full-stack/index.md`), and `/docs/products/frontend-capsule/deploy` (`docs/products/frontend-capsule/deploy.md`). The page has no images. External links are not checked against the live site. |
| Check 4: Format and style | fail | Rule W9 fails (see checklist). |

### Check 4 checklist

Rules from `tutorial_format.md` (T) and `writing_style.md` (W).

| Rule | Result | Decisive text |
|---|---|---|
| T1 Sections in order: What you'll build, Prerequisites, Part N, Summary, Next steps, Troubleshooting | pass | `##` headings match the template order. |
| T2 Title and description: frontmatter, `DocCardList` import, one `#` title, 1 to 2 sentences | pass | One `#` title, one-sentence description. |
| T3 Sentences under the title repeat the description | pass | Line 15 repeats the description on line 5. |
| T4 What you'll build: a short paragraph on the finished result | pass | Line 19, one paragraph. |
| T5 What you'll build: no screenshots | pass | No images. |
| T6 What you'll build: says what the reader will do | pass | "You'll also verify Slack's request signature..." |
| T7 Prerequisites: one `DocCardList`, one card per prerequisite, linked to `docs/shared/`, a How-to guide, or a tool download site | pass | One `DocCardList`, seven cards. The Slack workspace card links to slack.com, which is not a download site. It is doubtful, so it is not a finding. |
| T8 Prerequisites: a card for the deployed-app guide, if the tutorial builds on one | not applicable | Text absent. The tutorial does not build on a deployed app. |
| T9 Prerequisites: tools as cards | pass | Git and Node.js cards. |
| T10 Prerequisites: knowledge as one sentence under the cards | pass | "You also need basic knowledge of JavaScript." |
| T11 Two to five parts | pass | Four parts. |
| T12 Each part starts with one or two sentences on what the reader does | pass | Each Part has one "In this part, you'll ..." sentence. |
| T13 Steps are one numbered list with bold title and indented description | pass | Each Part's list starts with a bold title on its own line. |
| T14 Numbering runs from 1 across the tutorial | pass | Steps 1 to 25. |
| T15 Full code with file path in code format above each code block | pass | `.gitignore`, `index.js`, `package.json`, `signing.js` each sit on their own line above the block. |
| T16 Each step gives something to do | pass | Each step is an action. |
| T17 At most one sentence of explanation per step | pass | Explanation sentences in steps 3, 15, 16, 17, 18, 21, 22 are each one sentence. |
| T18 One path only | pass | No "you could also" or option wording found. |
| T19 Each part ends with a `:::tip[Checkpoint]` after the list | pass | Checkpoints after steps 5, 9, 17, 25. |
| T20 Checkpoints have no screenshots | pass | None. |
| T21 Last part ends with the result running where the tutorial says | pass | Part 4 checkpoint, and Summary says deployed on Code Capsules. |
| T22 Summary: 2 to 4 sentences, no new content | pass | Three sentences. |
| T23 Next steps: one `DocCardList` of 2 or 3 cards | pass | Three cards. |
| T24 Troubleshooting: `<details>` with one-line summary, 1 to 2 sentence body | pass | One block, two-sentence body. |
| T25 Frontmatter has `slug`, `title`, `description`, `sidebar_label`, `doc_version: drift` | pass | All present. `doc_type: tutorial` is also present. |
| W1 One page is one type | pass | Tutorial only. |
| W2 Frontmatter keys present | pass | As T25. |
| W3 `DocCardList` import directly after frontmatter | pass | Line 11. |
| W4 Shared prerequisite pages are linked, not repeated | pass | Prerequisites link to `/docs/shared/*`. |
| W5 Address the reader as "you"; steps in the imperative | pass | "Click **Next**", "Commit and push". |
| W6 No "simply", "just", "easy" | pass | Searched; none found. |
| W7 UI labels in bold, exactly as on screen | pass | Labels could not be checked against the live screen (browser not used). No defect found in the text. |
| W8 Values the reader types or selects are in code format | fail | Lines 43, 93, 97, 101, 105 (see ticket). |
| W9 Controls named by what they say or do, not by colour or position alone | pass | Each control is named by its label. |
| W10 No UI framework names | pass | None. |
| W11 Cards: title 2 to 5 words; description one line | pass | All card titles and descriptions meet this. |
| W12 Card emoji | not checked | Excluded by FORMAT.MD. |
| W13 Numbered steps: bold title alone on first line, blank line, description | pass | Each step follows this pattern. |
| W14 Troubleshooting is a plain `<details>` block with no `style` prop | pass | Plain block. |
| W15 Internal links use `/docs/...` paths | pass | All internal links use `/docs/`. |
| W16 Link text says where the link goes, never "here" | pass | None found. |
| W17 No screenshots or images | pass | None. |

Note on W8: the rule is numbered W8 in the checklist above. The fail ticket cites it as `writing_style.md`, Words: "Put values the reader types or selects in code format."

## Tickets

### build-a-slackbot-with-node.js-to-monitor-your-applications-1

- **Type**: Format fix
- **Title**: Put typed and selected values in code format
- **Problem**: Five values the reader types or selects are in italics or bold, not code:
  - Line 43: "Create a new repository on GitHub named _slackbot_"
  - Line 93: "choose your _slackbot_ repository and the `main` branch"
  - Line 97: "Name the app (this tutorial uses _Serverbot_)"
  - Line 101: "choose **chat:write**"
  - Line 105: "Name it _/stats_, enter the description _Returns key stats from the app_"
- **Rule**: `writing_style.md`, Words (rule W8): "Put values the reader types or selects in code format: `npm run build`, `main`."
- **Change**:
  - Line 43: `_slackbot_` becomes `` `slackbot` ``.
  - Line 93: `_slackbot_` becomes `` `slackbot` ``.
  - Line 97: `_Serverbot_` becomes `` `Serverbot` ``.
  - Line 101: `**chat:write**` becomes `` `chat:write` ``.
  - Line 105: `_/stats_` becomes `` `/stats` ``, and `_Returns key stats from the app_` becomes `` `Returns key stats from the app` ``.
- **Done when**: No italic or bold value in the doc is one the reader types or selects, and the five lines above use code format. The rest of the doc is unchanged.

## Proposed outline

- Frontmatter: keep as is (`slug`, `title`, `description`, `sidebar_label`, `doc_version: drift`, `doc_type: tutorial`).
- `import DocCardList from '@theme/DocCardList';`
- `# Build a Monitoring Slackbot`, then the description sentence.
- `## What you'll build`: one short paragraph.
- `## Prerequisites`: one `DocCardList` (seven cards), then "You also need basic knowledge of JavaScript."
- `## Part 1: Create the repository and base project`: intro sentence, steps 1 to 5, Checkpoint.
- `## Part 2: Create the capsule and Slack app`: intro sentence, steps 6 to 9, Checkpoint.
- `## Part 3: Send a startup message`: intro sentence, steps 10 to 17, Checkpoint.
- `## Part 4: Add the /stats command with verification`: intro sentence, steps 18 to 25, Checkpoint.
- `## Summary`: three sentences.
- `## Next steps`: one `DocCardList` (three cards).
- `## Troubleshooting`: one `<details>` block.
