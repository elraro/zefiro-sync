# Synchronization Algorithm

## Overview

The synchronization engine is responsible for maintaining consistency between
a local directory and the user's Zefiro Cloud storage.

Unlike a backup tool, synchronization is **bidirectional**.

Changes may originate from:

- the local filesystem
- the remote cloud
- both simultaneously

The engine must detect all situations and produce a deterministic execution
plan.

---

# Design Goals

The algorithm must satisfy the following goals:

- Never lose user data
- Never overwrite conflicting modifications
- Recover from crashes
- Be resumable
- Produce deterministic results
- Minimize network traffic
- Minimize filesystem operations
- Scale to very large directories

---

# Three-Way Synchronization

Synchronization is **never** performed by comparing only Local and Remote.

Instead three states are compared.

```
             Previous State
                    ▲
                    │
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
 Local Snapshot         Remote Snapshot
```

This previous state is stored inside SQLite.

Without it the engine cannot distinguish:

- modified files
- deleted files
- renamed files
- conflicts

---

# Synchronization Cycle

Every synchronization follows the same pipeline.

```
1 Scan Local

↓

2 Scan Remote

↓

3 Read SQLite

↓

4 Build Snapshot Objects

↓

5 Planner

↓

6 Synchronization Plan

↓

7 Executor

↓

8 Update SQLite

↓

Done
```

Only the executor performs side effects.

---

# Snapshots

The planner works only with immutable snapshots.

Example:

```python
FileState(
    path="Photos/cat.jpg",
    checksum="...",
    size=12345,
    modified=datetime(...)
)
```

Three collections are provided:

```
LocalSnapshot

RemoteSnapshot

PreviousSnapshot
```

The planner never accesses the filesystem.

---

# Path Union

The planner creates a set containing every known path.

Example

Local

```
A
B
C
```

Remote

```
A
B
D
```

Database

```
A
B
C
D
```

Union

```
A
B
C
D
```

Every path is evaluated exactly once.

---

# Decision Matrix

For each path:

```
local

remote

previous
```

are inspected.

The planner classifies the state.

Possible states include:

- unchanged
- new local
- new remote
- locally modified
- remotely modified
- deleted locally
- deleted remotely
- conflict

---

# State Machine

```
               New
                │
                ▼
          Local Only

                │
                ▼
            Upload

                │
                ▼
          Synchronized

        ▲               ▲
        │               │
Modified Local     Modified Remote

        │               │
        ▼               ▼

Upload            Download

        ▲               ▲
        │               │

      Conflict Detection

        │

        ▼

Conflict Operation
```

---

# New Local File

Condition

```
Local exists

Remote missing

Previous missing
```

Action

```
Upload
```

---

# New Remote File

Condition

```
Remote exists

Local missing

Previous missing
```

Action

```
Download
```

---

# Local Modification

Condition

```
Previous checksum != Local checksum

Remote checksum == Previous checksum
```

Action

```
Upload
```

---

# Remote Modification

Condition

```
Previous checksum != Remote checksum

Local checksum == Previous checksum
```

Action

```
Download
```

---

# Conflict

Condition

```
Previous != Local

Previous != Remote

Local != Remote
```

This means both sides changed independently.

The planner must NEVER overwrite.

Instead:

```
ConflictOperation
```

is generated.

---

# Conflict Resolution

The executor creates:

```
report.docx

report (conflict 2026-07-03 desktop).docx
```

Both files are preserved.

The GUI later allows the user to merge or discard one version.

---

# Local Deletion

Condition

```
Previous exists

Remote exists

Local missing
```

Action depends on policy.

Policies may include:

```
Delete Remote

Restore Local

Ask User
```

Default:

```
Delete Remote
```

---

# Remote Deletion

Condition

```
Previous exists

Local exists

Remote missing
```

Default:

```
Delete Local
```

---

# Rename Detection

Future optimization.

Instead of

```
Delete

Upload
```

detect

```
Rename
```

when

```
same checksum

different path
```

This reduces network usage dramatically.

---

# Planner Output

The planner never modifies anything.

It returns:

```python
[
    Upload(...),
    Download(...),
    DeleteRemote(...),
    DeleteLocal(...),
    Conflict(...)
]
```

The list is deterministic.

---

# Operation Ordering

Operations are executed in a safe order.

Recommended order

```
mkdir

downloads

uploads

renames

deletes

database update
```

This minimizes failures.

---

# Retry Strategy

Transient errors should be retried.

Example

```
Network timeout

↓

Retry

↓

Retry

↓

Retry

↓

Failure
```

Recommended:

```
3 retries

exponential backoff
```

---

# Crash Recovery

If the application crashes:

SQLite still contains

Previous State

After restart:

Planner recomputes the plan.

The planner is therefore idempotent.

---

# Large Files

Future versions should support

- chunked uploads
- resumable uploads
- resumable downloads

These features belong to the SDK.

The planner remains unchanged.

---

# Parallelism

The planner is single-threaded.

The executor may perform multiple transfers concurrently.

Future configuration:

```
4 uploads

4 downloads
```

---

# Performance Optimizations

Avoid hashing unchanged files.

Algorithm

```
mtime changed?

↓

No

↓

Reuse previous checksum

↓

Yes

↓

Compute SHA256
```

This makes rescans nearly instantaneous.

---

# Ignore Rules

The scanner should respect:

```
.zefiroignore
```

Syntax should follow `.gitignore`.

Ignored files never enter the planner.

---

# Determinism

The planner must produce the same operations
given the same snapshots.

Randomness is forbidden.

Filesystem order must never affect the result.

---

# Unit Tests

Every planner decision should have a dedicated test.

Examples:

```
new_local_file()

new_remote_file()

modified_local()

modified_remote()

conflict()

deleted_local()

deleted_remote()

rename_detection()

ignored_files()

crash_recovery()
```

The planner should eventually reach nearly 100% test coverage.

---

# Summary

The synchronization engine consists of two completely independent components.

```
Planner

↓

Operations

↓

Executor
```

The planner decides.

The executor acts.

Keeping these responsibilities separate is the single most important design
decision in the project.
