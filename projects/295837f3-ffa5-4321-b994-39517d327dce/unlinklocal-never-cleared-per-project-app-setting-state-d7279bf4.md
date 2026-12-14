---
id: d7279bf4-c712-45d4-9f6a-526dc41461e6
title: "unlinkLocal never cleared per-project app_setting state"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/collab-qa"
createdAt: 2026-12-14T12:44:47.825Z
updatedAt: 2026-12-14T12:44:47.825Z
---
cloud.unlinkLocal only nulled project.cloudProjectId; cached access and collab.files/mirror/teamRead keys stayed. forgetLocalState() in cloud/index.ts now deletes them by exact key (inArray), used by unlinkLocal, unlinkCloud and deleteAccount.
