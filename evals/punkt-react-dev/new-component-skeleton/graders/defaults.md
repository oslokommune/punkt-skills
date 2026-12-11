---
type: llm
---

PASS if it uses forwardRef with displayName (because React 18 is supported) and takes default values from a shared-types constant (such as BADGE_DEFAULTS) instead of literals.
FAIL if it takes ref as a plain prop without forwardRef, or hard-codes defaults.
