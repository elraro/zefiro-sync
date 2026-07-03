# CLI Specification

## Overview

The Zefiro Sync CLI provides a command-line interface for interacting with
the synchronization system.

It is built on top of the Sync Engine and does NOT contain business logic.

All logic lives in:

```
sync_engine/
zefiro_client/
```

The CLI is only a wrapper.

---

# Design Goals

The CLI must:

- be simple and predictable
- expose sync engine functionality directly
- avoid hidden behavior
- be scriptable
- support JSON output
- provide clear error messages

---

# Command Structure

```
zefiro <command> [options]
```

---

# Commands

## 1. sync

### Description

Runs a full synchronization cycle.

```
zefiro sync
```

---

### Behavior

1. Scan local filesystem
2. Fetch remote state
3. Load SQLite state
4. Run planner
5. Execute operations
6. Update database

---

### Options

```
--dry-run       Show planned operations only
--verbose       Detailed logs
--json          Output machine-readable format
```

---

### Output

Human-readable:

```
Sync completed:
- 12 files uploaded
- 3 files downloaded
- 1 conflict detected
```

JSON:

```json
{
  "uploaded": 12,
  "downloaded": 3,
  "conflicts": 1
}
```

---

## 2. watch

### Description

Runs continuous background synchronization using filesystem events.

```
zefiro watch
```

---

### Behavior

- monitors local directory using watchdog
- triggers sync on change
- batches events to avoid overload

---

### Options

```
--interval 5        # fallback polling interval
--debounce 2        # seconds
```

---

### Notes

Watcher MUST NOT directly modify sync state.

It only triggers:

```
sync_engine.run()
```

---

## 3. login

### Description

Authenticate with Zefiro Cloud.

```
zefiro login
```

---

### Behavior

Prompts for:

- username
- password
- optional OTP

Stores session securely via SDK.

---

### Security Rules

- never print passwords
- never log credentials
- store tokens only via SDK layer

---

## 4. status

### Description

Shows current sync state.

```
zefiro status
```

---

### Output

```
Connected as: user@example.com
Sync folder: ~/Zefiro
Last sync: 2026-07-04 10:12
Status: Idle
```

---

## 5. db

Database utilities.

### Reset database

```
zefiro db reset
```

---

### Inspect state

```
zefiro db inspect
```

---

## 6. config

Manage configuration.

```
zefiro config
```

---

### Examples

```
zefiro config set sync.folder ~/Zefiro
zefiro config get sync.folder
```

---

# Error Handling

All CLI errors must:

- return non-zero exit codes
- print human-readable message
- optionally output JSON

---

## Exit Codes

```
0   Success
1   General error
2   Authentication error
3   Network error
4   Sync conflict
5   Configuration error
```

---

# Logging Levels

```
--quiet     only errors
--normal    default
--verbose   debug logs
```

Logs must come from:

```
logging module
```

---

# Output Modes

## Human-readable (default)

Optimized for users.

---

## JSON mode

```
--json
```

Used for automation.

Example:

```
zefiro sync --json
```

---

# Execution Flow

CLI does NOT implement logic.

Example:

```
CLI → Sync Engine → Planner → Executor → SDK → API
```

---

# Watch Mode Architecture

```
Filesystem Events
        ↓
   Watcher Layer
        ↓
   Sync Trigger
        ↓
   Sync Engine
```

Watcher must:

- debounce events
- batch changes
- avoid duplicate sync calls

---

# Security Rules

CLI must NEVER:

- store credentials directly
- bypass SDK authentication
- expose tokens in logs
- access database internals directly

---

# Performance Requirements

- sync command must start under 500ms
- status must return instantly
- watch mode must use minimal CPU

---

# Future Extensions

CLI must support:

- selective sync
- multiple accounts
- pause/resume sync
- bandwidth limiting
- daemon mode
- plugin commands

---

# Golden Rule

> The CLI is a presentation layer only.
> It never contains business logic.
