---
id: 7ba30950-6ef7-4ea5-b3f6-252b0bf28adb
title: "React compiler lint blocks ref-touching callbacks passed through render helpers"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:065efee5-8982-4979-8ce1-4b1ee2d9a366/account-ui"
createdAt: 2026-12-14T06:52:28.600Z
updatedAt: 2026-12-14T06:52:28.600Z
---
eslint react-hooks/refs flags calling a render-helper function like resendButton(resend) when resend uses a ref; use a module-level component with an onClick prop instead. Also react-hooks/set-state-in-effect forbids setState in effects: derive state (e.g. username availability) from inputs plus an async result keyed by the checked value.
