# Pagination

Splits long lists and search results into pages and lets the user move between them. Pages are links with `hrefTemplate`, otherwise buttons.

**React:** `PktPagination` · **Elements:** `<pkt-pagination>` · **Dark mode:** yes (it is built from Punkt buttons)

## Props / Attributes

| Prop (React)   | Attribute (Elements) | Type                             | Default      | Description                                                                                   |
| -------------- | -------------------- | -------------------------------- | ------------ | --------------------------------------------------------------------------------------------- |
| `totalPages`   | `total-pages`        | number                           | **required** | Number of pages. With 0 nothing renders                                                       |
| `currentPage`  | `current-page`       | number                           | `1`          | Current page, from 1. The component moves it on select and follows outside changes. Elements reflects it to the attribute |
| `hrefTemplate` | `href-template`      | string                           | —            | Makes the pages links. `{page}` is replaced, for example `?side={page}`                       |
| `siblingCount` | `sibling-count`      | number                           | `1`          | Pages on each side of the current one. 1 always gives 7 items, 2 gives 9                      |
| `smallView`    | `small-view`         | `"ends"` \| `"range"`            | `"ends"`     | Below 400px wide: first, current and last page (`1 … 10 … 20`), or the five pages around the current one |
| `hideText`     | `hide-text`          | boolean                          | `false`      | Only arrows on previous and next; the text stays for screen readers. Also automatic below 576px |
| `outlined`     | `outlined`           | boolean                          | `false`      | Current page as a ring instead of a filled circle                                             |
| `align`        | `align`              | `"start"` \| `"center"` \| `"end"` | `"start"`  | Where the pages sit in the available width                                                    |
| `renderLink`   | —                    | `({ href, className, children, props }) => ReactNode` | — | React only: render the links with a router link component                     |
| `strings`      | `strings`            | `{ pagination?: { … } }`         | —            | Texts ([strings.md](strings.md))                                                              |
| `aria-label`, `aria-labelledby` | `aria-label`, `aria-labelledby` | string  | `"Paginering"` | Names the `nav`. Set it when a page has more than one pagination                        |

The number of items stays the same on every page, so the controls don't move under the pointer, and `…` never stands for a single page. Previous and next stay on the first and last page with `aria-disabled="true"`, so focus isn't lost. The widths above are the width of the pagination itself (container queries), not the screen.

## Events

| Event (React)  | Event (Elements) | Description                                                                                         |
| -------------- | ---------------- | --------------------------------------------------------------------------------------------------- |
| `onPageChange` | `page-change`    | The user picked another page. React: `(page, event)`. Elements: `detail.page`, `detail.originalEvent`. With links, `preventDefault()` stops the navigation. Not fired for the current page or a disabled step |

## Examples

```jsx
<PktPagination totalPages={160} currentPage={page} hrefTemplate="?side={page}" />

const [page, setPage] = useState(1)
<PktPagination totalPages={20} currentPage={page} onPageChange={(next) => setPage(next)} />
```

```html
<pkt-pagination total-pages="160" current-page="99" href-template="?side={page}"></pkt-pagination>
<script>
  document.querySelector('pkt-pagination').addEventListener('page-change', (event) => {
    event.preventDefault()
    router.push(`?side=${event.detail.page}`)
  })
</script>
```
