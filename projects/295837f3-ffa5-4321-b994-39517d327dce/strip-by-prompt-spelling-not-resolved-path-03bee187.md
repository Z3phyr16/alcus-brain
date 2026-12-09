---
id: 03bee187-e3f1-4be3-b035-422efa8954a5
title: "Strip by prompt spelling, not resolved path"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:ab27c3af-208f-4be4-a7da-304d762c2cb0/local-vision-prompt"
createdAt: 2026-12-09T13:05:08.619Z
updatedAt: 2026-12-09T13:05:08.619Z
---
attachImages resolves prompt paths via safeReadPath (fallbacks to extra dirs), so the resolved path can differ from the text in the prompt. stripShownImageLines must be given the prompt's own candidate paths (attachImages().listed), not the resolved ones.
