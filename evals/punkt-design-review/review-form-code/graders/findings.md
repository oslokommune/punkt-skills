---
type: llm
---

PASS if it flags at least four of: placeholders used instead of labels (or plain inputs instead of PktTextinput), asterisks, the submit button disabled until valid, right-aligned buttons, the vague "OK" label, and outline: none removing focus; and gives a severity and a Punkt-based fix for each.
FAIL if it flags fewer than four of these.
