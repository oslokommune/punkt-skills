---
name: punkt-form-design
description: Form UX for Oslo kommune services built with Punkt. Covers form structure, labels, help text, optional/required marking, field widths, choosing input types, validation timing, error messages and summaries, multi-step flows and receipts. Use when designing, building or reviewing any form, søknad, skjema, wizard, sign-up, settings page or validation logic.
---

# Punkt Form Design

Designing forms that users can finish in Oslo kommune services built with Punkt: structure, labels, input choice, validation, errors, multi-step flows and receipts. Field props and validation APIs are in [punkt-components](../punkt-components/SKILL.md). The wording of labels, buttons and messages is in [punkt-ux-writing](../punkt-ux-writing/SKILL.md).

## Core rules

1. Before the first field, say what the user needs, how long it takes and who can apply, in a "Før du starter" messagebox.
2. Ask only what you need. One column, about 500px wide, labels above the fields.
3. Mark optional fields with "Valgfritt" (`optionalTag`). One marking method per service, never asterisks.
4. Never use placeholder text as a label or an instruction.
5. Radios for 2–5 options, select for more than five. Consent checkboxes are never pre-checked.
6. Validate on blur or submit, never while the user first types. Show each error at its field, plus a summary above the submit button on submit. Keep the submit button enabled and keep what the user typed.
7. Never use a modal to show errors.
8. Multi-step forms: no "Forrige" on step 1, "Forrige steg" rather than "Tilbake", and a receipt page that says what happens next.

## Which file to read

| Task | File |
| ---- | ---- |
| Lay out a form, write the intro, decide what to ask | [Structure & Layout](structure-and-layout.md) |
| Labels, help text, optional and required marking | [Labels, Help Text & Marking](labels-and-help.md) |
| Pick the input for a question | [Choosing Inputs](choosing-inputs.md) |
| When and where to show errors, the error summary | [Validation & Error Messages](validation-and-errors.md) |
| Steps, summary page, receipt, saving and sessions | [Multi-step Forms & Receipts](multi-step-forms.md) |
| Check a form before shipping, or in a review | [Checklist](checklist.md) |
