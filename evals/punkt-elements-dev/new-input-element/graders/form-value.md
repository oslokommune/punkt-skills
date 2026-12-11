---
type: llm
---

PASS if it extends PktInputElement, registers with customElement('pkt-colorpicker') inside try/catch with a console.warn, and passes value changes through the base class (valueChanged) instead of calling internals.setFormValue directly.
FAIL if it calls this.internals.setFormValue or setValidity directly, or extends LitElement.
