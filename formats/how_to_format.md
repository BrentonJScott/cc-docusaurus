# How-to Guide Format

A How-to guide takes a reader who already knows what they want to do to one goal, such as deploying an app or changing a setting. It's task-focused: no teaching, no background. `FORMAT.MD` checks How-to guides against this file. A guide that breaks any rule marked **must** fails the format check. Rules without **must** are guidance for writers; the format check doesn't raise tickets for them.

- **Use it for:** deployment guides and other single-task pages.
- **Location:** a How-to guide can live in any folder inside `docs/`. The format check identifies it by its structure, not by the folder it's in.
- **Built-in pieces only:** use Markdown and what Docusaurus provides out of the box: the `DocCardList` theme component for prerequisites and `<details>` for troubleshooting. Don't add custom components, CSS, inline `style` props, or other files. `src/css/custom.css` styles these pieces on every page.

## Layout

```
Deploy Your Web App                           ← # title
Deploy the demo web app and see ...           ← description

Prerequisites
  ┌─────────────────────┐ ┌─────────────────────┐
  │ 👤 An account        │ │ 🍴 Fork the demo repo │  ← one card per prerequisite,
  │ Sign up and ...     │ │ Fork the repo ...   │    2 columns, each links to
  └─────────────────────┘ └─────────────────────┘    a shared page

Deploy your web app                           ← says what the reader is doing
  1. Start a new app                          ← numbered steps: title, then
     Click New App ...                          description, flowing into
  2. Choose the repository                      each other
     On Source Code, choose ...
  5. Check the build                          ← last step: the goal is reached
     The first build is in progress.

Troubleshooting
  ▸ The repository dropdown is empty          ← each symptom is a collapsed
  ▾ The build fails ...                         item; click to expand the fix
      The build command is wrong ...
```

## Sections

A How-to guide **must** have these sections, in this order, and no others:

| # | Section | What goes in it |
|---|---|---|
| 1 | Title and description | Frontmatter, the `DocCardList` import, one `#` title, and one or two sentences that say what the reader will have at the end. |
| 2 | `## Prerequisites` | One card for each thing the reader needs before the first step that isn't part of the goal. |
| 3 | `## <Verb> your <Thing>` | The steps, as one numbered list. The heading says what the reader is doing, such as `## Deploy your web app`. |
| 4 | `## Troubleshooting` | Problems the reader might hit, each a collapsed item with its fix. |

No other sections: no Goal, Screenshots, Setup, Next steps, or Video guides.

## Converting an existing guide

Older guides are often laid out as a run of task sections, such as **Setup**, **Create an Account**, and **Deploy the App**. Move each part like this:

| Old content | Where it goes |
|---|---|
| Intro paragraph | The one or two sentences under the title. |
| Setup tasks that aren't the goal, such as creating an account, forking a repo, or connecting a service | `## Prerequisites`: one card each. Their steps are removed. |
| Logging in | Removed. Having an account is the prerequisite. |
| The task itself (the numbered list) | The steps section. |
| "You should see your deployed application" and similar end states | The end of the last step. |
| Images and screenshots | Removed. |
| Explanations of product concepts | Removed. |
| "Other guides" links, video tips, "Next steps" | Removed. |

## Title and description

- Directly after the frontmatter, import the card list: `import DocCardList from '@theme/DocCardList';`
- The page **must** have one `#` title.
- Directly under the title, one or two sentences repeat the `description`. They say what the reader will see at the end. This is the guide's goal.
- Nothing else goes between the title and `## Prerequisites`: no images, tips, or admonitions.

## Prerequisites

- Add a card for anything the first step assumes the reader already has, such as an account, a Space, or a fork of the demo repo. Don't add cards for general tools or knowledge the steps don't name.
- The prerequisites **must** be one `<DocCardList items={[...]} />`, with one item per prerequisite:
  - `type`: always `'link'`.
  - `href`: the shared page that explains how to do it. Shared pages have slugs starting with `/shared/`, so link them as `/docs/shared/<page>`. Never link to the live product site instead of a docs page.
  - `label`: one emoji, then two to four words naming what the reader needs, such as `'👤 An account'`. The emoji becomes the card icon.
  - `description`: one line saying what the reader does on that page, such as `'Sign up and open your dashboard.'`
- Use the same emoji for the same prerequisite in every guide, chosen from the emoji table in `writing_style.md`.
- Don't explain a prerequisite on the guide page.
- If the shared page doesn't exist yet, the format check raises a ticket to create it.

## Steps

- The heading **must** be `## <Verb> your <Thing>`, saying what the reader is doing, such as `## Deploy your web app`.
- The steps **must** be one numbered list directly under the heading. Each item is:
  - A title in bold on the first line: a short imperative phrase, such as **Connect the repository**. Don't write "Step N:" (the number is the list number).
  - A description under it, indented to the list item: one to three short sentences, or a short bulleted list when the reader enters several values on one screen.
- Steps contain only the actions needed to reach the goal, starting from a reader who has every prerequisite and is logged in.
- Each step is one action or one screen. If the step happens on a page or screen with a visible name, name it in bold.
- Steps **must not** contain images, tips, or admonitions.
- The last step ends with what the reader sees when the goal is reached. Whether the steps actually get there is checked in `CODE_COMPARE.md`.

## Troubleshooting

- **Must** have at least one entry.
- Each entry **must** be one `<details>` block:
  - `<summary>`: the symptom as the reader sees it, such as "The build fails because the output folder isn't found." Keep it to one line.
  - Body: one or two sentences, the cause and then the fix.
- Leave a blank line after `<summary>…</summary>` and before `</details>`, so the body renders as Markdown.

## Template

````md
---
slug: "/<category>/<page>"
title: "<Title>"
description: >-
  <One or two sentences on what the reader will see at the end.>
sidebar_label: "<Label>"
doc_version: drift
---

import DocCardList from '@theme/DocCardList';

# <Title>

<Same one or two sentences as the description.>

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/shared/<page>', label: '<emoji> <Title>', description: '<One line.>'},
  ]}
/>

## <Verb> your <Thing>

1. **<Title>**

   <Action.>

2. **<Title>**

   <Description that ends with the reader seeing the goal.>

## Troubleshooting

<details>
<summary><Symptom></summary>

<Cause and fix.>

</details>
````
