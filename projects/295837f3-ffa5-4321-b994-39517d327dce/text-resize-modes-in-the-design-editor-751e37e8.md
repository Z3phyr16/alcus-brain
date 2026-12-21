---
id: 751e37e8-778c-484c-ade0-5fc6d6700e07
title: "Text resize modes in the Design editor"
tags: ["design", "text", "auto-layout"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1"
createdAt: 2026-12-21T08:49:59.583Z
updatedAt: 2026-12-21T08:49:59.583Z
---
Text shapes have optional textResize ('auto-width' default when missing, 'auto-height', 'fixed'). remeasureText respects it, resizeTextShape switches mode on handle drags (side handle: auto-width to auto-height; vertical/corner: fixed). Auto layout hug/fill sizing for text drives the mode. lib/design-agent.ts agent docs did not yet describe textResize as of 2026-12-21.
