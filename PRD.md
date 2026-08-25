# Just Kanban — Product Requirements

## Product summary

Just Kanban is a small personal Kanban app for managing project task lists on Apple Silicon macOS. It stores tasks as Markdown files in the project repository so humans and coding agents can use the same source of truth.

The app helps users organize work. It does not execute agents, write code, manage Git worktrees, or autonomously change source code.

## Goals

- Provide a simple four-column Kanban workflow.
- Store every task as readable, versionable Markdown.
- Make tasks easy for future coding agents to discover and update.
- Work offline without accounts, cloud services, or a database.
- Support optional quick access from a phone browser on the same Wi-Fi network.
- Preserve normal Markdown notes, acceptance criteria, and progress updates.

## Project selection

The user selects a project root directory. The app reads and writes only the `tickets/` directory under that root:

```text
project-root/
  src/
  tickets/
    JK-001-example-task.md
```

The app must not write task state into its own installation directory or into project source files outside `tickets/`.

## Non-goals

- AI or coding-agent execution.
- Automatic code changes.
- Cloud sync or remote hosting.
- Native iOS or Android application.
- Notifications or recurring tasks.
- Team collaboration.
- Git branch, worktree, terminal, or diff management.

## Kanban workflow

Every board uses four fixed columns:

1. Backlog
2. Today
3. Doing
4. Done

The column is represented by the ticket frontmatter `status` value:

```text
backlog | today | doing | done
```

## Ticket storage

Each task is a Markdown file under `tickets/`.

```yaml
---
id: JK-001
title: Example task
board: just-kanban
status: backlog
position: 1000
priority: medium
labels: [foundation]
depends_on: []
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

## Scope

Normal Markdown content lives here.

## Acceptance Criteria

- A concrete outcome.
```

Required fields are `id`, `title`, `board`, `status`, and `position`. Optional fields include `priority`, `labels`, `depends_on`, `due`, `created_at`, and `updated_at`.

The filename must remain stable and contain the task ID. The Markdown body is user-facing content and must be preserved during edits.

## Agent integration

Coding agents may use the ticket files to plan work without being asked to write code:

- Read `tickets/README.md` to understand the format.
- Select tasks using `status`, `board`, `priority`, and `depends_on`.
- Create new Markdown tickets for discovered work.
- Move tasks by changing `status` and `position`.
- Add findings and progress under Markdown sections such as `Notes`.
- Set `status: done` only after acceptance criteria are verified.
- Preserve unknown frontmatter fields and unrelated ticket files.
- Use Git diffs for review and history.

The Kanban app and coding agents must operate on the same files and follow the same validation rules.

## File safety

- Malformed tickets are reported and left untouched.
- Unknown frontmatter fields are preserved.
- Writes use temporary files and atomic rename.
- External changes are detected before overwrite.
- The app never silently deletes a ticket because it cannot parse it.

## Phone access

Phone access is optional and disabled by default. When enabled, the Mac exposes a temporary authenticated HTTP service on the local network. The phone browser reads and writes the same Markdown ticket files.

Phone v1 focuses on:

- Quick capture.
- Board selection.
- Task editing.
- Moving tasks.
- Completing tasks.

## Success criteria

- A user can manage project tasks without a database or online service.
- A ticket can be understood and edited in any text editor.
- A coding agent can create and update tickets using normal file operations.
- The app can detect malformed or externally changed files safely.
- The same task state is visible from the desktop app, phone browser, Git, and coding-agent workflows.
