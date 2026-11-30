---
id: "transcript-read-only"
summary: "CLI transcript jsonl is the only source of conversation content: read-only, never copied"
severity: invariant
paths:
  - "src-tauri/src/transcript/**"
  - "src-tauri/src/store/**"
---

Conversation content lives in ~/.claude/projects/<encoded-cwd>/<session-id>.jsonl, owned by the CLI. The app stores UI metadata only, keyed by session_id. Why: a second copy drifts from what 'claude --resume' sees, and writing the file corrupts sessions. The format is internal: most rows are not messages (queue-operation, attachment, api-request, cost-state, ...), so keep only user/assistant rows and skip rows that fail to parse. Take the project path from a row's cwd field; the directory name encoding is lossy and cannot be decoded. See docs/architecture.md section 4.
