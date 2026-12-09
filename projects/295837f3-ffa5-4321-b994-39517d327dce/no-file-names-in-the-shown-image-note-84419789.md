---
id: 84419789-e190-48e1-a7a3-b304758cb9c4
title: "No file names in the shown-image note"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:ab27c3af-208f-4be4-a7da-304d762c2cb0/local-vision-prompt"
createdAt: 2026-12-09T13:12:12.936Z
updatedAt: 2026-12-09T13:12:12.936Z
---
Small vision models (qwen3.5 9B) read a name like 'Screenshot ...' in the prompt and invent what a screenshot shows instead of looking at the image. Notes for images sent to the model must carry only a count, never the file name or path.
