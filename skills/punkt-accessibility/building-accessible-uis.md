# Building Accessible UIs

Sources: [Sjekklister for UU](https://punkt.oslo.kommune.no/latest/god-praksis/sjekkliste-uu/) and [Universell utforming i Punkt](https://punkt.oslo.kommune.no/latest/universell-utforming/punkt-og-uu/). This file splits the work between Punkt and your team. The full list of requirements is Punkt's *Tidlig sjekk* in [UU Checklists](checklists.md).

## What Punkt handles

Only when the components are used as documented:

- **Labels:** every Punkt field links its label when you give it an `id`. Radio and checkbox groups render a fieldset with the group label as the legend.
- **Help text and errors:** linked to the field with `aria-describedby`, and errors announced through a live region that exists from page load. Custom fields inside Input Wrapper need `ariaDescribedby`.
- **Focus:** visible focus styles on every Punkt control.
- **Modal:** focus moves in, stays trapped and returns to the trigger; Esc closes it; the background is inert. This works whether you use the `open` prop or call `showModal()`.
- **Responsive tables:** the stacked mobile view, provided every data cell has a `dataLabel`.

## What your team must do

- **Page structure:** landmarks (`header`, `nav`, `main`, `footer`), one `h1`, headings in order, `lang` on `<html>` and on parts in another language. The skip link (`.pkt-skiplink`) is the first focusable element and points to `<main id="…">`.
- **Custom components:** semantic HTML first, `<button>` or `<a>` rather than click handlers on `div`. Widgets Punkt doesn't have follow the WAI-ARIA Authoring Practices and expose name, role, value and state (`aria-expanded`, `aria-pressed`, `aria-selected`, `aria-sort`).
- **Focus management:** move focus after navigation, step changes, closing your own dialogs, and failed submits (to the error summary). Never `tabindex` > 0 or CSS reordering. Never remove Punkt's focus style.
- **Contrast and colour:** check anything you style yourself against AA (4.5:1 text, 3:1 large text, UI parts and focus indicators). Never rely on colour alone. Put text over images on a solid surface.
- **Zoom and size:** content reflows at 320 CSS px and works at 200% zoom (Punkt targets 400%). Targets are at least 24 × 24 CSS px, or spaced so that a 24px circle centred on each touches no other target (WCAG 2.2 SC 2.5.8, AA). The exceptions are links inside running text, a control that also exists elsewhere on the page at full size, controls the browser draws, and a size that is essential. Aim for 44 × 44 (SC 2.5.5, AAA) for primary actions and on touch screens. Every Punkt button size passes 2.5.8 (xsmall is 36px tall), and medium (48px) and large pass 2.5.5. Use `fullWidthOnMobile` on buttons.
- **Motion:** respect `prefers-reduced-motion`; nothing flashes more than three times per second. Use Oslo Sans light with care at small sizes.
- **Images:** alt text for meaningful images, `alt=""` for decorative ones, no images of text, an accessible name on icon-only buttons.
- **Custom dialogs:** open a custom `<dialog>` with `showModal()`. `show()` and the `open` attribute give no Esc and no inert background.
- **Tables:** `th` with `scope`, a `<caption>` when the table has a title.
- **Dynamic content:** announce async updates with `aria-live` without moving focus. Warn before a session expires. Don't auto-dismiss toasts that carry important content.
- **Disabled controls:** avoid them. See [UI States](../punkt-ux-design/ui-states.md#disabled-states).

Forms in more depth: [punkt-form-design](../punkt-form-design/SKILL.md). Link text: [Links](../punkt-ux-writing/links.md).
