# Just Kanban

Just Kanban is a lightweight, Markdown-first Kanban app for Apple Silicon macOS. It manages project task lists through ordinary files under `tickets/`.

The app is designed to be useful to humans and easy for future coding agents to integrate with. Agents can read, create, move, and update tickets through Markdown and Git without needing a database or service-specific client.

## Storage

Each task is one Markdown file with YAML frontmatter:

```text
tickets/
  README.md
  JK-001-bootstrap-tauri-macos.md
  JK-002-markdown-storage.md
```

The frontmatter contains the machine-readable fields:

- `id`
- `title`
- `board`
- `status`: `backlog`, `today`, `doing`, or `done`
- `position`
- `priority`
- `labels`
- `depends_on`
- `due`
- `created_at`
- `updated_at`

The rest of each file is normal Markdown for scope, notes, acceptance criteria, and agent progress.

There is no database. The app may build an in-memory index for fast rendering, but the Markdown files remain authoritative.

The user selects a project root, and Just Kanban reads and writes only that project’s `tickets/` directory.

See [`tickets/README.md`](tickets/README.md) for the complete ticket format.

## Development

```sh
bun install
bun run tauri:dev
```

Build the Apple Silicon application bundle:

```sh
bun run tauri:build:app
```

Build the optional DMG installer:

```sh
bun run tauri:build:dmg
```

## Design boundaries

- No agent execution or autonomous coding.
- No database-backed task state.
- No accounts, cloud sync, or remote hosting.
- No native mobile app.
- Optional phone access will use the same local Markdown files over same-Wi-Fi HTTP.
- Git remains an optional, useful backup and review mechanism.
