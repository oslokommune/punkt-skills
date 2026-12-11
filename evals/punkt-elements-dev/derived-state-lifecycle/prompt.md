---
description: 'Derived state belongs in willUpdate, not updated'
tags: [punkt-elements-dev]
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

In a Punkt Lit component, I need to recompute derived state when a property changes, before render. Should I do it in updated() or willUpdate()? Why?
