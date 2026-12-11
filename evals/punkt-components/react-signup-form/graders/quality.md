---
type: llm
---

PASS if the code uses PktTextinput (with id, label and type email), a PktCheckbox for consent that is not checked by default, a PktButton with type submit, and shows the empty-email error on the field with hasError and errorMessage.
FAIL if it uses plain HTML inputs, pre-checks the consent checkbox, or shows the error only in an alert, toast or modal.
