# Zefiro Sync

> A cross-platform desktop synchronization client for Zefiro Cloud Storage.

**Zefiro Sync** aims to provide a desktop experience similar to the Nextcloud Desktop Client, allowing users to synchronize one or more local folders with their Zefiro Cloud account.

---

## Project Goals

- Bidirectional synchronization
- Cross-platform (Linux, Windows and macOS)
- Automatic background synchronization
- Conflict detection and resolution
- Offline-first architecture
- Resume interrupted transfers
- Selective synchronization
- Modern desktop interface
- CLI for automation
- Open-source and extensible

---

## Status

🚧 **Early development**

Current focus:

- [ ] Extract reusable Python SDK from `CloudManager`
- [ ] Local filesystem scanner
- [ ] SQLite metadata cache
- [ ] Synchronization planner
- [ ] Synchronization executor
- [ ] File watcher
- [ ] CLI
- [ ] Desktop GUI

---

# Architecture

```
             GUI (PySide6)
                    │
            CLI (Typer)
                    │
                    ▼
          Synchronization Engine
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
 Local Filesystem        SQLite Metadata
        │
        ▼
          Zefiro Python SDK
                    │
                    ▼
            Zefiro Cloud API
```

The synchronization engine never communicates directly with the cloud.

Only the SDK (`zefiro_client`) is responsible for API communication.

---

# Repository Layout

```
zefiro-sync/

src/

    zefiro_client/
        client.py
        auth.py
        session.py
        api.py
        models.py
        exceptions.py

    sync_engine/
        scanner.py
        planner.py
        executor.py
        operations.py
        hashing.py
        database.py
        state.py
        conflicts.py
        watcher.py

    cli/

    gui/

tests/

docs/
```

---

# Synchronization

Synchronization is based on three states.

```
Current Local

Current Remote

Previous Synchronized State
```

The previous synchronized state is stored in SQLite.

This enables:

- conflict detection
- deletion propagation
- rename detection
- resumable synchronization

---

# Development Roadmap

## Phase 1

Build reusable SDK.

## Phase 2

Filesystem scanner.

## Phase 3

SQLite metadata.

## Phase 4

Synchronization planner.

## Phase 5

Synchronization executor.

## Phase 6

Watchdog integration.

## Phase 7

CLI.

## Phase 8

Desktop application.

---

# Design Principles

- SOLID
- Composition over inheritance
- Dependency injection
- Immutable state
- Extensive unit testing
- Type hints everywhere

---

# Technologies

Python 3.12+

Libraries:

- requests
- watchdog
- typer
- pydantic
- sqlite3
- PySide6
- pytest

---

# Future Features

- Selective Sync
- Multi-account support
- End-to-end encryption
- Version history
- Bandwidth limiting
- Chunked uploads
- Resume interrupted uploads
- Resume interrupted downloads
- System tray integration
- Automatic updates

---

# Inspiration

This project follows ideas used by:

- Nextcloud Desktop Client
- Syncthing
- Dropbox
- Seafile
- ownCloud Desktop Client

while implementing the synchronization protocol required by Zefiro Cloud Storage.

---

# License

MIT
