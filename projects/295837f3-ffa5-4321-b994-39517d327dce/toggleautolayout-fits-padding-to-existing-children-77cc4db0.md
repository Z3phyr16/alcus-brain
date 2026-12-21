---
id: 77cc4db0-dff6-4a69-999a-d5f9c1d91e0f
title: "toggleAutoLayout fits padding to existing children"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1/autolayout-ui"
createdAt: 2026-12-21T08:39:27.099Z
updatedAt: 2026-12-21T08:39:27.099Z
---
Adding auto layout to a frame infers padding from where children already sit (right/bottom padding can be huge), so fill/hug tests must reset padding first.
