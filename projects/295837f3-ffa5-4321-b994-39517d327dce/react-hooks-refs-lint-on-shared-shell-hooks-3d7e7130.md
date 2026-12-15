---
id: 3d7e7130-7074-4692-9c23-40fae5e139a4
title: "react-hooks/refs lint on shared shell hooks"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:13ff5147-88e0-414b-aa82-d9c5602dfcc6/team-chat-ui"
createdAt: 2026-12-15T13:45:59.185Z
updatedAt: 2026-12-15T13:45:59.185Z
---
Passing a hook's returned ref object to a child as a prop and reading .current-bearing members inline in render triggers react-hooks/refs; destructure the ref in the component and pass it as ref={...}. Also keep hooks and helper functions out of component files to avoid react-refresh/only-export-components warnings.
