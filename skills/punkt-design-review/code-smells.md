# Code Smells

Patterns to search for in the code. Each one usually signals a finding.

| Pattern | Why it's a problem |
| ------- | ------------------ |
| Hex or `rgb()` colours, `px` font sizes, off-scale margins in app styles | Not using Punkt tokens; breaks consistency and dark mode |
| `border-radius` or `box-shadow` on Punkt components; overrides of `.pkt-*` classes | Restyled components; breaks Oslo's visual identity and can break accessibility |
| `font-family` declarations other than Punkt's | Oslo Sans is required |
| `outline: none` or `outline: 0` | Removes the visible focus |
| `brand-purple-1000` or `#e0adff` anywhere; `border-states-focus` outside focus styles | Purple is reserved for the keyboard focus border, set through `border-states-focus` |
| `placeholder=` without a visible label | Placeholder used as the label |
| `disabled` on submit buttons; disabling until the form is valid | Users can't find out what's wrong |
| `checked` / `defaultChecked` on consent checkboxes | Breaks GDPR opt-in |
| `target="_blank"` without "(åpnes i ny fane)" in the link text | Users and screen readers aren't told |
| `text-transform: uppercase`; italic headings | Hurts readability |
| `onClick` on `div` or `span`; `tabindex` > 0 | Not keyboard accessible; unpredictable focus order |
| `<img>` without `alt` | Missing text alternative |
| A modal opened just to report an error; a modal opened on load (`useEffect` → `showModal`) | Goes against Punkt's modal and error guidance. An error that happens inside a modal belongs in an alert inside that modal, which is fine |
| "Klikk her", "Les mer", "OK", "Submit", "Tilbake" in forms | Vague labels |
| `justify-content: flex-end`, `float: right`, or `row-reverse` on button groups | Right-aligned or reordered buttons |
| `.pkt-txt-*` with sizes above 54 for headings | Above the design guideline cap |
| Deprecated classes and props, such as `.bg-*` and `.txt-*` | Will be removed in a future major version. Don't keep a list here: the component files in [punkt-components](../punkt-components/SKILL.md) mark deprecated props and classes, and [punkt-css](../punkt-css/SKILL.md) marks deprecated CSS |
| Standalone `gap-size-*` classes | Removed in Punkt 19, so they no longer do anything |
| Several `skin="primary"` buttons in one view | More than one primary action |
| Strong tag skins (`blue`, `green`, `red`, `yellow`, `beige`, `blue-dark`) used routinely | Tags should be `-light` by default; strong skins are for special cases |
| Missing `dataLabel` on `PktTableDataCell` | Unlabelled values on mobile |
| Toasts that auto-dismiss with important content | Hard for screen-reader users to read |
