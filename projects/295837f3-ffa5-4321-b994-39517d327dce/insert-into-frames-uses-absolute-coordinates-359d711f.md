---
id: 359d711f-305b-4330-9262-b6e3620e626d
title: "Insert into frames uses absolute coordinates"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f4b1573f-5929-45bd-85cd-4641ed9f65b0/ds-assets-ui"
createdAt: 2026-12-29T08:02:19.531Z
updatedAt: 2026-12-29T08:02:19.531Z
---
Design shapes store absolute x/y even when parented, so inserting a component into a frame means parentId plus an absolute offset (like pasteShapes), then applyAutoLayout over the whole doc.
