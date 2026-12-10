---
slug: "/agentic-automation/deployment-model"
description: >-
  How agentic automation is deployed on Code Capsules — git as the deployment
  primitive, the `Procfile` pattern, environment variables, and the capsule
  lifecycle that keeps idle agents at zero cost.
title: "How Agent Deployment Works on Code Capsules"
sidebar_label: "Deployment Model"
doc_type: explanation
relates_to: [] # Orchestrator and agent code not found in any accessible repo.
---

import DocCardList from '@theme/DocCardList';

# How Agent Deployment Works on Code Capsules

Agents are deployed like any other backend service on Code Capsules: you push to git, the platform builds the app, and a `Procfile` tells it how to start. The infrastructure is handled by the platform, and the deployment history is handled by git.

## Overview

An orchestrator is a backend service. An agent is a backend service. Both are deployed exactly like any other application on Code Capsules. The only thing you need to think about is the application code.

## Why it matters

When AI can write code, the temptation is to let it also deploy that code. Generate a script, run it immediately, see if it works. Skip the commit, skip the review, skip the history.

That is the wrong model, not because AI-generated code is untrustworthy, but because all code deployed to production systems should be trustworthy for the same structural reasons.

- **A commit is a record of intent.** When an agent starts behaving unexpectedly, a git log answers "what changed?" precisely.
- **A pull request is a review checkpoint.** A PR makes a change visible, questionable, and rejectable before it affects a running system. For agents that call external APIs, send emails, or modify records, that checkpoint matters.
- **A branch is a safe experiment.** A new prompt, model, or output format on a branch leaves the production agent unaffected until you merge.
- **A revert is a fix.** `git revert` and a new deploy are usually faster than understanding a failure at 2am.

The syntax of the agent code is irrelevant. TypeScript, Python, Go: what matters is that the code went through git before it reached production.

## How it works

### The `Procfile` pattern

Every agent and the orchestrator uses a `Procfile` to declare how the process starts:

```
web: node dist/index.js
```

This is the entire deployment configuration. Code Capsules reads the `Procfile`, starts the process on the declared port, and manages health routing, restart on crash, and log aggregation. For TypeScript projects, the build step compiles to JavaScript first with `npm run build`, and `npm start` runs `node dist/index.js`. No Docker configuration, no Kubernetes manifests, no server provisioning.

### Environment variables as configuration

Agents are configured entirely through environment variables. The same container image can run in development, staging, and production with different behaviour, and sensitive values such as API keys never appear in the codebase.

```bash
# Behaviour
AGENT_MODE=api           # "startup" in production, "api" in development
PORT=3000

# Infrastructure
REDIS_URL=redis://...

# Orchestrator
ORCHESTRATOR_WEBHOOK_URL=https://orchestrator.codecapsules.io/webhook

# Agent-specific secrets
ANTHROPIC_API_KEY=sk-...
GOOGLE_SERVICE_ACCOUNT_JSON=eyJ...  # base64-encoded service account key
GSC_SITE_URL=https://www.example.com/
```

Every agent ships with a `.env.example` file that documents every variable it requires. On Code Capsules, these become the capsule's environment variables, set once in the dashboard and never committed to the repository.

### The capsule lifecycle

The scale-to-zero model is what makes this architecture cost-efficient at scale.

**At rest (between workflow runs):** the agent capsule has zero replicas. The container image exists, but no compute is allocated.

**Wake sequence (orchestrator triggers a run):**

1. The orchestrator calls the Code Capsules API: `PATCH /capsules/:id` with `{ scaling: { desiredReplicas: 1 } }`
2. Code Capsules provisions a container from the cached image, typically 10–30 seconds for a cold start
3. The agent's Express server starts, and the BullMQ worker connects to Redis
4. The orchestrator polls `GET /health` until it receives `{ status: "ok" }`
5. The orchestrator POSTs the job to `POST /run`
6. The agent processes the job and POSTs results to the webhook URL

**After the run:**

1. The orchestrator receives the webhook result
2. The orchestrator calls the Code Capsules API: `PATCH /capsules/:id` with `{ scaling: { desiredReplicas: 0 } }`
3. The capsule scales back to zero, and billing stops

The orchestrator drives the entire agent lifecycle. The agent has no opinion about when it runs or how long it stays alive.

## When to use it

The cost of this architecture is almost entirely determined by the orchestrator, the one always-on component. Agent capsules incur compute cost only while they run.

For a weekly SEO audit where the analysis takes roughly five minutes:

- **Orchestrator:** always-on, smallest plan sufficient for a Node.js process
- **SEO agent:** about five minutes of compute per week
- **Redis:** always-on, shared with the orchestrator if running on the same capsule or on a small dedicated instance

Fifty-two five-minute agent runs a year cost little compared with one always-on service. As you add agents, each adds only a marginal cost, proportional to how often it runs and how long it takes, not a baseline fixed cost. The system can have dozens of registered agents, most running for minutes per week, with total infrastructure cost approaching that of a single always-on service.

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/agentic-automation/deployment/', label: '🛠️ Deploy a new agent', description: 'Step-by-step deployment of a new agent.'},
    {type: 'link', href: '/docs/agentic-automation/the-framework/', label: '💡 The Framework', description: 'How the orchestrator drives agent capsules.'},
    {type: 'link', href: '/docs/agentic-automation/designing-agents/', label: '💡 Designing Agents', description: 'How to draw agent boundaries.'},
  ]}
/>
