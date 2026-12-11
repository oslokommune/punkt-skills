---
description: 'Finds the common form problems with severity and Punkt fixes'
tags: [punkt-design-review]
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Review this form in our Punkt React app:

```jsx
<form>
  <h2>Kontaktinfo</h2>
  <input placeholder="Fornavn*" />
  <input placeholder="E-post*" />
  <div style={{ display: 'flex', justifyContent: 'flex-end' }}>
    <PktButton skin="tertiary">Avbryt</PktButton>
    <PktButton skin="primary" disabled={!isValid}>OK</PktButton>
  </div>
  <style>{`button:focus { outline: none; }`}</style>
</form>
```
