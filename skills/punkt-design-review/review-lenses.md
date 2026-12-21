# Review Lenses

## A. Task and flow

- Is the purpose clear within five seconds (H1 + ingress)?
- Is there exactly one primary action?
- Does the user know what they need before starting, where they are, and what happens next?
- Are there unnecessary steps, fields, choices or content? Any dead ends?

## B. Content ([punkt-ux-writing](../punkt-ux-writing/SKILL.md))

- Plain language without jargon. Headings use the words users search for. Short paragraphs.
- Buttons start with a verb and say what happens. No "Klikk her", "Les mer" or "OK".
- Errors are specific and say how to fix the problem.
- Dates are written `dd.mm.åååå` and times `hh:mm`.

## C. Components ([choosing components](../punkt-ux-design/choosing-components.md))

- The right component for each job: button vs link, alert vs messagebox, radios vs select, modal vs page.
- Stock Punkt only: no restyled components or homemade look-alikes.
- Props are used as documented in [punkt-components](../punkt-components/SKILL.md), and no deprecated props or classes are used.
- Buttons are left-aligned, ordered primary → secondary → tertiary, with one primary, full width on mobile ([button placement](../punkt-ux-design/button-placement.md)).

## D. Visual ([visual design](../punkt-ux-design/visual-design.md))

- Only tokens: semantic colours, typography classes, the spacing scale and the grid.
- Clear hierarchy from size and weight, with no more than 3–4 text styles.
- Consistent rhythm, with bigger gaps between groups than within them. One left edge, and a sensible max-width.
- Restrained colour, with semantic colours only where they carry meaning. Sharp corners. Oslo Sans only.
- Dark mode works, if the service supports it.

## E. States ([UI states](../punkt-ux-design/ui-states.md))

Loading, empty, error, success, disabled or read-only, no access, long content and 404.

## F. Forms ([punkt-form-design checklist](../punkt-form-design/checklist.md))

Only relevant if the UI has a form.

## G. Accessibility ([Siste sjekk](../punkt-accessibility/checklists.md))

Run Punkt's pre-merge checklist.

## H. Responsive

- Run the [responsive checks](../punkt-ux-design/layout-and-page-patterns.md#responsive-checks): the widths, zoom levels and orientations listed there.
- Nothing is cut off, and stacking makes sense.
- Targets are at least 24 × 24px (WCAG 2.5.8), and 44 × 44px for primary actions on touch screens ([building-accessible-uis.md](../punkt-accessibility/building-accessible-uis.md)). Tables use `dataLabel`.
