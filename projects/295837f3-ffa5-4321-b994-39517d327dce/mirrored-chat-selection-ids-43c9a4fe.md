---
id: 43c9a4fe-7564-4a8e-beea-8dc785cb364d
title: "Mirrored chat selection ids"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/collab-ui"
createdAt: 2026-12-14T12:36:39.378Z
updatedAt: 2026-12-14T12:36:39.378Z
---
The workspace's selected conversation id is a plain string, so a teammate's mirrored chat is selected as 'mirror-chat:<projectId>:<mirrorConversationId>'. This follows the existing 'team-chat:' pattern: ChatView dispatches on the prefix, and ChatSidebar's remembered-selection check skips both prefixes.
