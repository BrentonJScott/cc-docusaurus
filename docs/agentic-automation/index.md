---
slug: "/agentic-automation"
description: "A framework for building reliable agentic automation with git, simple code and cloud infrastructure, turning unpredictable AI into dependable automation."
title: "Agentic Automation for Business Processes"
sidebar_label: "Agentic Automation"
doc_version: drift
doc_type: explanation
---

import DocCardList from '@theme/DocCardList';

# Automate Your Business With AI Agents

A framework for building reliable agentic automation with git, simple code and cloud infrastructure, turning unpredictable AI into dependable automation.

## Overview

AI can write code, but production automation still needs structure. This framework pairs an orchestrator with single-purpose agents, typed contracts, and git-based deployment on Code Capsules.

## Why it matters

Businesses depend on predictable schedules, auditable changes, and recoverable failures. Workflows that live only in a no-code tool or a growing script are hard to review, test, or roll back, and calling an LLM from them adds unpredictability. This framework is for teams who want AI in their automation without losing that control.

## How it works

The framework rests on three ideas.

### Determinism

Wrap LLM calls in typed steps and keep orchestration deterministic. The orchestrator decides what runs and in what order, and each agent returns output that matches a typed contract.

### Microservice agents

Each agent does one task and is deployable independently, so you can change, test, or replace one agent without touching the rest.

### Git as the source of truth

Every change is reviewed, versioned, and reversible, because agents are deployed from git.

## When to use it

Use this framework when your automation must be reviewable, repeatable, and recoverable, and when you want AI steps to behave like any other part of your codebase. For a simple, stable, linear workflow, a no-code tool is usually enough.

| | No-code workflow | Agentic framework |
|---|---|---|
| Version control | None | Git history and rollback |
| Structure | Steps inside a tool | Orchestrator plus single-purpose agents |
| Setup effort | Low | Higher, because you write and deploy code |

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/agent-capsule/configure', label: '🛠️ Configure an agent', description: 'Set build, runtime, and model settings.'},
    {type: 'link', href: '/docs/products/agent-capsule/scale', label: '🛠️ Scale an agent', description: 'Give your Agent Capsule more CPU and memory.'},
  ]}
/>
