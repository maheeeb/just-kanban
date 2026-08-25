---
id: JK-010
title: Package Apple Silicon macOS app
board: just-kanban
status: backlog
position: 10000
priority: low
labels: [release]
depends_on: [JK-001, JK-009]
due: null
created_at: 2026-08-25T09:00:00Z
updated_at: 2026-08-25T09:00:00Z
---

# JK-010 — Package Apple Silicon macOS App

## Scope

Verify Apple Silicon packaging and document local distribution for the `.app` and optional `.dmg` artifacts.

## Acceptance Criteria

- The Apple Silicon `.app` builds and launches.
- The optional `.dmg` builds and contains the expected app.
- Build commands and output paths are documented.
- Local/ad-hoc signing and Gatekeeper behavior are documented.
- Signing and notarization remain deferred unless public distribution is requested.
- A final smoke checklist covers launch, Markdown persistence, offline use, and optional phone access.

## Dependencies

JK-001 and JK-009.
