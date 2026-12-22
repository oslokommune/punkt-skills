# Table

Structured data in rows and columns: a React compound component, or plain HTML with CSS classes. For how to design data tables and admin views, see [data-tables.md](../punkt-ux-design/data-tables.md).

**React:** `PktTable`, `PktTableHeader`, `PktTableHeaderCell`, `PktTableBody`, `PktTableRow`, `PktTableDataCell` · **Elements:** none (use the CSS classes) · **Dark mode:** yes

## Parts and classes

| React                  | HTML      | Class                    |
| ---------------------- | --------- | ------------------------ |
| `PktTable`             | `<table>` | `pkt-table`              |
| `PktTableHeader`       | `<thead>` | `pkt-table__header`      |
| `PktTableHeaderCell`   | `<th>`    | `pkt-table__header-cell` |
| `PktTableBody`         | `<tbody>` | `pkt-table__body`        |
| `PktTableRow`          | `<tr>`    | `pkt-table__row`         |
| `PktTableDataCell`     | `<td>`    | `pkt-table__data-cell`   |

Modifiers on `.pkt-table`: `pkt-table--basic` (default skin, lines between rows), `pkt-table--zebra` (alternating gray rows), `pkt-table--compact` (less padding), `pkt-table--responsive` (see below). `pkt-table__cell-wrapper` lays out several elements in one cell in a row with a gap, for example tags. The element classes are optional: the CSS also targets plain `thead`, `tr`, `th` and `td` inside `.pkt-table`.

Give a table a title with `<caption>` as the first child of `<table>` (in React, directly inside `PktTable`). It is styled as the table title and is the table's accessible name.

The React parts set ARIA roles on every element (`table`, `rowgroup`, `row`, `cell`, `columnheader`). In plain HTML, add `role="table"` on the table and `role="row"` on rows yourself. A `<th>` with `scope="row"` or `scope="rowgroup"` gets `role="rowheader"` in React; use it for a heading at the start of a body row.

Deprecated: `skin="zebra-blue"` / `pkt-table--zebra-blue` → `zebra`.

## Responsive view

With `pkt-table--responsive` (in React `responsiveView`, on by default), rows stack into label and value blocks when the screen, or the nearest query container, is 768px wide or less. To make a table respond to its own space, give an element around it `container-type: inline-size`.

**Every `<td>` needs `data-label`** (React: `dataLabel`) with its column header text: that is the label shown beside the value on mobile. A `<th scope="row">` in a body row becomes the block's title.

## Props

| Component            | Prop (React)     | Type                   | Default   | Description                                  |
| -------------------- | ---------------- | ---------------------- | --------- | -------------------------------------------- |
| `PktTable`           | `skin`           | `"basic"` \| `"zebra"` | `"basic"` | Visual style                                 |
| `PktTable`           | `compact`        | boolean                | `false`   | Less padding                                 |
| `PktTable`           | `responsiveView` | boolean                | `true`    | Stacks rows on narrow screens                |
| `PktTableDataCell`   | `dataLabel`      | string                 | —         | Label on mobile; the column header text      |
| `PktTableHeaderCell` | `scope`          | string                 | —         | `"row"` makes it a row header                |

The parts take the attributes of their HTML element. Types `IPktTable`, `IPktTableDataCell` and `TPktTableSkin` are exported from `@oslokommune/punkt-react`.

## Examples

```jsx
import { PktTable, PktTableBody, PktTableDataCell, PktTableHeader, PktTableHeaderCell, PktTableRow } from '@oslokommune/punkt-react'

<PktTable skin="zebra">
  <caption>Deltakere</caption>
  <PktTableHeader>
    <PktTableRow>
      <PktTableHeaderCell>Navn</PktTableHeaderCell>
      <PktTableHeaderCell>E-post</PktTableHeaderCell>
    </PktTableRow>
  </PktTableHeader>
  <PktTableBody>
    <PktTableRow>
      <PktTableDataCell dataLabel="Navn">Kari Nordmann</PktTableDataCell>
      <PktTableDataCell dataLabel="E-post">kari@example.com</PktTableDataCell>
    </PktTableRow>
  </PktTableBody>
</PktTable>
```

```html
<table class="pkt-table pkt-table--basic pkt-table--responsive" role="table">
  <caption>Saker</caption>
  <thead>
    <tr role="row">
      <th>Dato</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr role="row">
      <td data-label="Dato">19.01.2026</td>
      <td data-label="Status">
        <span class="pkt-table__cell-wrapper"><span class="pkt-tag pkt-tag--yellow-light">Under behandling</span></span>
      </td>
    </tr>
  </tbody>
</table>
```
