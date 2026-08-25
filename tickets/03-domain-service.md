---
id: JK-003
title: Implement Markdown domain service
board: just-kanban
status: backlog
position: 3000
priority: high
labels: [foundation, markdown]
depends_on: [JK-002]
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

# JK-003 — Implement Markdown Domain Service

## Scope

Implement the Rust service that selects a project root and applies board and task rules to Markdown ticket files under `<project-root>/tickets/`.

## Acceptance Criteria

- Boards are discovered from the `board` frontmatter field.
- The active project root can be selected and the ticket directory is resolved safely.
- Tickets can be created, read, edited, moved, reordered, completed, and deleted.
- Labels, dependencies, and due dates are validated.
- Unknown metadata and Markdown body content are preserved.
- External edits are detected before writes.
- Tauri commands return typed serializable results without exposing raw file operations to the UI.
- Task writes remain inside the active project’s `tickets/` directory.
- The service can later be reused by the LAN API and coding-agent workflows.

## Dependencies

JK-002.
