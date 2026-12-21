---
name: punkt-accessibility
description: Universal design (universell utforming, UU) for Oslo kommune solutions built with Punkt. Covers WCAG 2.1 AA and Webdirektivet requirements, what Punkt guarantees and what teams own, semantics, keyboard and focus, screen readers, contrast, zoom, touch targets, testing tools, and Punkt's UU checklists. Use when building, reviewing or testing a UI for accessibility, fixing a11y bugs, or preparing a tilgjengelighetserklæring.
---

# Punkt Accessibility

Universal design (UU) for Oslo kommune solutions built with Punkt. Oslo kommune must follow **Webdirektivet (WAD)**, which means WCAG 2.1 AA, and every solution must publish an **accessibility statement (tilgjengelighetserklæring)**.

## Core rules

1. Punkt components are built and documented against WCAG 2.1, with known issues registered per component. Punkt guarantees them only when they are used as designed.
2. Each team owns the rest: structure, content, flows, custom code, and its own accessibility statement.
3. Targets are at least 24 × 24 CSS px (WCAG 2.2 SC 2.5.8, AA), and 44 × 44 where you can (SC 2.5.5, AAA). Every Punkt button size passes 2.5.8.
4. Keep Punkt's focus styles. The skip link (`.pkt-skiplink`) is the first focusable element.
5. Automated tools find only about 30% of issues. Combine automated checks, keyboard testing, a screen reader and user testing.
6. When asked to verify accessibility, run the relevant checklist and report each item as ✅ pass, ❌ fail or ⚠️ not verified, with evidence: a tool result, the code location, or the manual step performed. Check only the items that apply (a page without forms skips the form items), and never mark as passing what you couldn't check.

## Which file to read

| Task | File |
| ---- | ---- |
| Build or fix a UI: semantics, keyboard, focus, contrast, forms, modals, dynamic content | [Building Accessible UIs](building-accessible-uis.md) |
| Choose tools and test: automated, keyboard, screen reader, zoom, users | [Testing](testing.md) |
| Verify before design sign-off, before merging, or after a fix | [UU Checklists](checklists.md): *Tidlig sjekk*, *Siste sjekk* and *Sjekk igjen* |
| CSS helpers (`.pkt-sr-only`, `.pkt-skiplink`, visibility classes) | [visibility-and-accessibility.md](../punkt-css/visibility-and-accessibility.md) in punkt-css |
| Keyboard and ARIA behaviour of one component | The component's file in [punkt-components](../punkt-components/SKILL.md) |

Support: #punkt on Slack, punkt@dig.oslo.kommune.no. Docs: https://punkt.oslo.kommune.no/latest/universell-utforming/punkt-og-uu/
