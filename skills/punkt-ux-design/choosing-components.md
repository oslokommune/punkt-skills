# Choosing Components

Source: the component pages under [Komponenter og maler](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/).

Rule zero: **if Punkt has a component for it, use it unmodified.** This file compares components that are easy to mix up. For props and per-component guidance, read the component file in [punkt-components](../punkt-components/SKILL.md).

## Action or navigation?

| Need | Use |
| ---- | --- |
| Do something on this page (send, save, delete, upload, open a modal) | Button ([button.md](../punkt-components/button.md)) |
| Go to another page or section, an external site or a file | Link ([link.md](../punkt-components/link.md)) |
| Go back one step or one level | Backlink |
| Show where the user is in a hierarchy | Breadcrumbs |
| A few equal entry points to pages or services | LinkCard |
| Rich grouped content (image, meta, tags), optionally clickable | Card |
| Switch between views of the same content | Tabs |
| Page through a long list | Pagination, below the list |

Exception: when a page has a single primary next step that happens to navigate, a button is fine.

## Message or context?

| Need | Use |
| ---- | --- |
| Status, a result or a problem the user must notice (sent, saved, failed, deadline) | Alert: `info`, `success`, `warning`, `error` |
| Supporting info, tips, "before you start", context that needs no action | Messagebox: `gray` (default), `blue` (help), `beige` (neutral), `red` (important consequences), `green` (positive) |
| Visual grouping only | Card, not a messagebox |
| Short label, category or status on an item; removable filter chips | Tag (text + optional icon on the left) |
| Lots of related information users may skip | Accordion. One topic per row, short content |

- How to place and phrase alerts: [UI States & Feedback](ui-states.md#alerts).
- Keep messageboxes few, and don't stack them. Never give them `role="status"` or `aria-live`.

## Card or link card?

- **LinkCard:** the whole element is one link, with a title and a short description.
- **Card:** flexible content (image, meta, tags), with or without `clickCardLink`. Never put buttons or links inside a clickable card. Keep one action per area.
- **Neither:** a single item that needs no grouping, or data that fits a table.

## Modal, drawer or page?

Use a **modal** only to:
- confirm a critical or irreversible action
- show a little extra information without leaving the page
- collect a short input that is needed right now

Use a **page** for long content, multi-step flows, big forms or lots of interaction, especially on mobile. Use the **drawer** variant for side panels such as filters or detail views in admin tools.

Every modal is opened by the user, never automatically, and never just to report an error. It needs a visible close button and must close with Esc. When something goes wrong inside a modal, show it with an alert inside the modal, and never recolour the modal to signal severity. Details: [modal.md](../punkt-components/modal.md).

## Progress and waiting

| Need | Use |
| ---- | --- |
| Multi-step process with 3–8 named steps | Stepper ([stepper.md](../punkt-components/stepper.md)). Never the only way to navigate; vertical on narrow screens; short, descriptive step titles |
| Short process, or progress without clickable navigation | Progressbar ([progressbar.md](../punkt-components/progressbar.md)) |
| Waiting for content | Loader: `shapes` (the Oslo loader) for whole pages and large sections; the spinner (`rainbow`, the default, or `blue`) for small areas and inside components. When to show it: [UI States](ui-states.md#state-matrix) |
| Action in progress on a button | `isLoading` on the button |

## Choice inputs

Which input fits which question (radios, select, combobox, checkboxes, switch) is in [Choosing Inputs](../punkt-form-design/choosing-inputs.md).

## Composition tips

- Keep one skin per group of similar components.
- Use the same heading level for cards at the same level.
- Use the same icon for the same concept everywhere.
- Don't use every feature of a component at once. The header, for example, gets cluttered fast.
