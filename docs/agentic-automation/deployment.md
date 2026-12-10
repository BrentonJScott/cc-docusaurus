---
slug: "/agentic-automation/deployment"
description: >-
  Deploying agentic automation with Code Capsules — git as the deployment
  primitive, the `Procfile` pattern, environment variables, and the capsule
  lifecycle that keeps idle agents at zero cost.
title: "How to deploy business automation agents"
sidebar_label: "Deployment"
doc_type: how-to
relates_to: [] # Orchestrator and agent code not found in any accessible repo.
---

import DocCardList from '@theme/DocCardList';

# How to deploy business automation agents

Deploy a new automation agent to Code Capsules by pushing it to git, testing it in isolation, and registering it with the orchestrator. The agent runs as a Backend Capsule that starts and stops with each workflow run.

## Prerequisites

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/deploy/', label: '🛠️ A deployed backend app', description: 'Deploy a backend app as a Backend Capsule first.'},
  ]}
/>

## Steps

1. **Write the agent**

   Copy the scaffolding from an existing agent. Replace the job logic in `src/jobs/` with your new task. Update `.env.example` with any new variables the job requires.

2. **Push to git and deploy on Code Capsules**

   Create a new Backend Capsule connected to the agent's git repository. Set all required environment variables in the capsule settings. Set `AGENT_MODE=api` for the initial test.

3. **Test the agent in isolation**

   With `AGENT_MODE=api`, the agent waits for a `POST /run`. Use the Postman collection from the API docs to send a test payload:

   ```json
   {
     "workflowId": "test",
     "stepId": "my-new-step",
     "runId": "00000000-0000-0000-0000-000000000001",
     "input": {},
     "config": {
       "webhookUrl": "https://webhook.site/your-test-id",
       "timeoutSeconds": 300
     }
   }
   ```

   Inspect the output at your webhook.site URL. Confirm the `AgentRunResult` shape matches what you expect.

4. **Register the agent with the orchestrator**

   Add the agent to `src/registry/index.ts` in the orchestrator project:

   ```typescript
   {
     id: 'my-new-agent',
     name: 'My New Agent',
     capsuleId: process.env.CC_CAPSULE_ID_MY_NEW_AGENT ?? '',
     baseUrl: process.env.CC_AGENT_URL_MY_NEW_AGENT ?? 'http://localhost:3002',
   }
   ```

   Add the capsule ID and URL to the orchestrator's environment variables. Add the agent as a step in an existing workflow, or define a new workflow with a cron schedule.

5. **Set the production mode**

   Update the agent capsule's `AGENT_MODE` environment variable from `api` to `startup`. In this mode, the agent enqueues its job immediately on startup, runs it, reports back, and waits to be scaled down. The orchestrator handles everything from there.

6. **Deploy the updated orchestrator**

   Push the orchestrator changes to git. Code Capsules redeploys it. On startup, `registerSchedules()` picks up the new workflow definition and registers its cron schedule with BullMQ. The new workflow runs on its next scheduled tick.

## Troubleshooting

<details>
<summary>The new workflow doesn't run on schedule</summary>

The orchestrator registers workflow schedules when it starts. Push the orchestrator changes and let Code Capsules redeploy it, so `registerSchedules()` picks up the new workflow.

</details>

<details>
<summary>The agent doesn't start a job in production</summary>

The agent still has `AGENT_MODE=api`, so it waits for a `POST /run`. Set `AGENT_MODE` to `startup` in the agent capsule's environment variables.

</details>
