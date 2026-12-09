---
id: 741f5bc4-32d9-4c57-931b-0f454668cb4d
title: "Local AI: tell the model attached images are already shown"
tags: ["local-ai", "vision", "attachments"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:d7c86785-cd8c-4138-a324-ae111942a28b"
createdAt: 2026-12-09T12:36:16.018Z
updatedAt: 2026-12-09T12:36:16.018Z
---
If the prompt says 'Read it with your file tools', small Ollama vision models call read_file on images that are already in the user message, and they drop the drive/AppData part of the absolute path ('attachments\<conv>\<msg>\x.png'). The local agent (agent.ts) adds a note saying the images are already included. tools.ts safePath falls back to the extra dirs for reads only, matching the end of the path or a unique file name. A read that fails with 'not found' lists the attached files with their absolute paths.
