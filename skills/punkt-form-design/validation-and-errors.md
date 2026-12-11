# Validation & Error Messages

Sources: [Slik lager du gode feilmeldinger](https://punkt.oslo.kommune.no/latest/god-praksis/gode-feilmeldinger/) and the [Skjema](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/maler/skjema-mal/) template.

The mechanics (native constraints, `setCustomValidity()`, `hasError` and `errorMessage`) are covered in [Forms](../punkt-components/forms.md#custom-validation) in punkt-components. This file covers when and how to show errors.

## Prevent errors first

- Tell users everything relevant before they start (see [Structure & Layout](structure-and-layout.md)).
- Let users change answers, go back, pause and cancel.
- Accept several formats and tolerate small issues, such as extra spaces.

## Timing

- Validate **when the user leaves a field** (blur), or when they submit or move to the next step.
- Never show an error while the user is typing in a field for the first time, and never on page load.
- **Remove the error as soon as the field is fixed.** Re-validate on input once an error is showing.

## Placement

- Put the error **directly at the field** with `hasError` and `errorMessage`. Punkt shows a red border, an icon and the text together, so the error never relies on colour alone.
- For forms with several fields, also show an **error summary above the submit button** when the user submits, as the Skjema template does:
  - an error alert titled "Vi mangler informasjon fra deg"
  - one line per problem, ideally a link that moves focus to its field
  - move focus to the summary when it appears
- The summary never replaces the message at the field. Don't list errors only at the top of the page.
- **Never use a modal or dialog to show errors.** When something goes wrong inside a modal, show it with an alert inside the modal.
- **Keep everything the user typed.** Never clear the form.
- **Keep the submit button enabled.** Let users submit, then show what's missing.

## Wording

How to phrase error messages, with good and bad examples, is in [Messages](../punkt-ux-writing/messages.md#errors).

## Accessibility

- Error text is in the DOM next to the field and linked with `aria-describedby`.
- It is announced through a live region that exists from page load. Punkt fields handle this.
- After a failed submit, move focus to the error summary, or to the first field with an error if there is no summary.
