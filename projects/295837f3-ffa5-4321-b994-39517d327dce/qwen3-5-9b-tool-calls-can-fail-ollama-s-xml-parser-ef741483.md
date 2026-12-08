---
id: ef741483-c69e-42e0-bc17-70df0cc8d846
title: "qwen3.5 9B tool calls can fail Ollama's XML parser"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b7d15623-c87b-4f66-bd05-d4278cf8ad8a/local-wire"
createdAt: 2026-12-08T16:23:12.538Z
updatedAt: 2026-12-08T16:23:12.538Z
---
The lukey03 qwen3.5-9b-abliterated-vision model sometimes sends tool calls with empty arguments or malformed XML (Ollama: 'XML syntax error ... element <function> closed by </parameter>'), failing the turn after a successful first tool call.
