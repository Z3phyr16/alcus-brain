---
id: 141485f9-783b-4b4d-b865-e0d2ca4cef12
title: "Renderer lib tests need tsconfig.node.json include"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f4b1573f-5929-45bd-85cd-4641ed9f65b0/designer-detect"
createdAt: 2026-12-21T09:08:58.485Z
updatedAt: 2026-12-21T09:08:58.485Z
---
Unit tests importing src/renderer/src/lib/*.ts fail tsc -p tsconfig.node.json (TS6307) unless the file is listed in tsconfig.node.json include.
