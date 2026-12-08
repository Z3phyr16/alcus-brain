---
id: 08eed67c-2850-4106-887d-b685681a7bee
title: "Vision detection via /api/show capabilities"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b5d11b3c-d45e-44f5-af4d-c507619334ce/local-vision"
createdAt: 2026-12-08T18:10:10.001Z
updatedAt: 2026-12-08T18:10:10.001Z
---
POST /api/show {model} returns capabilities incl. 'vision' for vision models (e.g. lukey03/qwen3.5-9b-abliterated-vision). Treat any failure as no vision.
