---
slug: "/products/backend-capsule/add-procfile"
title: "Add a `Procfile` to a Backend Capsule"
description: "How to add a `Procfile` to a Backend Capsule on Code Capsules to define which processes run and how they start. Optional, but useful for custom commands."
doc_type: how-to
relates_to: [] # Procfile is not in codecaps-site. Start-command handling is platform-side.
---

import DocCardList from '@theme/DocCardList';

# Add a `Procfile` to a Backend Capsule

Add a `Procfile` to a Backend Capsule on Code Capsules to define which processes run and how they start. Optional, but useful for custom commands.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/deploy/', label: '🛠️ A deployed backend app', description: 'Deploy your application as a Backend Capsule first.'},
  ]}
/>

## Steps

1. **Name the file `Procfile`**

   Create a plain text file named exactly `Procfile`, with an uppercase **P** and no extension, such as `.txt` or `.py`. The name is case-sensitive, so `procfile` won't work.

2. **Add a line for each process**

   Use the format `<process type>: <command>`. Common process types include `web`, `worker`, and `clock`. Use the command to set the port the process runs on and any other process options.

   For a Flask application, add this line:

   ```
   web: python3 -m flask run --host=0.0.0.0 --port=$PORT
   ```

3. **Place the `Procfile` in the root directory**

   Put the `Procfile` in the root directory of your project. It won't work in any other location.

4. **Commit and deploy the change**

   Commit the `Procfile` to your repository and deploy the capsule. The Backend Capsule runs the processes you defined in the `Procfile`.

## Troubleshooting

<details>
<summary>The custom startup command doesn't run</summary>

The file isn't named exactly `Procfile` or isn't in the root directory of your project. Rename the file to `Procfile` with an uppercase **P**, and move it to the root directory.

</details>
