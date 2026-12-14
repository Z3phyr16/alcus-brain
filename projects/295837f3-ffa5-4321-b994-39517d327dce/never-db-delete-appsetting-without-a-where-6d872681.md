---
id: 6d872681-ad3f-4287-acb8-05ae257aaab5
title: "Never db.delete(appSetting) without a where"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/cloud-service"
createdAt: 2026-12-14T09:14:12.515Z
updatedAt: 2026-12-14T09:14:12.515Z
---
app_setting holds every app setting; per-feature cache keys (cloud.access.<id>) must be removed with like(key, prefix%) only.
