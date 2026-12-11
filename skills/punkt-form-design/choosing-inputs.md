# Choosing Inputs

Sources: [17 tips for å lage et godt skjema](https://punkt.oslo.kommune.no/latest/god-praksis/skjemadesign/), and the [radiobuttons](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/radiobuttons/), [select](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/select/) and [combobox](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/combobox/) pages.

| Question type | Component | Notes |
| ------------- | --------- | ----- |
| Short free text (name, email, amount) | Text input | Correct `type` and `autocomplete` |
| Longer text | Textarea | Use a counter when there is a limit |
| One of 2–5 options | Radio group | Vertical by default. `layout="horizontal"` only for 2–3 short options that fit on one line. `hasTile` gives bigger targets. Always stacked on mobile |
| One of more than five options | Select | |
| Many options where users choose several, need to search or filter, or may type their own value | Combobox | Not for fewer than three options, and not when users must pick only from a fixed list (use Select) |
| Several options that can be combined | Checkbox group | Group label = the question; option labels say what each option means, not just "Ja"/"Nei" |
| One confirmation or consent | Single checkbox | **Never pre-checked**: GDPR requires opt-in |
| On/off setting that takes effect immediately | Switch | |
| Date / time | Datepicker / Timepicker | Users must also be able to type the value |
| Phone number | Phone input | Without JavaScript: text input with `type="tel"` and `autocomplete="tel"` |
| Files | File upload | State allowed types and max size in the help text |
| Search within the service | Search input | |

**Don't default to dropdowns.** With five or fewer options, show them all as radio buttons. Users see everything at once and choose faster.

A radio group needs at least two options, and should usually have a sensible default. For an "Annet" option, place a text field right after it inside the group, and show it only when "Annet" is selected.

## Making typing easy

- Use the correct `type` (`email`, `tel`, `number`) and `inputmode` so mobile users get the right keyboard.
- Use `autocomplete` values (`name`, `given-name`, `family-name`, `postal-code`, `street-address`, `email`, `tel`, `one-time-code`) so browsers can autofill.
- Set `autocomplete="off"` when asking about **someone other than the user**, such as a child or a partner.
- Accept reasonable variations: spaces in phone and account numbers, dots in fødselsnummer, a trailing space in emails, and several date formats.
- If you format input automatically, keep it visible and don't let it get in the way of typing.
- Use `prefix` for fixed characters (+47) and `suffix` for units (kr, m²).
