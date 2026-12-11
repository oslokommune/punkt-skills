# Link

Navigation to another page, section, file or site, optionally with an icon. Actions on the page are a [Button](button.md); see [choosing-components.md](../punkt-ux-design/choosing-components.md). Link text says where it goes, never just "Klikk her" or "Les mer".

**React:** `PktLink` · **Elements:** `<pkt-link>` · **Dark mode:** yes

When the icon should say "this is a link", use `arrow-link`, not `chevron-right`. A link that opens a new tab says so in its text; don't use an external-link icon, since users read it inconsistently.

## Props / Attributes

| Prop (React)   | Attribute (Elements) | Type                                               | Default                 | Description                                              |
| -------------- | -------------------- | -------------------------------------------------- | ----------------------- | -------------------------------------------------------- |
| `href`         | `href`               | string                                             | Elements: `"#"`         | Where the link goes                                      |
| `target`       | `target`             | `"_blank"` \| `"_self"` \| `"_parent"` \| `"_top"` | `"_self"`               | Link target                                              |
| `rel`          | `rel`                | string                                             | —                       | As on a plain link, for example `"noopener noreferrer"`  |
| `iconName`     | `iconName`           | string (icon name)                                 | —                       | Icon next to the text                                    |
| `iconPosition` | `iconPosition`       | `"left"` \| `"right"`                              | left when `iconName` is set | Icon side                                            |
| `renderLink`   | —                    | function                                           | plain `<a>`             | React only: render with a router's link component        |

Removed: `external` → `rel="noopener noreferrer"`, and say in the text where the link goes.

## Router links (React)

`renderLink` receives `{ href, className, children, props }` and returns a React node. `className` holds the Punkt classes: pass it through, or the link loses its styling.

```jsx
<PktLink
  href="/saker"
  renderLink={({ href, className, children, props }) => (
    <Link to={href} className={className} {...props}>{children}</Link>
  )}
>
  Mine saker
</PktLink>
```

## Examples

```jsx
<PktLink href="/rapport.pdf" iconName="download" iconPosition="right">Last ned rapporten (PDF)</PktLink>

<PktLink href="https://example.com" target="_blank" rel="noopener noreferrer">
  Example.com (åpnes i ny fane)
</PktLink>
```

```html
<pkt-link href="/om-oss" iconName="arrow-link" iconPosition="right">Om oss</pkt-link>
```
