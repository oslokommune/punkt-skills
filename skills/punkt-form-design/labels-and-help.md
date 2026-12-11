# Labels, Help Text & Marking

Sources: [17 tips for å lage et godt skjema](https://punkt.oslo.kommune.no/latest/god-praksis/skjemadesign/) and the [inputwrapper](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/inputwrapper/) page.

The Input Wrapper renders the label, help text, tags and error message for every Punkt field. Props are in [input-wrapper.md](../punkt-components/input-wrapper.md).

## Labels

- **Always visible, always above the field.** Labels on the left make forms harder to scan.
- 1–3 words, under 20 characters, in sentence case. No colon, and no all caps or all lowercase.
- Use the same term for the same thing throughout the service.
- **Never use placeholder text as a label or instruction.** Screen readers often skip it, and users may think the field is already filled in.
- Hide a label visually (`.pkt-sr-only`) only when the design really can't show it, for example inside a table. It must stay in the code.

## Help text

- First try a clearer label ("Fødselsnummer (11 siffer)") before adding help text.
- Help text adds what the label can't: the format, where to find the information, or why we ask. "Du finner kundenummeret øverst på fakturaen."
- Never repeat the label. Write complete, short, concrete sentences without jargon.
- It appears above the input, so it doesn't collide with error messages.
- Use the expandable help text (`helptextDropdown`) for optional extra detail or links. **Essential information must never be hidden** behind a click.

## Optional and required

- Pick **one** method for the whole service and never mix them.
  - Recommended: mark optional fields with `optionalTag`, which shows "Valgfritt".
  - Alternative: mark required fields with `requiredTag`, which shows "Må fylles ut".
- If every field is required, skip the marking and say so once above the form.
- **Never use asterisks.**
- Custom texts go through the strings API, not deprecated props: see [strings.md](../punkt-components/strings.md).

## Accessibility notes

- Every field needs an `id`, and the label must be linked to the field. Punkt does this when you pass `id` (and `forId` on Input Wrapper).
- Help text and errors are linked with `aria-describedby`. Punkt fields do this; custom fields inside Input Wrapper need `ariaDescribedby`.
- Radio and checkbox groups render a fieldset, and the group label becomes the legend. Screen readers then read the question together with each option.
