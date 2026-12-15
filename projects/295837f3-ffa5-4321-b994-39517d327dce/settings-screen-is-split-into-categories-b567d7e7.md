---
id: b567d7e7-0b05-49ec-b74c-5fea73981e40
title: "Settings screen is split into categories"
tags: ["settings", "ui", "navigation"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f0a7d57f-cbf3-4d27-a704-4a79fae042bc"
createdAt: 2026-12-15T12:00:24.056Z
updatedAt: 2026-12-15T12:00:24.056Z
---
SettingsScreen is a two-pane layout: SettingsNav plus one category at a time. The sections live in src/renderer/src/components/settings/*Section.tsx, and the category map, persistence and deep-link mapping are in src/renderer/src/lib/settings-nav.ts. A new setting with a deep-link id (setting-*) must be added to the id→category switch there, or links open the wrong category.
