# Layout & Page Patterns

Sources: the [404-side](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/maler/404-side/) and [Skjema](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/maler/skjema-mal/) templates, and the [header](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/header/) page.

Markup for `.pkt-layout`, `.pkt-container` and `.pkt-grid` is in [typography-and-layout.md](../punkt-css/typography-and-layout.md#layout) and [grid-system.md](../punkt-css/grid-system.md). This file covers which pattern to choose and how to structure the content.

## Choosing a content width

| Content | Width | Why |
| ------- | ----- | --- |
| Forms, step-by-step flows, receipts | `--phablet` (≈ 500–576px) | Short eye movements; one field per line |
| Articles and information pages | `--tablet` (48rem) | Room for images and tables. Cap the prose itself narrower: see [visual-design.md](visual-design.md) |
| Overview pages with cards or link cards | default `.pkt-container` (1204px content, same as the footer) | Room for a 2–3 column grid |
| Admin tools, tables, dashboards | `--desktop` or `--full` | Room for data |

Above 1600px, leave whitespace at the sides instead of stretching content. Mobile first: start every cell at `span12` and widen from `tablet-up` or `laptop-up`.

## Page patterns

### Information page

Header → breadcrumbs or backlink → H1 → ingress → sections with H2 → related links (link cards) → footer.

- The ingress confirms that the user is in the right place and summarises the page.
- Put the most important information first.
- Use a messagebox only for genuinely supporting info, not for the main content.

### Overview / front page

H1 + ingress → a grid of link cards or cards → optional secondary sections.

- Use the same skin and heading level for every card in a group. Mixed skins look noisy.
- Give cards equal widths: `pkt-cell--span12 pkt-cell--span6-tablet-up pkt-cell--span4-laptop-up`.
- Use link cards for plain entry points and cards for rich content (image, meta, tags).

### Form or søknad

See the punkt-form-design skill. In short: intro + "Før du starter" messagebox → sections or steps → summary → receipt.

### List or detail (case handling, "Mine saker")

List page: H1 → search and filters → result count → table or card list → pagination. Detail page: backlink → H1 (the item's name) → status tag → key facts → sections → actions. See [Data Tables & Admin Views](data-tables.md).

### Dashboard / admin

Service header (`compact` if space is tight) → side navigation + content (see the dashboard example in punkt-css). Show only the numbers that drive decisions, then the work list.

### Not found (404)

Follow the "404-side" template. On desktop it has two columns: heading, explanation and button on the left, a decorative illustration on the right. On mobile, everything stacks with the illustration last.

The page must:
- explain plainly what probably happened (the page was deleted, or the link is wrong)
- give a clear next step, such as a "Gå til forsiden" button
- offer a way to report the broken link

Never leave the user at a dead end.

## Page frame

- Same header on every page in a service. Use `type="service"` for logged-in services and internal tools, and `type="global"` for open pages tied to oslo.kommune.no. Don't combine global and local navigation, and don't put global search in logged-in services. Details: [header.md](../punkt-components/header.md).
- Logo and sender are always on the left. Never change the logo's size or position.
- Logged-in users must always be able to log out.
- The skip link (`.pkt-skiplink`) is the first focusable element. Use the landmarks `header`, `nav`, `main` and `footer`.
- Headers and footers handle their own full-width backgrounds. Never wrap them in a container.

## Responsive checks

Test at 360px, 768px, 1024px and 1280px+, at 200% zoom, and in portrait and landscape on mobile. Nothing may be cut off or require horizontal scrolling (data tables excepted, and only when tested). Stack buttons on mobile.
