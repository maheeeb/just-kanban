# Ticket Format

Tickets are the source of truth for Just Kanban. Keep one task per Markdown file under this directory.

## Frontmatter

Every ticket should begin with YAML frontmatter:

```yaml
---
id: JK-001
title: Short task title
board: just-kanban
status: backlog
position: 1000
priority: medium
labels: []
depends_on: []
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---
```

Allowed `status` values:

- `backlog`
- `today`
- `doing`
- `done`

The status maps directly to the four fixed Kanban columns. `position` controls ordering within a column. Use stable IDs in filenames, such as `JK-001-short-task-title.md`.

## Body

Use normal Markdown after the frontmatter. Recommended sections are:

```md
## Scope

What this task covers.

## Acceptance Criteria

- A concrete, verifiable result.

## Notes

Optional implementation or project notes.
```

Coding agents may update frontmatter and append notes, but should preserve the task ID, unknown fields, and existing Markdown content.

Malformed tickets should be reported and left untouched. Moving a task means changing its `status` and `position`; completing it means setting `status: done` and updating `updated_at`.
