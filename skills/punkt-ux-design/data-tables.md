# Data Tables & Admin Views

Source: [Design av avanserte tabeller](https://punkt.oslo.kommune.no/latest/god-praksis/avanserte-tabeller/). Component API, including `responsiveView` and `dataLabel`, is in [table.md](../punkt-components/table.md).

Punkt provides the visual shell. For sorting, filtering, pagination and selection logic, use a headless library such as **TanStack Table** and render with Punkt components.

## Should it be a table?

- **Yes:** users find entries in large datasets, compare values across records, analyse data, or act on many items at once.
- **No:** a single record (use a card or description list), a small set or visual content (cards or a list), trends (a chart), or data that becomes unreadable on small screens without a good mobile view.

## Design around the task, not the database

List the user's tasks first, then map each to a feature:

| Task | Feature |
| ---- | ------- |
| Find | Search + filters |
| Compare | Sorting + clean alignment |
| Inspect | Expandable row or detail view |
| Act | Row actions + bulk actions |

Include only the columns the task needs, with the most important first. Add features only when a task requires them, and test with users early.

## Visual rules

- `basic` skin for most tables, `zebra` for wide or long tables that need scanning. Add the `compact` prop when many rows must fit.
- Left-align text. **Right-align numbers and totals**, and their headers. Keep units and formats consistent (`18.04.2026`, `12 500 kr`).
- Use moderate row height and subtle row contrast, with enough space between rows.
- Wide tables: make the header sticky, and optionally the first column. Avoid horizontal scrolling; if you can't, test it with users.
- Write short, specific column headers. Put a `<caption>` first to name the table.
- Show status with a tag that has text, coloured by meaning, in a `-light` skin (`green-light`, not `green`). Never colour alone.
- Use small inputs and buttons inside tables, and xsmall only in very dense expert tools.

## Responsive

Below 768px, each row becomes a block. **Every data cell needs `dataLabel`**, or mobile users see values without labels. Keep each cell's content together. A table inside a narrow container should respond to the container's width: see [table.md](../punkt-components/table.md).

## Sorting

- Enable sorting only where it helps: dates, numbers and key fields.
- Show which column is sorted and in which direction, with an icon plus `aria-sort` on the `<th>`. Put the sort control in a `<button>` inside the header cell.
- Never make sorting hidden or ambiguous.

## Filtering, search and pagination

- Place filters in a horizontal bar above the table, in a left column when there are many, or both for complex tables. Group large sets of filters.
- Show active filters as closable tags, with a "Fjern alle filtre" action.
- Show the result count ("124 søknader") and announce changes with `aria-live="polite"`.
- Pagination goes below the table.
- Always show a clear empty state for zero results, with a way out.

## Actions

- Row actions go in a dedicated column on the **right**, with short labels and familiar icons, kept apart from the main data.
- For many actions, use a menu. Punkt has no context-menu component yet, so build one accessibly (button + `aria-expanded`).
- Use multi-select only when users change many rows at once. Give the header checkbox an `indeterminate` state for "select all", and show a bulk-action bar with the number selected.
- Clickable rows get a chevron on the right and no other interactive elements in the row.
- Expandable rows get a chevron on the **left**. The expanded panel holds metadata, history or secondary actions.
- Make sure expanding, selecting and clicking a row never compete.

## Accessibility

- Semantic `<table>`, `<thead>`, `<tbody>`, `<th scope>`, `<td>` and `<caption>`.
- Every interaction works by keyboard, with visible focus.
- Row checkboxes need unique hidden labels, such as "Velg søknad 2026-0142".

## Admin and dashboard pages

- Choose clarity over density. Use compact sizes only for expert, high-frequency users.
- Show only the summary numbers that drive decisions, then the work list.
- Charts: use dark blue for the main series, then distinguishable brand colours with enough contrast, but never purple, which is reserved for keyboard focus. Label series directly, and never rely on colour alone.
