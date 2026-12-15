---
id: 1f00838a-8d6e-4826-9a4b-5a5f40756be5
title: "Composer resize/fullscreen is shared"
tags: ["ui", "composer"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:13ff5147-88e0-414b-aa82-d9c5602dfcc6"
createdAt: 2026-12-15T13:47:26.186Z
updatedAt: 2026-12-15T13:47:26.186Z
---
Resize handle, auto-grow, persisted height and fullscreen for chat boxes live in components/chat/useComposerShell.ts and composer-shell.tsx, used by both the agent Composer and the team chat TeamComposer (each has its own height storage key in lib/composer-height). Change composer chrome there, not in each composer.
