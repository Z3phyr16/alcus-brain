---
id: 98b83637-b110-4b8e-a105-6ebcf945581f
title: "Small local models ignore Codex's shell context on Windows"
tags: ["local-ai", "codex", "windows", "powershell"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:60f4d874-686e-489b-8bc2-2ea8cbb5b092"
createdAt: 2026-12-08T15:43:34.316Z
updatedAt: 2026-12-08T15:43:34.316Z
---
Codex runs Local AI shell commands in Windows PowerShell 5.1. Small Ollama models (e.g. qwen3.5 9B) ignore Codex's own environment context and send cmd.exe syntax (`dir /s` → 'Cannot find path D:\s') or broken Format-Table hash literals. The Local runtime now adds LOCAL_WINDOWS_SHELL_NOTE (src/shared/ollama.ts) to the instructions on win32. If a model still uses the wrong shell, change that note, not the Codex arguments.
