---
id: 580023e4-958c-4ce7-899e-65100aeca2ec
title: "Lead worker items get project references through the project-chat path"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/integration-qa"
createdAt: 2026-12-13T18:20:14.452Z
updatedAt: 2026-12-13T18:20:14.452Z
---
Work item chats are kind 'project' conversations, so tasks.ts passes projectRoot (main folder) to prepareSharedPrompt for them too; lead.ts needs no references code. Only kind 'lead' conversations skip it.
