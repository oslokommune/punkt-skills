# Back link

A link back to the previous level, for sub-pages and deep hierarchies. Use either back link or [Breadcrumbs](breadcrumbs.md) in a solution, not both. Solutions used together with www.oslo.kommune.no always use back link, never breadcrumbs.

**React:** `PktBackLink` · **Elements:** `<pkt-backlink>` · **Dark mode:** yes

The link text says where the user goes ("Tilbake til oversikten"), not just "Tilbake".

## Props / Attributes

| Prop (React) | Attribute (Elements) | Type     | Default      | Description                                         |
| ------------ | -------------------- | -------- | ------------ | --------------------------------------------------- |
| `href`       | `href`               | string   | `"/"`        | Where the link goes                                 |
| `text`       | `text`               | string   | `"Forsiden"` | Link text                                           |
| `renderLink` | —                    | function | plain `<a>`  | React only: render with a router's link component   |

Deprecated: `ariaLabel` → `strings={{ backlink: { label } }}` (the `nav` label, default "Gå tilbake til forrige side").

## Events

| Event (React) | Event (Elements) | Description                         |
| ------------- | ---------------- | ----------------------------------- |
| `onClick`     | —                | React: the link was clicked         |

## Router links (React)

`renderLink` receives `{ href, className, children, props }` and returns a React node. Pass `className` through, or the link loses its styling.

```jsx
import Link from 'next/link'

<PktBackLink
  href="/oversikt"
  text="Tilbake til oversikten"
  renderLink={({ href, className, children }) => (
    <Link href={href} className={className}>{children}</Link>
  )}
/>
```

With React Router, use `<Link to={href} …>` in the same place.

## Example

```html
<pkt-backlink href="/oversikt" text="Tilbake til oversikten"></pkt-backlink>
```
