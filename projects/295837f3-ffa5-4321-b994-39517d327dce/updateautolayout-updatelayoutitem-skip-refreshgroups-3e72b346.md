---
id: 3e72b346-4a75-4718-975b-7385f4d85732
title: "updateAutoLayout/updateLayoutItem skip refreshGroups"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1/autolayout-ui"
createdAt: 2026-12-21T08:39:27.118Z
updatedAt: 2026-12-21T08:39:27.118Z
---
They only call applyAutoLayout; wrap edits in shape-scene refreshGroups (as ShapeEditor.layoutEdit does) so group boxes follow the layout.
