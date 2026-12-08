---
id: 574208da-18e5-422d-b57a-81542a886cdb
title: "Local AI runs on the built-in agent, not Codex (since 1.23.0)"
tags: ["local-ai", "ollama", "architecture"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b7d15623-c87b-4f66-bd05-d4278cf8ad8a"
createdAt: 2026-12-08T16:30:11.776Z
updatedAt: 2026-12-08T16:30:11.776Z
---
Local AI spawns out/main/local-agent.js (src/main/services/local-agent/main.ts, an extra electron-vite main input) with Electron's node and ELECTRON_RUN_AS_NODE=1, which baseCliEnv strips, so local.ts adds it back. The agent prints Codex `exec --json` lines, so parseCodexLine, stored-run replay and stop are unchanged. Sessions are saved in userData/local-agent-sessions. Access levels: read-only (plan mode), workspace-write (allow-listed commands only; brackets, braces, redirection and iex are refused) and full. To change model behaviour, edit agent.ts or tools.ts; Codex arguments no longer apply to Local AI.
