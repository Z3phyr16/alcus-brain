---
id: 74a17e53-ee9f-4dda-a683-50c53c2c7616
title: "mapShapes had no undo-merge key"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1/selection-colors"
createdAt: 2026-12-21T08:38:09.896Z
updatedAt: 2026-12-21T08:38:09.896Z
---
ShapeEditor.mapShapes (InspectorPanel onMap) recorded every call as a separate undo step; it now takes an optional key (merged via rec(..., `${key}:${tops}`)) so live colour drags collapse into one step. Close the popover with onDone (breakMerge) to end the run.
