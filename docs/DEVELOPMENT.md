# Development Guide

## Overview

This document explains how to set up, develop, test, and contribute to the
Zefiro Sync project.

It is intended for both:

- human contributors
- AI coding assistants (Copilot, ChatGPT, etc.)

---

# Tech Stack

## Required

- Python 3.12+
- SQLite (built-in)
- pytest
- ruff (linting)
- mypy (type checking)

## Optional (UI)

- PySide6 (desktop GUI)
- Typer (CLI)
- watchdog (filesystem events)

---

# Project Setup

## 1. Clone repository

```bash
git clone <repo>
cd zefiro-sync
```

---

## 2. Create virtual environment

```bash
python -m venv .venv
source .venv/bin/activate   # Linux/macOS
.venv\Scripts\activate      # Windows
```

---

## 3. Install dependencies

```bash
pip install -e .
```

For development:

```bash
pip install -r requirements-dev.txt
```

---

# Project Structure

```
src/
  zefiro_client/
  sync_engine/
  cli/
  gui/
  watcher/

docs/
tests/
```

---

# Development Philosophy

## 1. Modular design

Each module must:

- do one thing only
- be independently testable
- avoid circular dependencies

---

## 2. No hidden side effects

Functions must not:

- modify global state
- perform hidden IO
- trigger network calls implicitly

---

## 3. Dependency injection

All external dependencies must be injected:

```python
def sync(engine, client, db):
    ...
```

Never instantiate global singletons inside logic modules.

---

# Running the Project

## CLI

```bash
zefiro sync
```

## Watch mode

```bash
zefiro watch
```

## Debug mode

```bash
ZEFIRO_DEBUG=1 zefiro sync
```

---

# Testing

## Run tests

```bash
pytest
```

---

## Test structure

```
tests/
  test_planner.py
  test_scanner.py
  test_database.py
  test_sdk_mock.py
```

---

## Rules

- No network access in tests
- SDK must be mocked
- Planner must be deterministic
- Tests must be repeatable

---

# Mocking Strategy

The SDK must be fully mockable.

Example:

```python
class FakeZefiroClient:
    def upload_file(self, *args, **kwargs):
        pass
```

Used in tests instead of real API.

---

# Code Style

## Linting

Run:

```bash
ruff check .
```

## Formatting

```bash
ruff format .
```

---

## Type checking

```bash
mypy src/
```

---

# Logging

All modules must use logging:

```python
import logging

logger = logging.getLogger(__name__)
```

Never use `print()`.

---

# Debugging

Enable debug logs:

```bash
ZEFIRO_DEBUG=1
```

Logs must include:

- file path
- operation type
- sync decision reason

---

# Sync Engine Debug Mode

The sync engine must support:

```python
engine.plan(debug=True)
```

Which outputs:

- full snapshot comparison
- decision tree
- operation list

---

# Database Development

## Reset database

```bash
rm zefiro.db
```

or:

```bash
zefiro db reset
```

---

## Inspect database

```bash
sqlite3 zefiro.db
```

---

# Performance Guidelines

- avoid scanning full filesystem unnecessarily
- reuse file hashes when possible
- batch database writes
- minimize API calls

---

# Common Pitfalls

## 1. Mixing layers

Never do this:

```python
sync_engine.upload_file()
```

Only:

```python
client.upload_file()
```

---

## 2. Using dicts for state

Wrong:

```python
{"path": "...", "size": 123}
```

Correct:

```python
FileState(...)
```

---

## 3. Hidden network calls

Never let sync engine trigger HTTP indirectly.

---

# Contribution Workflow

## 1. Create branch

```bash
git checkout -b feature/sync-planner
```

## 2. Write tests first

TDD is strongly encouraged.

## 3. Implement feature

Keep changes small and modular.

## 4. Run checks

```bash
ruff check .
pytest
mypy src/
```

---

# CI Expectations

Every pull request must pass:

- lint (ruff)
- type checks (mypy)
- tests (pytest)

---

# Architecture Rules (Strict)

These are non-negotiable:

- Sync Engine MUST NOT use HTTP
- SDK MUST NOT contain sync logic
- Database MUST NOT be accessed outside database module
- GUI MUST NOT perform sync decisions
- CLI MUST NOT contain business logic

---

# Future Development

The architecture must remain compatible with:

- multi-account support
- selective sync
- encryption
- chunked uploads
- delta sync
- background daemon mode

---

# Golden Rule

> If a feature requires breaking layer boundaries, the design is wrong.
