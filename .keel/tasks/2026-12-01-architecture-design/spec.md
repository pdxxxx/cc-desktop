# Architecture design: transport and session management

## Goal

- Decide how the desktop app talks to the Claude Code CLI and how it manages sessions, before any code is written.
- Full design: `docs/architecture.md`.

## Non-Goals

- Any implementation code or project scaffolding (explicitly deferred by the user).
- Calling the model API directly, managing auth, or bundling the CLI.

## Acceptance Criteria

- [x] `docs/architecture.md` covers transport (Core<->CLI, UI<->Core), session ownership, lifecycle, permissions, risks.
- [x] Protocol claims are marked verified / unverified against the real CLI (2.1.332).
- [ ] User confirms the open questions in `docs/architecture.md` section 10 (shell choice, platforms, windowing).
- [ ] M0 probe: verify `can_use_tool` response body, `set_permission_mode`, `set_model`.

## Decisions & Notes

- Tauri 2 + React/TS; Core spawns `claude -p` with bidirectional stream-json, one long-lived process per active session.
- CLI transcript files are the only source of truth for conversation content; the app stores UI metadata only.
- Verified by probing: `initialize`, `system/init`, `stream_event`, `can_use_tool`, `control_cancel_request`, `interrupt`, `result`.
- This machine routes the CLI through a third-party gateway with non-Anthropic model names, so model lists must come from `initialize`.
