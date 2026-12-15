---
id: e6966e1b-facc-4852-abaf-34a1f64c167c
title: "Chat sidebar groups and names"
tags: ["ui", "chat", "sidebar"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:13ff5147-88e0-414b-aa82-d9c5602dfcc6"
createdAt: 2026-12-15T13:47:26.168Z
updatedAt: 2026-12-15T13:47:26.168Z
---
ChatSidebar.tsx order: Team chat (people, TeamChatEntry) → Lead → Agents (Group chats = kind 'project' conversations without workItemId, then per-agent lists) → Teammates' agent chats (MirroredChatsSection, read-only). Headers use GroupHeader/CollapseToggle in components/chat/GroupHeader.tsx; Project memory and Brain sit in a pinned footer. Don't call agent group chats 'Team chats' in the UI: 'Team chat' means the people chat.
