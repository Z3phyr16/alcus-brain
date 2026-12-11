---
id: 194668aa-5c07-4bfb-932b-8bb17faab12e
title: "oneOf helper skips null"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/redteam"
createdAt: 2026-12-11T14:49:09.069Z
updatedAt: 2026-12-11T14:49:09.069Z
---
The local oneOf() in patientAssessments.service.ts returns early for null/undefined, so array items need an explicit typeof string check first.
