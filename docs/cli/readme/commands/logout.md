---
doc_type: reference
slug: "/cli/readme/commands/logout"
description: "Remove local authentication credentials. You must sign in again before running CLI commands."
title: "Log out with the CLI (logout command)"
relates_to:
  - repo: TODO
    paths:
      - TODO
sidebar_label: "logout"
doc_version: drift
---

# Log out with the CLI (logout command)

Remove local authentication credentials. You must sign in again before running CLI commands.

## Overview

The `logout` command deletes stored credentials on this machine. It does not change your Code Capsules account password.

## Syntax

```bash
codecaps logout
```

## Options

| Option | Required | Description |
| --- | --- | --- |
| — | — | This command has no flags |

## Examples

```bash
codecaps logout
```

## Related

- 🔐 `login`. Authenticate again after logout.
- 🔎 `whoami`. Verify whether a session is active.
- 📋 Commands. Full command list.
