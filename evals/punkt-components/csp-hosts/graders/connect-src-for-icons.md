---
type: llm
---

PASS if the answer allows https://cdn.ikoner.oslo.kommune.no/ in connect-src (icons are fetched) and allows https://punkt-cdn.oslo.kommune.no/ for the directives Punkt needs (such as font-src, img-src, script-src, style-src, connect-src).
FAIL if it puts the icon host only in img-src, or names neither host.
