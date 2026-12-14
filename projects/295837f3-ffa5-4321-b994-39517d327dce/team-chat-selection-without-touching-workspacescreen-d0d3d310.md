---
id: d0d3d310-3705-499f-a394-e09dc3c86a43
title: "Team chat selection without touching WorkspaceScreen"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/team-ui"
createdAt: 2026-12-14T12:16:32.184Z
updatedAt: 2026-12-14T12:16:32.184Z
---
WorkspaceScreen stores only a conversation id, so the Team item is selected with the id 'team-chat:<projectId>' (helpers in lib/team-chat.ts). ChatView wraps ConversationView and renders TeamChatPane for that id. Code that validates remembered conversation ids must skip it.
