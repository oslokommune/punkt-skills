# Button Placement & Hierarchy

Source: [Plassering, rekkefølge og språk i knapper](https://punkt.oslo.kommune.no/latest/god-praksis/plassering-av-knapper/). Button props are in [button.md](../punkt-components/button.md). The wording of button labels is in [Microcopy](../punkt-ux-writing/microcopy.md).

## Hierarchy

- **One primary button per view**, for the main action.
- **Secondary** for alternatives. **Tertiary** for actions that should not draw attention, such as "Avbryt".
- Show only the buttons the user needs right now. Fewer, clearer choices are easier to understand and safer to click.

## Order and alignment

- **Left-align buttons**, in content, forms, modals and popovers. Users with a reduced field of view or screen magnification find them more easily there.
- Order: **primary → secondary → tertiary**, left to right on desktop and top to bottom on mobile.
- Avoid right-aligned action bars. They make users read the less important options before reaching the primary one.
- Visual order must match DOM order and tab order. Never reorder buttons with CSS (`flex-direction: row-reverse`, `order`) or `tabindex` to put "Neste" first.

## Mobile

- Use `fullWidthOnMobile` for bigger touch targets.
- Stack buttons vertically; never put many in a row.
- In a stack, the primary button goes on top. For example, "Neste" above "Forrige steg".

## Forms

- **Single-page form:** "Send inn …" is usually the only primary action.
- **First step of a multi-step form:** only "Neste". Leave "Forrige" out; don't disable it.
- **Later steps:** "Neste" (primary) and "Forrige steg" (secondary) next to each other.
- Keep "Lagre og fortsett senere" and "Slett skjemaet" apart from Neste/Forrige, for example as tertiary buttons below them. Ask for confirmation before deleting.
- **Final step:** a primary button that names the action, such as "Send inn søknad" or "Send til godkjenning".

## Modals and popovers

- Same placement and order as everywhere else. Buttons go at the bottom of a modal.
- The close button (X) sits top right and does the same as Esc and clicking outside.
- When a question forces a choice, make the least destructive option the fallback.

## Desktop reading-direction exception

Some teams put "Neste" to the right of "Forrige" on large screens. Punkt says there is no evidence yet that this helps. If you do it anyway:
- apply it only on large screens, never where buttons stack
- keep DOM order equal to visual order, for example by rendering a separate, hidden variant per breakpoint that is also removed from screen readers
