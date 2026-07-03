# Testing Strategy

## Overview

The Zefiro Sync client relies heavily on deterministic behavior.

Because synchronization involves:

- file systems
- network APIs
- stateful databases

we must simulate all external systems in tests.

---

# Testing Philosophy

## 1. Deterministic First

Every test must produce the same result every run.

No randomness is allowed.

---

## 2. No Real Network Calls

The Zefiro API MUST be mocked in all tests.

---

## 3. No Real Filesystem Dependency

Use temporary directories only.

---

## 4. Planner is the Core Target

The most important component to test is:

```
sync_engine/planner.py
```

It must be:

- pure
- deterministic
- side-effect free

---

# Test Layers

We define 5 levels of testing.

```
1. Unit Tests
2. Integration Tests (Mocked SDK)
3. Snapshot Tests
4. Conflict Scenario Tests
5. Performance Tests
```

---

# 1. Unit Tests

## Scope

Test individual components:

- scanner
- hashing
- database
- operations
- SDK interface (mocked)

---

## Example

```python
def test_hashing_consistency():
    assert hash_file("a.txt") == hash_file("a.txt")
```

---

# 2. Integration Tests

## Scope

Test interaction between:

```
Sync Engine + Fake SDK + SQLite
```

No real API calls.

---

## Fake SDK

```python
class FakeZefiroClient:
    def __init__(self):
        self.files = {}

    def upload_file(self, local, remote):
        self.files[remote] = local.read_bytes()
```

---

# 3. Snapshot Tests (Critical)

## Purpose

Ensure planner produces identical results for identical inputs.

---

## Example

```
Local:
  A.txt (modified)

Remote:
  A.txt (old)

Previous:
  A.txt (older)
```

Expected:

```
Upload(A.txt)
```

---

## Test pattern

```python
def test_planner_snapshot():
    result = planner.plan(local, remote, previous)

    assert result == [
        Upload("A.txt")
    ]
```

---

# 4. Conflict Scenario Tests

These are the most important tests in the system.

---

## Case 1: Dual modification

```
Previous: A.txt (hash 1)

Local:    A.txt (hash 2)

Remote:   A.txt (hash 3)
```

Expected:

```
Conflict(A.txt)
```

---

## Case 2: Local delete, remote modify

```
Previous: A.txt

Local: missing

Remote: modified
```

Expected behavior depends on policy:

Default:

```
Download(A.txt)
```

or configurable:

```
DeleteRemote(A.txt)
```

---

## Case 3: Rename detection

```
Same checksum
Different path
```

Expected:

```
Rename(old, new)
```

---

# 5. Crash Recovery Tests

## Goal

Ensure system can recover after interruption.

---

## Scenario

1. Planner generates operations
2. Executor starts executing
3. System crashes

---

## After restart

```
Pending operations in DB
```

Expected:

```
Resume execution safely
```

---

## Test

```python
def test_crash_recovery():
    db.insert_operation("upload", "A.txt")

    engine.resume()

    assert db.is_clean()
```

---

# Filesystem Testing

Use temporary directories:

```python
import tempfile
```

Never use real user folders.

---

# Remote Testing (Mock SDK)

All tests must use:

```
FakeZefiroClient
```

It must simulate:

- latency
- failures
- missing files
- partial responses

---

# Performance Tests

## Goal

Ensure scalability to:

- 100,000+ files

---

## Metrics

Measure:

- scan time
- planner time
- DB lookup time

---

## Example

```python
def test_large_directory_performance():
    generate_files(100000)

    start = time()

    planner.plan(...)

    assert time() - start < 2.0
```

---

# Regression Tests

Every bug must become a test.

Example:

```
Bug: duplicate upload on rename

Fix: add rename detection

Test added: test_rename_no_duplicate_upload()
```

---

# Property-Based Testing (Optional but recommended)

Use `hypothesis`.

Example:

```
Random file trees → planner must never delete valid data
```

---

# Mock Scenarios Library

We define reusable scenarios:

```
scenario_new_file()
scenario_modified_file()
scenario_deleted_file()
scenario_conflict()
scenario_large_tree()
```

---

# Test Coverage Goals

Minimum:

- Planner: 95%
- Scanner: 90%
- Database: 90%
- SDK: mocked only

---

# Continuous Integration

CI must run:

```
pytest
ruff
mypy
```

on every commit.

---

# Golden Rule

> If a synchronization bug is possible, it must be reproducible as a test.
