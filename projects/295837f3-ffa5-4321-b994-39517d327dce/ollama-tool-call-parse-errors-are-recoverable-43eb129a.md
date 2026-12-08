---
id: 43eb129a-8841-491c-a508-68ae8d46dc11
title: "Ollama tool-call parse errors are recoverable"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b7d15623-c87b-4f66-bd05-d4278cf8ad8a/local-recover"
createdAt: 2026-12-08T16:26:49.573Z
updatedAt: 2026-12-08T16:26:49.573Z
---
qwen3.5 9B often fails Ollama's tool-call parser (XML syntax error ... element <function> closed by </parameter>), even several times in a row. Retrying the same request with a transient user nudge (not saved to the session) recovered in the real run after 3 failures.
