---
id: ae0a756a-0c94-4e2c-bc19-af3b4361993d
title: "ALCUS app menu: Electron default menu accelerators"
tags: ["electron", "menu", "shortcuts"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:a7fa4f26-b45a-461a-a8df-4d503a88da79"
createdAt: 2026-12-14T05:40:24.235Z
updatedAt: 2026-12-14T05:40:24.235Z
---
ALCUS had no Menu.setApplicationMenu, so Electron's default menu (hidden by autoHideMenuBar) kept Ctrl+W = close window and Ctrl+R/F5 = reload (reload kills all terminals via did-start-navigation). installApplicationMenu() in src/main/index.ts now sets a custom menu: Edit roles, View (zoom, fullscreen, devtools only unpackaged), macOS app menu. Never add close/reload/forceReload roles back.
