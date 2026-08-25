---
id: JK-002
title: Add Markdown ticket storage and parser
board: just-kanban
status: backlog
position: 2000
priority: high
labels: [foundation, markdown]
depends_on: [JK-001]
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

# JK-002 — Add Markdown Ticket Storage and Parser

## Scope

Define and implement the file-based task format under `tickets/`. Markdown files with YAML frontmatter are the source of truth; no SQLite or other database is required.

## Acceptance Criteria

- The parser discovers valid ticket Markdown files while ignoring `README.md`, hidden files, and malformed files with warnings.
- Required fields are validated: `id`, `title`, `board`, `status`, and `position`.
- Allowed statuses are `backlog`, `today`, `doing`, and `done`.
- Optional fields receive safe defaults for labels, dependencies, priority, due date, and timestamps.
- Markdown bodies and unknown frontmatter fields survive a read/write round trip.
- Writes use a temporary file followed by an atomic rename.
- External changes are detected before overwriting a ticket.
- The parser and writer have no database dependency.

## Dependencies

JK-001.
