# GitHub Copilot Instructions

This document defines the coding standards and architectural rules for this project.

## Objective

Build a production-quality synchronization client similar to the Nextcloud Desktop Client.

This is **not** a backup application.

Synchronization must be bidirectional.

---

# Architecture

```
GUI
 │
CLI
 │
 ▼
Sync Engine
 │
 ▼
Zefiro SDK
 │
 ▼
Cloud API
```

Each layer must remain independent.

---

# Rules

## SDK

The package `zefiro_client` is responsible for:

- login
- authentication
- cookies
- uploads
- downloads
- delete
- rename
- mkdir
- metadata retrieval

Nothing else.

No synchronization logic belongs here.

---

## Sync Engine

The sync engine must never import:

- requests

It only communicates through:

```python
client.upload()

client.download()

client.list_directory()
```

---

## Planner

The planner must never execute operations.

It only generates operations.

Example:

```python
Upload(path)

Download(path)

DeleteRemote(path)

DeleteLocal(path)
```

---

## Executor

The executor executes operations.

Never calculate synchronization decisions inside the executor.

---

# Database

SQLite.

Never access SQLite directly outside the database module.

---

# Hashing

Use SHA-256.

Never rely exclusively on modification timestamps.

---

# Dataclasses

Prefer:

```python
@dataclass(slots=True)
```

Avoid dictionaries for internal models.

---

# Exceptions

Never raise generic Exception.

Use custom exceptions.

---

# Logging

Use Python logging.

Never use print().

---

# Typing

All public methods must include type hints.

Avoid Any whenever possible.

---

# File Size

Prefer modules under 400 lines.

Prefer functions under 50 lines.

---

# SOLID

Follow SOLID principles.

Prefer composition.

Avoid inheritance unless required.

---

# Tests

Every module must have tests.

Planner tests should not require network access.

Mock the SDK.

---

# Future

Design the project so these features can be added without major refactoring:

- selective sync
- encryption
- multiple accounts
- chunked uploads
- bandwidth limiting
- desktop notifications
- version history
