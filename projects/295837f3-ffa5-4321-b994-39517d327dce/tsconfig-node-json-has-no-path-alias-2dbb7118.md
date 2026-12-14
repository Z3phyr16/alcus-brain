---
id: 2dbb7118-cbd9-4c33-ba16-124ab0a05dcb
title: "tsconfig.node.json has no '@' path alias"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/collab-ui"
createdAt: 2026-12-14T12:36:39.377Z
updatedAt: 2026-12-14T12:36:39.377Z
---
Renderer lib files listed in tsconfig.node.json (so unit tests can import them) must use relative imports such as './lead-view'. An '@/...' import passes the web typecheck but fails typecheck:node with TS2307.
