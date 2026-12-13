---
id: 887093b2-72e3-43cd-8eb6-e2b8beac5a83
title: "SVG-as-image export needs XHTML namespace on foreignObject content"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-tools"
createdAt: 2026-12-13T18:15:11.502Z
updatedAt: 2026-12-13T18:15:11.502Z
---
NodeText renders HTML in foreignObject. When the SVG string is rasterised via an Image data URL, the child <div> needs xmlns="http://www.w3.org/1999/xhtml", and var(--token)/color-mix must be resolved to plain colours (svg-export.ts does both).
