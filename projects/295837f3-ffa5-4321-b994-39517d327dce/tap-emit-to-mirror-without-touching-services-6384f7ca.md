---
id: 6384f7ca-8227-4a60-b064-389ec25bcee6
title: "Tap emit to mirror without touching services"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/mirroring"
createdAt: 2026-12-14T12:28:21.916Z
updatedAt: 2026-12-14T12:28:21.916Z
---
Chat, Lead and task services all receive the same main-process emit(). index.ts wraps it so mirrorRef.current.onEvent(channel, payload) sees chat:message and lead:update; only rename/delete/reset of conversations emit nothing and need the withMirror wrapper.
