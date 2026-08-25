---
id: JK-004
title: Build desktop board navigation and layout
board: just-kanban
status: backlog
position: 4000
priority: medium
labels: [desktop, ui]
depends_on: [JK-003]
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

# JK-004 — Build Desktop Board Navigation and Layout

## Scope

Build the primary desktop UI: board navigation, board switching, fixed Kanban columns, empty states, malformed-ticket warnings, and file-conflict warnings.

## Acceptance Criteria

- Users can discover and switch between boards from ticket frontmatter.
- Each board renders Backlog, Today, Doing, and Done in order.
- The last-used board is restored on launch.
- Malformed files are visible as warnings and are not deleted.
- The layout is compact and keyboard-friendly.

## Dependencies

JK-003.
