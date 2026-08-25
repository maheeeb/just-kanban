# Just Kanban — Markdown-First Plan

## Product direction

Just Kanban is a lightweight Kanban app for Apple Silicon macOS. It manages ordinary project task lists; it does not write code or orchestrate coding agents.

The project’s `tickets/` directory is the source of truth. The desktop UI parses and writes those Markdown files directly. Future coding agents can inspect the same files, create new tickets, update status, and add notes using normal repository workflows.

The user selects a project root directory. Just Kanban operates on `<project-root>/tickets/` and does not write task state into the app’s own installation directory.

## Non-goals

- Agent execution or autonomous coding
- Git worktrees, terminals, diffs, or code review
- Accounts, cloud sync, or remote hosting
- Native mobile applications
- Notifications or recurring tasks
- A database-backed task store

## Technical shape

```text
Svelte 5 + TypeScript UI
              │ Tauri commands
              ▼
Rust Markdown task service
       ┌──────┴──────┐
       ▼             ▼
 tickets/*.md    Optional LAN HTTP API
       │             │
       └──── same files and rules ────┘
```

- **Frontend:** Svelte 5, TypeScript, Vite.
- **Desktop shell:** Tauri v2.
- **Task storage:** Markdown files with YAML frontmatter.
- **Task content:** Normal Markdown body for notes, scope, and acceptance criteria.
- **Project scope:** The active project root selected by the user, with tasks under its `tickets/` directory.
- **Runtime state:** An in-memory index may be built while the app is open, but it is only a cache; files remain authoritative.
- **Phone access:** An optional explicitly enabled same-Wi-Fi HTTP service reads and writes the same ticket files.

## Ticket file format

Each task is one Markdown file under `tickets/`. The filename should be stable and ID-based, for example `JK-001-bootstrap-tauri-macos.md`.

```yaml
---
id: JK-001
title: Bootstrap Tauri macOS project
board: just-kanban
status: backlog
position: 1000
priority: medium
labels:
  - foundation
depends_on: []
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

## Scope

Describe the task in normal Markdown.

## Acceptance Criteria

- A concrete, verifiable outcome.
```

Allowed status values are `backlog`, `today`, `doing`, and `done`. These map directly to the four fixed Kanban columns. `position` is an integer used to order tasks within a column. A missing optional field receives a safe default when parsed.

The body is intentionally agent-friendly: an agent can read the ticket as plain Markdown, update only frontmatter when moving it, and append progress or completion notes without needing an API or database client.

## File handling rules

- Parse only Markdown files with the expected frontmatter shape.
- Resolve the active task directory as `<project-root>/tickets/`.
- Never write task state outside the active project’s `tickets/` directory.
- Ignore `README.md`, hidden files, and malformed files with a visible warning instead of silently deleting them.
- Use stable IDs from frontmatter and filenames; do not use titles as identifiers.
- Write changes through a temporary file followed by an atomic rename.
- Before overwriting a ticket, detect whether it changed externally; reload and report a conflict rather than silently overwriting newer content.
- Preserve Markdown body content and unknown frontmatter fields where possible.
- Treat Git, file copy, or ordinary folder backup as the backup mechanism.

## Delivery phases

### Phase 1 — Foundation (JK-01, JK-02)

- [x] Tauri v2 + Svelte 5 + TypeScript project foundation.
- [x] Apple Silicon target and `.app`/`.dmg` build scripts.
- [x] Remove the database dependency and keep the shell storage-neutral.
- [ ] Define and validate the ticket frontmatter contract.
- [ ] Implement Markdown discovery and parsing.
- [ ] Implement safe atomic Markdown writes.
- [ ] Add parser and round-trip tests.

### Phase 2 — Markdown domain service (JK-03)

- [ ] Implement board discovery from the `board` frontmatter field.
- [ ] Implement ticket create, read, update, move, reorder, complete, and delete operations.
- [ ] Implement label and due-date validation.
- [ ] Preserve unknown metadata and Markdown body content.
- [ ] Detect external edits before writes.
- [ ] Expose typed Tauri commands without exposing raw file operations to the UI.
- [ ] Keep the service reusable by the future LAN API and coding-agent workflows.

### Phase 3 — Desktop board experience (JK-04, JK-05)

- [ ] Replace the foundation screen with board navigation and board management.
- [ ] Render fixed columns in `Backlog → Today → Doing → Done` order.
- [ ] Add task capture, editing, completion, deletion, movement, and ordering.
- [ ] Show title, due-date state, labels, and dependency indicators.
- [ ] Support keyboard-friendly desktop operation.
- [ ] Show malformed-ticket and external-conflict warnings without destroying files.

### Phase 4 — Labels, dates, and file backup (JK-06)

- [ ] Add board-scoped labels and visual due-date states.
- [ ] Provide a folder reveal/open action for the active ticket directory.
- [ ] Document Git/folder-copy backup and restore workflows.
- [ ] Do not add JSON as the primary storage format.

### Phase 5 — Optional LAN phone access (JK-07, JK-08)

- [ ] Keep LAN access disabled by default.
- [ ] Start and stop the service without restarting the app.
- [ ] Generate an expiring random session token and QR URL.
- [ ] Read and write the same Markdown files through the shared service.
- [ ] Provide a phone layout focused on quick capture, movement, and completion.

### Phase 6 — Verification and packaging (JK-09, JK-10)

- [ ] Test parsing, round-trip formatting, atomic writes, conflicts, malformed files, and concurrent refresh.
- [ ] Test desktop and phone clients against the same ticket files.
- [ ] Build and launch the Apple Silicon `.app`.
- [ ] Build the optional `.dmg`.
- [ ] Document local/ad-hoc signing and defer public notarization.

## Agent integration guidelines

Coding agents should treat `tickets/` as a task manifest, not as an instruction to modify source code automatically.

- Read `tickets/README.md` before creating or updating tickets.
- Select work by `status`, `board`, `priority`, and `depends_on`.
- Move a ticket by changing only its frontmatter status and position.
- Record implementation discoveries in the ticket body.
- Mark a ticket `done` only when its acceptance criteria are verified.
- Leave unrelated tickets and unknown frontmatter fields unchanged.
- Use normal Git diffs and pull requests to review ticket changes.

## Completion definition

A phase is complete when its ticket acceptance criteria pass, file changes round-trip without losing content, and the behavior is documented. The app must remain a file-based task manager and must not grow into an agent executor.
