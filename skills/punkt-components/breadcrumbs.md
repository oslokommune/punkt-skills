# Breadcrumbs

Shows where the user is in a hierarchy and links to the levels above. Use at most four links, with short names. Choosing between breadcrumbs and back link: see [backlink.md](backlink.md).

**React:** `PktBreadcrumbs` · **Elements:** `<pkt-breadcrumbs>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)     | Attribute (Elements) | Type                                       | Default        | Description                                                                 |
| ---------------- | -------------------- | ------------------------------------------ | -------------- | --------------------------------------------------------------------------- |
| `breadcrumbs`    | `breadcrumbs`        | `Array<{ text: string, href: string }>`    | **required**   | The trail. The last item is the current page and is not a link              |
| `navigationType` | —                    | `"anchor"` \| `"router"`                   | `"anchor"`     | React only. `"router"` renders React Router's `<Link>`                      |
| `renderLink`     | —                    | `({ href, className, children, props }) => ReactNode` | —   | React only. Your own link component; wins over `navigationType`             |

With exactly one item, the component renders a back link to that item at every screen size (`nav.pkt-breadcrumbs.pkt-back-link`, labelled by the `backlink.label` string). The item is treated as the parent page. `renderLink`, `navigationType` and the `navigate` event (index `0`) still apply.

## Events

| Event (React) | Event (Elements) | Description                                                                                       |
| ------------- | ---------------- | ------------------------------------------------------------------------------------------------- |
| —             | `navigate`       | Elements only. A link was clicked. `detail`: `{ item, index, originalEvent }`. `preventDefault()` stops the navigation |

Without a `navigate` listener, the links navigate like normal `<a>` elements.

## Client-side routing

React replaces the link with `renderLink`:

```jsx
import Link from 'next/link'

<PktBreadcrumbs
  breadcrumbs={crumbs}
  renderLink={({ href, className, children }) => (
    <Link href={href} className={className}>{children}</Link>
  )}
/>
```

Elements fires `navigate`. `breadcrumbs` is an array, so set it as a property:

```html
<pkt-breadcrumbs id="crumbs"></pkt-breadcrumbs>
<script>
  const el = document.querySelector('#crumbs')
  el.breadcrumbs = [
    { text: 'Forsiden', href: '/' },
    { text: 'Tjenester', href: '/tjenester' },
    { text: 'Denne siden', href: '/tjenester/denne' },
  ]
  el.addEventListener('navigate', (e) => {
    e.preventDefault()
    router.push(e.detail.item.href)
  })
</script>
```
