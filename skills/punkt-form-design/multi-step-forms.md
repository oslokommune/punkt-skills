# Multi-step Forms & Receipts

## When to use steps

- Use steps when a form has distinct topics or is long. Give each step one topic.
- Show progress with a Stepper or a Progressbar. Which one, and the stepper's rules, are in [Choosing Components](../punkt-ux-design/choosing-components.md#progress-and-waiting).
- The current step's title is the page heading.

## Moving between steps

- Which buttons each step gets, and where they go, is in [Button Placement](../punkt-ux-design/button-placement.md#forms).
- Validate a step when the user clicks "Neste". Stay on the step and show the errors if anything is missing.
- After changing step, move focus to the step heading and scroll to the top.

## Summary step

- Before submitting, show every answer grouped by step, with an "Endre" link per group that leads back to that step and then returns to the summary.
- The final button names the action: "Send inn søknad" or "Send til godkjenning". Not "Ferdig" or "OK".

## Receipt

After a submission, show a dedicated page with:
- a success alert: "Søknaden er sendt"
- what happens next and when ("Du får svar på e-post innen 3 uker")
- a reference number
- how to get a copy, and where to follow the case
- who to contact with questions

Never end a flow on a blank page or just a toast.

## Saving and sessions

- Tell users up front if they can save and continue later.
- Autosave and session warnings: see [Protecting the user's work](../punkt-ux-design/ui-states.md#protecting-the-users-work).
