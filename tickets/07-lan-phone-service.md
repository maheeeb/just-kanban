---
id: JK-007
title: Add optional LAN phone service
board: just-kanban
status: backlog
position: 7000
priority: medium
labels: [phone, network]
depends_on: [JK-003]
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

# JK-007 — Add Optional LAN Phone Service

## Scope

Implement the optional same-Wi-Fi HTTP service for phone access, using the same Markdown files and domain rules as the desktop app.

## Acceptance Criteria

- LAN access is disabled by default.
- Users can start and stop the service without restarting the app.
- The API reads and writes the same `tickets/` files.
- Sessions use random tokens with eight-hour expiry.
- Tokens rotate on enable and are revoked on disable or app exit.
- Invalid, expired, and revoked tokens are rejected.
- Tokens are not written to logs.

## Dependencies

JK-003.
