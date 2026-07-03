# Architecture

## Overview

Zefiro Sync is a desktop synchronization client that keeps one or more local
directories synchronized with a Zefiro Cloud account.

The application is heavily inspired by the architecture of the Nextcloud
Desktop Client but is designed specifically around the Zefiro Cloud API.

The application is divided into independent layers.

```
                   User
                     │
      ┌──────────────┴──────────────┐
      │                             │
      ▼                             ▼
 Desktop GUI                  Command Line
      │                             │
      └──────────────┬──────────────┘
                     ▼
            Synchronization Engine
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
 Local Scanner   SQLite DB    File Watcher
                     │
                     ▼
              Zefiro Python SDK
                     │
                     ▼
             Zefiro Cloud API
```

Every component has exactly one responsibility.

---

# Core Principles

The project follows five fundamental principles.

## 1. Layer Separation

Each layer only communicates with the layer immediately below it.

For example:

GUI

↓

Sync Engine

↓

SDK

↓

HTTP API

The GUI never performs synchronization.

The SDK never decides synchronization logic.

The Sync Engine never performs HTTP requests.

---

## 2. Stateless Synchronization

The planner never performs side effects.

Given:

- Local Snapshot
- Remote Snapshot
- Database Snapshot

The planner always produces the exact same synchronization plan.

This makes the planner deterministic and fully testable.

---

## 3. Offline First

The application always knows the previous synchronized state.

Synchronization never depends only on Local vs Remote.

Instead it compares

```
Previous State

Current Local

Current Remote
```

This enables:

- conflict detection
- deletion propagation
- rename detection
- recovery after crashes

---

## 4. Immutable Models

Internal state should be immutable.

Example

```python
@dataclass(slots=True, frozen=True)
class FileState:
    path: str
    checksum: str
    size: int
    modified: datetime
```

Avoid mutable dictionaries whenever possible.

---

## 5. Composition

Prefer

```
Planner

Executor

Scanner

Database

SDK
```

instead of

```
HugeSyncManager
```

No class should exceed roughly 400 lines.

---

# Layers

## GUI

Responsibilities

- Settings
- Tray icon
- Progress
- Notifications
- Conflict dialogs

Never:

- Hash files
- Execute HTTP requests
- Decide synchronization

---

## CLI

Provides automation.

Examples

```
zefiro sync

zefiro watch

zefiro login

zefiro status
```

The CLI simply invokes the Sync Engine.

---

## Sync Engine

The Sync Engine is the heart of the application.

Responsibilities

- Scan local folders
- Retrieve remote state
- Load SQLite metadata
- Build synchronization plan
- Execute operations
- Update metadata

The Sync Engine never knows HTTP.

---

## SDK

The SDK wraps every interaction with Zefiro.

Responsibilities

- Login
- Session
- Cookies
- Upload
- Download
- Delete
- Rename
- Metadata

The SDK behaves like any other Python library.

---

# Synchronization Flow

```
Scan Local

↓

Scan Remote

↓

Load Database

↓

Planner

↓

Synchronization Plan

↓

Executor

↓

Update Database

↓

Finished
```

---

# Synchronization Plan

The planner never uploads files.

Instead it returns operations.

Example

```
Upload(notes.txt)

Download(photo.jpg)

DeleteRemote(tmp.iso)

Conflict(report.docx)
```

Operations are later executed by the executor.

---

# Thread Model

The application should eventually use three threads.

Thread 1

GUI

Thread 2

Synchronization

Thread 3

Filesystem Watcher

The SDK should remain thread-safe.

---

# Future Architecture

Later versions may include:

- chunked uploads
- delta synchronization
- end-to-end encryption
- multiple accounts
- plugin support
- virtual filesystem
- bandwidth scheduler
- conflict resolution UI

The architecture should allow these features without major refactoring.
