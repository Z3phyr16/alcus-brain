---
id: 8cf84c0c-2e0c-4347-91fb-bcca395519be
title: "Patching an agent from outside the editor must send all editor fields"
tags: ["agents", "ipc"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:8c960cc1-2452-40f1-9834-aefbf824fa16"
createdAt: 2026-12-17T13:23:13.806Z
updatedAt: 2026-12-17T13:23:13.806Z
---
agent:update replaces the agent with the given fields (agentUpdateSchema = agentFieldsSchema + id). Any code that patches an agent (e.g. DiagramAgentPanel's 'Allow diagram files') must send the same full set as AgentEditorScreen.toInput: name, description, roleKey, provider, providerOptions, instructions, model, permissionMode, allowedTools, disallowedTools and rules, or fields get reset.
