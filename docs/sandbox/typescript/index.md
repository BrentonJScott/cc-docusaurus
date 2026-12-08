---
doc_type: reference
slug: "/sandbox/typescript"
title: "Sandbox SDK for TypeScript & Node.js"
relates_to:
  - repo: TODO
    paths:
      - TODO
description: "The @codecapsules/sandbox TypeScript SDK for creating and managing Firecracker microVM sandboxes."
sidebar_label: "TypeScript SDK"
doc_version: drift
---

# Sandbox SDK for TypeScript & Node.js

The `@codecapsules/sandbox` package is the official TypeScript client for the Sandbox API on Node.js 18+.

## Overview

Install from npm, set `CODECAPSULES_API_KEY`, and use `Sandbox.using()` for automatic cleanup or `Sandbox.create()` for manual lifecycle control.

## Installation

| Item | Value |
| --- | --- |
| Package | `@codecapsules/sandbox` |
| Node.js | 18+ |
| Install | `npm install @codecapsules/sandbox` |

## Lifecycle patterns

| Pattern | When to use |
| --- | --- |
| `Sandbox.using()` | Recommended: auto-delete when the callback finishes |
| `Sandbox.create()` + `delete()` | Manual control |
| `await using` (TS 5.2+) | Explicit async disposal |

## Related

- 📋 API reference. Methods, types, and errors.
- 🚀 [Quick start](/docs/sandbox/quickstart). Run your first sandbox command.
- 📋 Python SDK. Python client for the same API.
