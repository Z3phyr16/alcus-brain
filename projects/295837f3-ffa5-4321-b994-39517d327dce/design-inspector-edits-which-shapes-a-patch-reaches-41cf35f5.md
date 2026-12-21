---
id: 41cf35f5-ff6e-428d-8b15-562c43bca42d
title: "Design inspector edits: which shapes a patch reaches"
tags: ["design", "inspector", "selection"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1"
createdAt: 2026-12-21T08:49:59.582Z
updatedAt: 2026-12-21T08:49:59.582Z
---
ShapeEditor.patchSelection applies non-DIRECT_KEYS patches (fills, strokes, text keys) to paintTargets(doc, ids) from shape-scene.ts: a shape is its own target, groups expand to members through nested groups but stop at frames. leafIds (expands into frame children) is still used by mapShapes scope 'deep' (styles, variables, Selection colors). Using leafIds for paint edits made a frame's fill repaint its text.
