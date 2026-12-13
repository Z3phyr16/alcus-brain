---
id: 40d985c2-d97a-4894-b551-b92cf79a75ef
title: "vitest has no '@/' alias"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-tools"
createdAt: 2026-12-13T18:15:11.500Z
updatedAt: 2026-12-13T18:15:11.500Z
---
Tests cannot import components that use '@/components/ui/*'; only logic and components without those imports (DiagramNodeView, DiagramEdgeView, svg-export) can be rendered with renderToStaticMarkup. tests/unit/diagram-render.test.ts is excluded from the node typecheck so it may import .tsx.
