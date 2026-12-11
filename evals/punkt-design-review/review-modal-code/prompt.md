---
description: 'Finds modal and link problems'
tags: [punkt-design-review]
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Review this code from our Punkt React app:

```jsx
useEffect(() => { modalRef.current.showModal() }, [])

<PktModal ref={modalRef} headingText="Feil" style={{ background: '#f8d7da' }}>
  <p>Lagringen feilet.</p>
</PktModal>

<a href="https://www.skatteetaten.no" target="_blank">Les mer</a>
```
