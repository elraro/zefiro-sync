# SQLite Database Design

## Overview

The Zefiro Sync client uses SQLite as the **single source of truth for synchronization state**.

It stores:

- File metadata
- Synchronization state
- Last known remote state
- Operation journal
- Crash recovery information

This design ensures:

- offline-first behavior
- deterministic synchronization
- crash recovery
- scalability to large directories

---

# Design Goals

The database must:

- support 100,000+ files efficiently
- allow fast lookup by path
- allow fast lookup by hash
- support transactional sync operations
- enable crash recovery
- avoid redundant storage
- remain schema-versioned

---

# Core Principle

The database does NOT store files.

It stores **state about files**.

---

# Schema Overview

We use multiple tables instead of a single monolithic table.

```
files
state
remote_files
operations
metadata
schema_version
```

---

# Table: files

Represents the **current known local state**.

```sql
CREATE TABLE files (
    path TEXT PRIMARY KEY,
    size INTEGER NOT NULL,
    checksum TEXT,
    mtime INTEGER NOT NULL,
    is_deleted INTEGER DEFAULT 0,
    last_scanned INTEGER
);
```

### Purpose

This table reflects the latest scan of the local filesystem.

---

# Table: remote_files

Represents the **last known remote state**.

```sql
CREATE TABLE remote_files (
    path TEXT PRIMARY KEY,
    remote_id TEXT,
    size INTEGER,
    checksum TEXT,
    mtime INTEGER,
    last_updated INTEGER
);
```

### Purpose

This avoids repeatedly querying the API.

It is a cached mirror of the cloud state.

---

# Table: state

Represents the **last synchronized snapshot baseline**.

```sql
CREATE TABLE state (
    path TEXT PRIMARY KEY,
    local_checksum TEXT,
    remote_checksum TEXT,
    last_sync INTEGER,
    sync_status TEXT
);
```

### sync_status values

- synced
- conflicted
- deleted_local
- deleted_remote
- pending

---

# Table: operations

This is the **crash recovery journal**.

Every sync cycle writes operations before execution.

```sql
CREATE TABLE operations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    path TEXT NOT NULL,
    operation_type TEXT NOT NULL,
    status TEXT DEFAULT 'pending',
    created_at INTEGER,
    executed_at INTEGER,
    retry_count INTEGER DEFAULT 0,
    error TEXT
);
```

### operation_type

- upload
- download
- delete_local
- delete_remote
- mkdir
- rename
- conflict

---

# Table: metadata

Stores global configuration and sync settings.

```sql
CREATE TABLE metadata (
    key TEXT PRIMARY KEY,
    value TEXT
);
```

Examples:

- device_id
- last_full_sync
- sync_root_path
- account_id

---

# Table: schema_version

Used for migrations.

```sql
CREATE TABLE schema_version (
    version INTEGER PRIMARY KEY
);
```

---

# Indexes

To ensure performance:

```sql
CREATE INDEX idx_files_mtime ON files(mtime);
CREATE INDEX idx_files_checksum ON files(checksum);
CREATE INDEX idx_remote_files_checksum ON remote_files(checksum);
CREATE INDEX idx_operations_status ON operations(status);
```

---

# Core Concepts

## 1. Files vs State

- `files` = current local filesystem scan
- `remote_files` = cached cloud snapshot
- `state` = last synchronization baseline

This separation is critical.

---

## 2. Operation Journal

Before executing any action:

1. Insert into `operations`
2. Execute operation
3. Mark as completed

This ensures crash recovery.

---

## 3. Idempotency

All operations must be safe to retry.

Example:

```
upload(file.txt)
```

If interrupted, it can be safely executed again.

---

## 4. Crash Recovery

On startup:

```
SELECT * FROM operations WHERE status = 'pending'
```

Then:

- resume execution
- retry failed operations
- rebuild consistency

---

## 5. Sync Cycle Flow

```
1. Scan local filesystem
2. Fetch remote state (or cache)
3. Load previous state
4. Planner generates operations
5. Insert operations into DB
6. Executor runs operations
7. Update state table
8. Mark operations completed
```

---

## 6. Consistency Model

The database guarantees:

- eventual consistency
- no lost updates
- deterministic replay

---

## 7. Large Scale Support

Optimizations for large directories:

- primary key lookup by path
- indexed checksum lookups
- incremental updates
- batched writes
- transaction grouping

---

## 8. Transactions

Every sync cycle must be wrapped in a transaction:

```sql
BEGIN TRANSACTION;

-- insert operations
-- update state
-- update files

COMMIT;
```

If failure occurs:

```
ROLLBACK
```

---

## 9. Schema Migration Strategy

Migrations are manual but versioned.

Example:

```
if version == 1:
    apply_migration_2()
```

No external ORM required.

---

## 10. Future Extensions

The schema is designed to support:

- file versioning
- delta sync
- multi-device sync
- encryption metadata
- selective sync
- conflict resolution UI

---

# File State Lifecycle

```
Local file created
        ↓
files table updated
        ↓
Planner detects change
        ↓
Operation inserted
        ↓
Executor runs operation
        ↓
state table updated
```

---

# Key Design Decision

The most important architectural choice:

> SQLite is not just a cache. It is the synchronization memory.

Without it:

- conflicts cannot be detected
- deletions cannot be tracked
- renames cannot be inferred

---

# Summary

This database design ensures:

- fast incremental sync
- crash-safe execution
- deterministic planner behavior
- scalable performance
- future extensibility

It is the foundation of the entire Zefiro Sync system.
