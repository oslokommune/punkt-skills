# Form Checklist

Use this before shipping a form, or when reviewing one. It extends the checklist at the end of [17 tips for å lage et godt skjema](https://punkt.oslo.kommune.no/latest/god-praksis/skjemadesign/). Each item is explained in the other files of this skill.

**Before the form**
- [ ] The intro says how long the form takes, how many steps it has, and what to have ready
- [ ] Eligibility is clear before the user starts

**Content**
- [ ] Every field is necessary, and nothing that can be derived or fetched is asked for
- [ ] Questions about gender and other sensitive data are justified and inclusive

**Layout**
- [ ] One column, about 500px wide, left-aligned
- [ ] Field widths match the expected input
- [ ] Logical groups with H2 headings; long forms split into steps
- [ ] One input size throughout

**Labels and help**
- [ ] Visible labels above fields: short, sentence case, no colons
- [ ] No placeholder used as a label or instruction
- [ ] Help text only where it adds something; essential info is never hidden in an expandable
- [ ] One marking method ("Valgfritt" recommended); no asterisks

**Inputs**
- [ ] The right control for each question (radios for 5 or fewer options, select or combobox for long lists)
- [ ] Correct `type`, `inputmode` and `autocomplete`; flexible formats accepted
- [ ] Consent checkboxes are not pre-checked

**Errors**
- [ ] Validation on blur or submit, never while typing for the first time
- [ ] Errors at the field, plus a summary above the submit button on submit; specific and fixable; input kept
- [ ] Submit button never disabled; no modals or dialogs used to show errors

**Actions**
- [ ] One primary button, left-aligned, labelled with a verb that names the result
- [ ] No "Forrige" on step 1; "Forrige steg" next to "Neste" later
- [ ] A receipt page that says what happens next

**Accessibility and responsive**
- [ ] Works by keyboard only
- [ ] Works at 200% zoom and on a 360px-wide screen
- [ ] Tested with VoiceOver
