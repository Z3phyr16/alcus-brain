---
id: 6362455c-6d47-4daf-9597-9a301b00b424
title: "Client BMI fields were trusted"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/redteam"
createdAt: 2026-12-11T14:49:09.058Z
updatedAt: 2026-12-11T14:49:09.058Z
---
assessmentUpdateFields exposed BodyMassIndex/BmiClassification; create/update must delete them from parsed data before recomputing via bmiOf, otherwise a client can store inconsistent values.
