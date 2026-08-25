---
id: JK-006
title: Add labels, due dates, and file backup
board: just-kanban
status: backlog
position: 6000
priority: medium
labels: [metadata, backup]
depends_on: [JK-003, JK-005]
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

# JK-006 — Add Labels, Due Dates, and File Backup

## Scope

Add board-scoped labels, visual due-date states, and file-oriented backup guidance.

## Acceptance Criteria

- Labels have names and display colors in frontmatter or the agreed board metadata format.
- Tasks support multiple labels.
- Due dates show unset, upcoming, due today, and overdue states.
- The app can reveal or open the active `tickets/` directory.
- Git and ordinary folder-copy backup workflows are documented.
- Markdown remains the primary storage format; JSON is not introduced as the source of truth.

## Dependencies

JK-003 and JK-005.
