---
id: 6995780a-0046-4bcb-8127-38f0e2c020e2
title: "Images go on a follow-up user message, not the tool message"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b5d11b3c-d45e-44f5-af4d-c507619334ce/local-vision"
createdAt: 2026-12-08T18:10:09.999Z
updatedAt: 2026-12-08T18:10:09.999Z
---
Local agent attaches images opened by read_file as a user message with imagePaths after the tool results (works in native and text mode); Ollama reads `images` on user messages. Messages store only paths; base64 is built per request in images.ts withImages.
