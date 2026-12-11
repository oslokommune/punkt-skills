---
name: punkt-design-review
description: Structured UX, visual, content and accessibility review of a page, component, pull request, screenshot or prototype against Punkt (Oslo kommune) guidelines, producing prioritised, actionable findings. Use when asked to review, audit, critique, QA or check a UI, or before shipping a new screen in a Punkt project.
---

# Punkt Design Review

Reviewing a UI like an experienced Oslo kommune service designer: the user's task first, then clarity, then consistency with Punkt, then polish. Every finding names the element, the problem, why it matters to users, and a fix that follows Punkt.

This skill orchestrates the others. Use them for depth:
- **punkt-ux-design**: principles, visual design, components, states, tables
- **punkt-form-design**: forms
- **punkt-ux-writing**: text
- **punkt-accessibility**: UU checklists and testing
- **punkt-css** / **punkt-components**: correct classes, tokens and props

## Process

Copy this checklist into your response and tick it off:

```
Review progress:
- [ ] 1. Context gathered
- [ ] 2. Rendered at the review widths, light and dark mode
- [ ] 3. Task walked with the mouse, then the keyboard only
- [ ] 4. Relevant lenses checked
- [ ] 5. axe run and code searched for code smells
- [ ] 6. Report written
- [ ] 7. If fixing: fixes made and affected checks run again
```

1. **Gather context.** What is the page for, who uses it (residents, employees, case handlers), and what is the main task? Note the Punkt version and whether React, Elements or plain CSS is used.
2. **See it rendered** if possible, at the widths in [lens H](review-lenses.md#h-responsive), in light mode and in dark mode if supported. Use screenshots from a browser or Playwright.
3. **Walk the task.** Complete it as a first-time user, then with the keyboard only.
4. **Check the lenses that apply.** See [Review Lenses](review-lenses.md). Skip what doesn't fit (a page without forms skips lens F) and say what you skipped.
5. **Run tools when you can.** Run axe on the rendered page with `@axe-core/playwright`, or `npx @axe-core/cli <url>` when Playwright isn't set up. Search the code for the [code smells](code-smells.md).
6. **Report** using the [Report Template](report-template.md). Mark anything you couldn't check as not verified.
7. **Fix only when asked.** Otherwise propose code changes for the most important findings. After fixing, run the affected lenses, axe and Punkt's *Sjekk igjen* checklist ([checklists.md](../punkt-accessibility/checklists.md)) again, and repeat until no critical or high findings remain.

## Which file to read

| Task | File |
| ---- | ---- |
| What to look for, lens by lens | [Review Lenses](review-lenses.md) |
| Patterns to search for in code | [Code Smells](code-smells.md) |
| Severity levels and the report format | [Report Template](report-template.md) |
