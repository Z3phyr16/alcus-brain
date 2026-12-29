---
id: f37dbf3c-f73a-4d76-bbe6-487a43fc5f16
title: "react-hooks/set-state-in-effect flags async load helpers"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f4b1573f-5929-45bd-85cd-4641ed9f65b0/ds-assets-ui"
createdAt: 2026-12-29T08:02:19.509Z
updatedAt: 2026-12-29T08:02:19.509Z
---
In this repo an effect that calls an async function (await then setState) is flagged by react-hooks/set-state-in-effect; the .then(...) promise-chain style of use-design.ts passes. Use that style for load-on-mount hooks.
