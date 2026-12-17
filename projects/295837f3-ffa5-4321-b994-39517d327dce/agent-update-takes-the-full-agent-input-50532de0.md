---
id: 50532de0-605c-4982-a2ad-f9fd066f1154
title: "agent:update takes the full agent input"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:8c960cc1-2452-40f1-9834-aefbf824fa16/analyst-can-diagram"
createdAt: 2026-12-17T13:21:02.646Z
updatedAt: 2026-12-17T13:21:02.646Z
---
useAgents.update (agent:update) needs name, description, roleKey, provider, providerOptions, model, tools, instructions and the rules list (with ids), so a partial patch must be merged onto the whole agent like AgentEditorScreen's toInput does.
