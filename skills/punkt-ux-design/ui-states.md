# UI States & Feedback

Sources: [Disabled states](https://punkt.oslo.kommune.no/latest/god-praksis/disabled-states/), and the [alert](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/alert/) and [loader](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/loader/) pages. The wording of each message is in [Messages](../punkt-ux-writing/messages.md).

Every action deserves feedback, and every screen has more states than the happy path. For each view, design and build: **loading, empty, partial, error, success, no access and too much content**.

## State matrix

| State | Pattern |
| ----- | ------- |
| Loading under 300ms | Show nothing extra |
| Loading over 300ms | Loader with `delay` ≈ 300; a skeleton for known layouts; `isLoading` on the button that triggered it |
| Loading over ~4s | Loader `message` saying what is loading: "Laster inn søknadene dine …" |
| Loading failed | Error alert where the content would be: what failed and what to do, with a "Prøv igjen" button. Keep the rest of the page usable |
| Empty, first use | Plain text explaining what will appear here, plus a primary call to action ("Start ny søknad") |
| Empty, no results | "Ingen treff", the likely reason, and a way to widen the search (clear filters) |
| Action succeeded | Success alert near where the user acted, or a receipt page after a submission |
| Action failed | Error alert. Never lose the user's input |
| Warning or consequences | Warning alert (time-sensitive, system problems) or red messagebox (static, important info) |
| Destructive action | Confirm in a modal: the question as title, the consequences, a red primary button named after the action ("Slett søknad") and a secondary "Avbryt". Or offer undo instead |
| No access | Explain why and who to contact. Don't hide everything silently |
| Not found | The 404 template (see [Layout & Page Patterns](layout-and-page-patterns.md)) |

## Alerts

Usage per skin is in [alert.md](../punkt-components/alert.md).

- **Inline:** close to a field or section; use a small size in forms.
- **Banner:** at the top of the content, with a title and date (for example a driftsmelding).
- **Toast:** brief status, such as autosave.

Rules:
- One message per alert. Show one alert at a time where possible, most important first, and as close as possible to what it concerns.
- Alerts not tied to a specific action should be closable.
- Disappearing toasts are hard for screen-reader users. Anything that must be read stays until the user dismisses it.
- Test toasts on mobile in portrait and landscape so they don't cover content.
- Use `ariaLive="assertive"` only for errors that block progress. The default is `polite`.

## Disabled states

Disabled controls have low contrast, rarely explain why, and can't receive focus, so keyboard and screen-reader users miss them. Prefer these alternatives:

| Situation | Instead of disabling |
| --------- | -------------------- |
| Form not complete | Keep the submit button enabled, validate on submit and show the errors |
| Option not relevant | Remove it, and explain why it's unavailable if that helps |
| Data that can't be changed | Show it as plain text (or `readonly`) with a note explaining why |

If you must disable something:
- explain visibly (not on hover) why, and what the user must do to enable it
- use more cues than colour
- consider `aria-disabled` with an explanation in `.pkt-sr-only`, so the element stays focusable

## Loading and live updates

- Loaders: put descriptive text in a `role="status"` / `aria-live="polite"` wrapper, set `aria-busy="true"` on the loading container while it loads, and remove the loader from the DOM when done.
- A full-screen loader must not trap focus or hide important controls.
- Announce important async updates (result counts, saved status) through `aria-live` without moving focus.

## Protecting the user's work

- Autosave long forms and say so: "Sist lagret 14:32".
- Warn before a session expires and offer a way to extend it.
- A link that could cost the user a login or unsaved work may open in a new tab. See [Links](../punkt-ux-writing/links.md#new-tabs).
