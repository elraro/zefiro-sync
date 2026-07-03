# GUI Architecture (PySide6 Desktop Client)

## Overview

The Zefiro Sync GUI is a lightweight desktop application built on top of
the Sync Engine.

It is NOT responsible for synchronization logic.

It provides:

- system tray integration
- sync status visualization
- conflict notifications
- settings management
- manual sync control

---

# Design Goals

The GUI must:

- remain reactive and non-blocking
- never perform sync logic directly
- communicate only with CLI or Sync Engine API
- be cross-platform (Windows, macOS, Linux)
- consume minimal resources
- run in background indefinitely

---

# Architecture

```
                User Interface (PySide6)
                          │
                          ▼
                GUI Controller Layer
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
   Sync Engine API                  Notification System
          │
          ▼
   Sync Engine (background thread/process)
          │
          ▼
        SDK (Zefiro Client)
          │
          ▼
     Zefiro Cloud API
```

---

# Core Components

## 1. System Tray Application

The application runs primarily in the system tray.

### Behavior

- starts on system boot (optional)
- runs silently in background
- shows sync status icon
- provides quick actions

---

### Tray Menu

```
Zefiro Sync
├── Sync Now
├── Open Folder
├── Show Status
├── Settings
├── Pause Sync
└── Quit
```

---

## 2. Main Window (Optional UI)

The main window is not always open.

It is used for:

- detailed sync logs
- conflict resolution
- account management
- settings

---

## 3. Sync Status Panel

Displays:

- number of files synced
- upload/download progress
- last sync time
- current sync state

---

## 4. Notifications System

Used for:

- sync completed
- sync failed
- conflicts detected
- authentication issues

---

### Example Notification

```
Sync Conflict Detected

File: report.docx
Action required: Choose version to keep
```

---

# State Management

The GUI observes sync state via events:

```
Idle
Syncing
Paused
Error
Conflict
```

---

## State Flow

```
Idle
 ↓
Sync Triggered
 ↓
Syncing
 ↓
Success / Error / Conflict
 ↓
Idle
```

---

# Communication Model

The GUI must NOT directly access:

- SQLite
- filesystem scanning
- HTTP API

Instead it communicates via:

```
Sync Engine Controller
```

or CLI subprocess calls.

---

# Sync Engine Bridge

The GUI uses a bridge layer:

```python
class SyncController:
    def start_sync(self)
    def get_status(self)
    def pause_sync(self)
    def resume_sync(self)
```

This isolates UI from logic.

---

# Threading Model

## Threads

### 1. GUI Thread

- PySide6 event loop
- UI rendering
- user input

---

### 2. Sync Thread

- runs sync engine
- performs planning + execution
- never blocks UI

---

### 3. Watcher Thread

- monitors filesystem
- triggers sync events

---

## Rule

> The GUI thread must never block.

---

# Conflict Resolution UI

When a conflict occurs:

### Dialog

```
Conflict detected for file:

report.docx

[Local Version]  [Remote Version]  [Open Diff]
```

---

### Actions

- Keep Local
- Keep Remote
- Rename Both
- Open Diff Viewer

---

# Settings System

Settings stored via Sync Engine configuration layer.

---

## Settings UI

Categories:

### Sync

- sync folder
- auto sync interval
- selective sync

---

### Network

- bandwidth limit
- retry policy

---

### Account

- login/logout
- device info

---

# Icons and Status

## Tray Icons

- idle
- syncing
- error
- conflict

---

# Startup Behavior

Option:

```
Start Zefiro Sync on system startup
```

---

# Background Mode

When closed:

- GUI hides
- tray remains active
- sync continues running

---

# Performance Requirements

- GUI startup < 1 second
- minimal memory usage (<150MB target)
- no blocking operations

---

# Error Handling

GUI must display:

- authentication errors
- network errors
- sync conflicts
- disk errors

All errors come from Sync Engine.

---

# Logging

GUI uses logging but does NOT replace Sync Engine logs.

---

# Cross-Platform Considerations

## Windows

- system tray required
- startup registry integration

## macOS

- menu bar app behavior
- dock hiding option

## Linux

- system tray compatibility varies
- fallback UI needed

---

# Future Enhancements

- file explorer integration
- drag & drop sync folder selection
- version history viewer
- bandwidth graph
- real-time sync visualization
- plugin UI system

---

# Golden Rule

> The GUI is a visualization layer only.
> It must never contain synchronization logic.
