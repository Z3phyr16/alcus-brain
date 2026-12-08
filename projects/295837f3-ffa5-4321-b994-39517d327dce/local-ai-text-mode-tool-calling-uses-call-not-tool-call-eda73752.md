---
id: eda73752-c0b6-44f7-892a-13f34b969274
title: "Local AI text-mode tool calling uses <call>, not <tool_call>"
tags: ["local-ai", "ollama", "tool-calling"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:ae640182-7572-42ee-bca3-e16b19fab51c"
createdAt: 2026-12-08T17:13:16.816Z
updatedAt: 2026-12-08T17:13:16.816Z
---
Some Ollama models (e.g. lukey03 qwen3.5 9B abliterated) write tool calls Ollama's native parser can't read. When a tool call can't be read or arrives with empty required arguments, the built-in agent (local-agent/agent.ts) switches to text mode: no `tools` param, tools described in the prompt (text-tools.ts), calls written as <call>{json}</call> and parsed leniently by ALCUS. The per-model choice is saved in <sessions-dir>/models.json and in the session. Ollama's Qwen parser still intercepts <tool_call>/<function=…> in plain replies (XML error or bare 'EOF'), so text mode classifies those as 'toolcall' and nudges and retries up to 3 times, then ends gracefully.
