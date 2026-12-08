---
id: d48aa753-982d-460b-8273-c0c19329a51d
title: "Ollama qwen3.5 parser breaks on <tool_call> in plain-text replies"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:ae640182-7572-42ee-bca3-e16b19fab51c/local-textmode"
createdAt: 2026-12-08T17:07:04.151Z
updatedAt: 2026-12-08T17:07:04.151Z
---
For lukey03/qwen3.5-9b-abliterated-vision, a reply containing <tool_call> makes /api/chat return 500 {"error":"EOF"} even when no `tools` param is sent, because Ollama's built-in Qwen parser intercepts the tag. Text-mode tool prompts must use another tag (<call>…</call> or a ```tool fence), which pass through as plain content.
