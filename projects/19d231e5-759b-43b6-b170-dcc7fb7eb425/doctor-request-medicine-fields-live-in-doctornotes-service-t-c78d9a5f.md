---
id: c78d9a5f-5538-44dc-84f2-da49d2702bb1
title: "Doctor request medicine fields live in doctorNotes.service.ts"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/be-optional"
createdAt: 2026-12-11T14:43:39.427Z
updatedAt: 2026-12-11T14:43:39.427Z
---
Medicine request validation is medicineRequestFields (fieldSpec helpers id()/text() are optional, requiredId/requiredText are required) in modules/clinicOperation/doctorNotes/doctorNotes.service.ts. Cannula+Site are one column CannulaOrSiteInsertion; FlowRate+Device are one column FlowRateInfusionDevice.
