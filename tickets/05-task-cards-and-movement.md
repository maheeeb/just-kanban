---
id: JK-005
title: Build task cards and movement
board: just-kanban
status: backlog
position: 5000
priority: high
labels: [desktop, ui]
depends_on: [JK-003, JK-004]
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

# JK-005 — Build Task Cards, Editor, and Movement

## Scope

Implement task cards, quick capture, task editing, completion, deletion, drag-and-drop movement, and ordering.

## Acceptance Criteria

- Users can create tasks with a required title.
- Users can edit notes, due dates, labels, and dependencies.
- Tasks can move between columns and be reordered by updating frontmatter.
- Users can complete and delete tasks.
- Cards show title, due-date status, labels, and dependency state.
- Desktop keyboard task capture is supported.
- Task deletion requires confirmation.

## Dependencies

JK-003 and JK-004.
