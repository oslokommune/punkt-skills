---
name: punkt-ux-writing
description: UX writing and plain language (klarspråk) for Oslo kommune services built with Punkt. Covers page titles, ingress, headings, labels, help text, button and link text, error, success, empty-state and loading messages, alt text, and date and number formats. Use when writing, reviewing or translating any user-facing text or microcopy in a Punkt project.
---

# Punkt UX Writing

Writing the words in Punkt-based services. All content in Oslo kommune's digital channels is written in **klarspråk**: necessary, prioritised, easy to read, easy to find and clearly presented. Follow the municipality's language profile and Språkrådet's rules. The default language is Norwegian Bokmål, and English translations use Oxford English. Source: [Slik skriver vi for nett](https://punkt.oslo.kommune.no/latest/god-praksis/slik-skriver-vi-for-nett/).

## Voice in brief

- Talk *to* the user ("du"), like a helpful, competent person, not like a system or an authority.
- Use active voice, everyday words and short sentences (aim for 20 words or fewer), with one idea per sentence.
- Leave out internal jargon, case-handling terms and abbreviations users don't know. Explain what a law means for the user instead of quoting it.
- Be direct but not cold, and friendly but not jokey. No humour in errors or serious situations.

## Which file to read

| Task | File |
| ---- | ---- |
| Page title, H1, ingress, headings, body text | [Page Text](page-text.md) |
| Labels, help text, buttons, tags, table headers, card titles | [Microcopy](microcopy.md) |
| Link text, external links, new tabs, files | [Links](links.md) |
| Errors, success, warnings, empty states, loading, confirmations, 404 | [Messages](messages.md) |
| Dates, times, amounts, phone numbers, alt text, translation | [Formats & Alt Text](formats-and-alt-text.md) |
| Override or translate Punkt's built-in component texts (`setPktStrings()`, `strings`) | [strings.md](../punkt-components/strings.md) in punkt-components |

## Self-check

1. Would a 12-year-old, or someone still learning Norwegian, understand it on the first read?
2. Does every heading, button and link make sense on its own?
3. Is any of it only meaningful to us (internal terms, process names)? Remove it.
4. Can it be shorter without losing meaning?
5. Does every error tell the user exactly what to do next?
