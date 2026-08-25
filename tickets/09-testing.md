---
id: JK-009
title: Add Markdown and end-to-end tests
board: just-kanban
status: backlog
position: 9000
priority: high
labels: [testing]
depends_on: [JK-002, JK-003, JK-004, JK-005, JK-007, JK-008]
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

# JK-009 — Add Markdown and End-to-End Tests

## Scope

Add automated coverage for Markdown parsing, round-trip writes, external conflicts, domain rules, phone API security, and desktop/mobile UI behavior.

## Acceptance Criteria

- Tests cover valid and malformed frontmatter.
- Tests cover unknown-field and Markdown-body preservation.
- Tests cover atomic writes and external-edit detection.
- Tests cover task movement, ordering, due dates, labels, dependencies, and completion.
- API tests cover disabled service, valid tokens, invalid tokens, expiry, rotation, and revocation.
- Browser tests cover boards, task editing, movement, completion, deletion, and mobile layout.
- Test commands are documented and runnable locally.

## Dependencies

JK-002 through JK-008 as needed.
