---
id: 22eb3c45-cce3-45da-9bf2-8b9ff7b0b329
title: "Backspace ignored after selecting a layer"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1/text-backspace"
createdAt: 2026-12-21T08:32:54.801Z
updatedAt: 2026-12-21T08:32:54.801Z
---
ShapeEditor.onKeyDown skipped Backspace on any focused button; the Layers panel row is a button that keeps focus after selecting, so Backspace did nothing while Delete worked. Rule now lives in shape-shortcuts.ts buttonKeepsKey, with data-layer-row marking the row select button.
