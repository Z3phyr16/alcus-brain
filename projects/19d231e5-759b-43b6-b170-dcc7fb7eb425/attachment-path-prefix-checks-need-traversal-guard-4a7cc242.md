---
id: 4a7cc242-939d-40a5-9dd1-09211fb9bb77
title: "Attachment path prefix checks need traversal guard"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/redteam"
createdAt: 2026-12-11T14:49:09.070Z
updatedAt: 2026-12-11T14:49:09.070Z
---
IMAGING_UPLOADS startsWith check alone allowed '..'; use isImagingUploadPath (plain filename charset only). Upload filenames are prefix-timestamp-uuid.ext so the strict regex is safe.
