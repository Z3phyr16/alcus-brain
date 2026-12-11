---
id: 2e2070c3-473d-4984-accd-1dabb749ce3c
title: "Server restricts PregnancyStatus"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/bmi-preg"
createdAt: 2026-12-11T14:43:23.386Z
updatedAt: 2026-12-11T14:43:23.386Z
---
cmis-server patientAssessments.service validates PregnancyStatus with oneOf(Not Applicable, Pregnant, Postpartum), so richer UI conditions must be mapped to these three or the backend list extended.
