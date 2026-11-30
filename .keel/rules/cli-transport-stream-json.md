---
id: "cli-transport-stream-json"
summary: "Talk to the CLI only via long-lived 'claude -p' stream-json over stdio; parse tolerantly"
severity: adr
paths:
  - "src-tauri/src/transport/**"
  - "src-tauri/src/session/**"
---

One long-lived child process per active session, NDJSON on stdin/stdout, stderr is logs only. Strongly type only the envelope (type, subtype, request_id, session_id) and pass everything else through as raw JSON; unknown message types must not be errors. Why: the control protocol has no stability guarantee and the CLI ships often, so a strict schema turns every CLI upgrade into an outage. Do not hardcode model names, slash commands or permission modes; take them from the initialize response (users may run the CLI behind a gateway with non-Anthropic model names). See docs/architecture.md section 3.
