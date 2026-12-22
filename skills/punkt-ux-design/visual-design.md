# Visual Design

Good-looking Punkt UIs are quiet: dark-blue text on white, generous whitespace, clear type hierarchy, sharp corners, and colour used sparingly and with meaning. The polish comes from rhythm (consistent spacing), hierarchy (size and weight) and alignment (one left edge), not decoration.

Sources: [Farger](https://punkt.oslo.kommune.no/latest/grunnleggende/ressurser/colors/), [Typografi](https://punkt.oslo.kommune.no/latest/grunnleggende/ressurser/typografi/), [Illustrasjoner](https://punkt.oslo.kommune.no/latest/grunnleggende/ressurser/illustrasjoner/) and the [button](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/button/) page. The spacing table below is a suggestion, not a Punkt rule.

Class names, token values and SCSS usage are in the **punkt-css** skill ([colors.md](../punkt-css/colors.md), [typography-and-layout.md](../punkt-css/typography-and-layout.md), [spacing.md](../punkt-css/spacing.md), [grid-system.md](../punkt-css/grid-system.md), [dark-mode.md](../punkt-css/dark-mode.md)). This file covers how to use them well.

## Colour

**Default palette for a screen**

| Role | Token |
| ---- | ----- |
| Page background | `background-default` (white); subtle areas `background-subtle` |
| Body text | `text-body-default` (Oslo dark blue, not black) |
| Text on dark surfaces | `text-body-light` |
| Dividers | `border-subtle` or `border-gray` |
| Strong outline | `border-default` |
| Panels and sections | `surface-subtle-*` (lightest) → `surface-default-*` → `surface-strong-*` (boldest) |
| Hover and active | Warm blue, through `text-action-*` and `border-states-*` |
| Focus | `border-states-focus`. The only place purple is used. Never remove or restyle focus |

**Meaning carried by colour.** Always pair colour with text or an icon.

| Meaning | Colour family |
| ------- | ------------- |
| Info | Blue |
| Success | Green |
| Warning / attention | Yellow |
| Error / critical | Red |

**Rules**

- Prefer semantic tokens, which adapt to dark mode. Use brand tokens only for illustration or decoration.
- Pick one brand colour as the accent for a service and let shades complement it. Don't use the whole palette on one screen.
- Never use purple (`brand-purple-1000`) for anything except the focus border on keyboard navigation. Not as an accent, surface, text, icon, chart or decoration colour.
- Tags use the `-light` skins by default (`blue-light`, not `blue`). Save the strong skins for special cases where one tag must stand out. See [tag.md](../punkt-components/tag.md).
- Buttons stay blue. Use `green` only to confirm completion ("Fullfør") and `red` only for destructive actions ("Slett").
- Light brand colours (`brand-blue-1000`, `brand-green-1000`, `brand-yellow-1000`, `brand-red-1000`) are surfaces and accents, never text colours on white.
- Every text/background pair must pass WCAG AA: 4.5:1 for normal text, 3:1 for large text and UI parts. Check with Punkt's kontrastsjekker, and test with a colour-blindness simulator such as Color Oracle.
- Text on coloured surfaces stays dark blue.

## Typography

Use the recommended heading sizes in [typography-and-layout.md](../punkt-css/typography-and-layout.md). Remember that the normalise layer resets h1–h6, so every heading needs a typography class.

**Do**

- Create contrast with weight and size, not colour.
- Use at most 3–4 text styles on one screen (for example H1, H2, body, small).
- Keep line length readable, about 60–80 characters. `pkt-container--tablet` alone is too wide: 16px text runs to about 95 characters a line there, 18px to about 85. Cap prose at about 34rem (16px) or 38rem (18px) with `max-inline-size` on the text. Don't use `ch`: Oslo Sans has a wide zero, so `65ch` still gives about 95 characters.
- Give every block of text a descriptive heading. Keep headings in order (h1 → h2 → h3).

**Don't**

- Use text larger than 54px. The design guidelines cap headings at 54, even though the CSS has larger classes.
- Use all caps, or italic in headings or long text.
- Use the light weight at small sizes or on low-contrast backgrounds.
- Set custom font sizes or font families. Oslo Sans is required in all Oslo kommune communication.

## Spacing rhythm

Punkt uses an 8-point scale (see [spacing.md](../punkt-css/spacing.md)). The docs don't fix section spacing, so these are suggested defaults that look consistent:

| Between | Suggested |
| ------- | --------- |
| Elements inside a component | `size-8`–`size-16` |
| Related items in a group | `size-8`–`size-16` |
| Form fields | `size-24` (mobile) / `size-32` (tablet up) |
| Heading and its content | `size-16`–`size-24` |
| Sections | `size-48`–`size-64` (mobile) / `size-64`–`size-96` (desktop) |
| Header and page content | `size-40`–`size-64` |

**Proximity rule:** the space *between* groups must be larger than the space *within* them. That is what makes a layout readable at a glance.

## Shape, depth, motion

- **Sharp corners.** Oslo's identity uses clear, simple shapes. Don't add `border-radius` to buttons, cards or inputs.
- Prefer flat surfaces and 1px borders over shadows. Use a shadow only for layers that genuinely float, such as dropdowns and sticky bars.
- Keep motion subtle and purposeful. Punkt's normalise layer honours `prefers-reduced-motion`, so do the same in custom CSS. Nothing may flash more than three times per second.

## Icons and imagery

- Use Punkt icons only ([icon.md](../punkt-components/icon.md)). Don't mix in other icon sets.
- Icons support text and never replace it. Avoid icon-only buttons, and never use icon-only tags. Use one icon per concept across the whole service.
- Decorative icons get `aria-hidden="true"`.
- **Illustrations:** Oslo kommune's illustration style is built on the *osloformene*. The library is the Figma file "Origo-Illustrasjonsbibliotek". Don't mix Oslo illustrations with other styles. Illustrations are decorative, so they must never be the only way forward.
- **Photos:** meaningful images need alt text (see [Formats & Alt Text](../punkt-ux-writing/formats-and-alt-text.md#alt-text)). Put text on a solid surface rather than straight on a photo.
- **Logo:** never change its size or position. Use the header component.

## "Make it look better" checklist

1. Is there one obvious focal point (H1 + primary action)?
2. Are all spacings from the scale, with bigger gaps between groups than within them?
3. Is everything on one left edge? Remove centred or right-aligned stragglers.
4. Is hierarchy made with size and weight, with no more than 3–4 text styles?
5. Is colour limited to dark blue, white/greys, one accent and the semantic colours?
6. Can whitespace replace any boxes, borders or dividers?
7. Are content widths constrained and line lengths readable?
8. Do all components look stock Punkt, with no custom radius, shadows or colours?
9. Does it hold up in dark mode, if the service supports it?
