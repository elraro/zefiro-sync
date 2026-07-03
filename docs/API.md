# Zefiro API Specification (SDK Contract)

## Overview

The `zefiro_client` package is the only component allowed to communicate with the Zefiro Cloud API.

It acts as a **stable abstraction layer** between:

```
Sync Engine  →  SDK  →  Zefiro Cloud API
```

The Sync Engine must NEVER:

- send HTTP requests
- handle authentication
- manage cookies
- interpret API responses directly

---

# Design Goals

The SDK must be:

- stable across API changes
- simple and minimal
- retry-safe
- stateless where possible
- thread-safe
- testable with mocks
- isolated from sync logic

---

# Core Responsibilities

The SDK is responsible for:

## 1. Authentication

- login
- logout
- session persistence
- OTP handling (if required)
- cookie/token management

---

## 2. File Operations

- upload files
- download files
- delete files
- move files
- rename files
- create directories
- list directories

---

## 3. Metadata

- file listing
- file size
- timestamps
- checksums (if provided by API)
- remote identifiers

---

## 4. Session Management

- automatic session refresh
- retry on expiration
- persistent login state

---

# Authentication Flow

Based on the existing `CloudManager`, authentication likely follows:

```
1. Username + password
2. Optional OTP verification
3. Session cookie/token issued
4. Device ID stored locally
```

---

## Login

```python
client.login(username, password, otp=None)
```

### Behavior

- establishes session
- stores cookies/token
- persists session locally

### Failures

- AuthenticationError
- OTPRequiredError
- NetworkError

---

## Logout

```python
client.logout()
```

Clears session locally and optionally server-side.

---

# File Model

All SDK operations use a unified model:

```python
@dataclass(slots=True, frozen=True)
class RemoteFile:
    path: str
    size: int
    checksum: str | None
    modified: datetime | None
    is_directory: bool
    remote_id: str | None
```

---

# Directory Listing

```python
client.list_directory(path: str) -> list[RemoteFile]
```

### Behavior

- returns full directory contents
- may be paginated internally
- must be normalized into a flat list

### Notes

- must NOT include sync metadata
- must NOT include internal API fields

---

# Upload

```python
client.upload_file(
    local_path: Path,
    remote_path: str
)
```

### Behavior

- streams file if large
- retries on transient errors
- preserves relative path structure

### Requirements

- must be idempotent where possible
- must support retry without duplication

---

# Download

```python
client.download_file(
    remote_path: str,
    local_path: Path
)
```

### Behavior

- atomic write (temp file → rename)
- retries safe
- preserves timestamps if supported

---

# Delete

```python
client.delete(path: str)
```

### Behavior

- removes file or directory
- must be safe to retry

---

# Move / Rename

```python
client.move(old_path: str, new_path: str)
```

or alias:

```python
client.rename(old_path: str, new_path: str)
```

### Behavior

- server-side rename if supported
- fallback: download + upload if needed (future behavior)

---

# Create Directory

```python
client.mkdir(path: str)
```

### Behavior

- creates remote folder structure
- must be idempotent

---

# Error Model

All SDK errors must inherit from:

```python
class ZefiroError(Exception):
    pass
```

---

## Standard Exceptions

### Authentication

- AuthenticationError
- OTPRequiredError
- SessionExpiredError

---

### File Operations

- UploadError
- DownloadError
- RemoteNotFoundError
- PermissionDeniedError

---

### Network

- NetworkError
- TimeoutError
- RateLimitError

---

# Retry Policy

All SDK methods must implement retry logic for:

- network timeouts
- temporary server failures (5xx)
- rate limits (429)

### Default policy:

```
max_retries = 3
backoff = exponential (1s → 2s → 4s)
```

---

# Thread Safety

The SDK must be safe for:

- concurrent uploads
- concurrent downloads
- parallel directory listings

Internal session state must be protected.

---

# Pagination Strategy

If API returns paginated results:

SDK must normalize into:

```python
list[RemoteFile]
```

The Sync Engine must NEVER handle pagination.

---

# Caching Rules

The SDK may cache:

- session tokens
- directory listings (short TTL optional)

The SDK must NOT cache:

- sync state
- file decisions
- planner logic

---

# Performance Requirements

The SDK should:

- stream large files
- avoid full file buffering
- reuse HTTP sessions
- minimize API calls

---

# Logging

SDK must use:

```python
logging.getLogger("zefiro_client")
```

Never print.

---

# Determinism

SDK responses must be consistent:

- normalize paths
- normalize timestamps
- avoid API-specific fields leaking upstream

---

# Security

SDK must:

- never log credentials
- never store plaintext passwords
- securely store session tokens
- validate SSL by default

---

# Future Extensions

The SDK must be designed to support:

- chunked uploads
- resumable transfers
- delta sync
- file versioning
- push notifications (webhooks)
- multi-device sessions

---

# Critical Rule

> The Sync Engine must be able to replace the SDK implementation without changing a single line of sync logic.

This is the core abstraction boundary of the entire system.
