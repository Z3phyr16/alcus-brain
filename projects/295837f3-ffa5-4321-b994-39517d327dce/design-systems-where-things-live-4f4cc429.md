---
id: 4f4cc429-870a-4930-85d4-ffe3f1f9f44e
title: "Design systems: where things live"
tags: ["design", "design-system"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f4b1573f-5929-45bd-85cd-4641ed9f65b0"
createdAt: 2026-12-29T08:06:42.179Z
updatedAt: 2026-12-29T08:06:42.179Z
---
App-wide library: design_system table (drizzle 0019), main/services/design-system-library.ts, schemas in src/shared/design-system-library.ts, built-in read-only 'ALCUS Starter' in src/shared/design-system-starter.ts. Project system: design/system/design-system.json via main/services/project-design-system.ts, IPC 'designSystem:*' and event 'designSystem:projectChanged'. UI: AssetsPanel.tsx, DesignSystemDialogs.tsx, shape-assets.ts (insert/remap ids, save selection), use-design-system.ts. Agent: design-agent.ts lists components and allows writes to design-system.json.
