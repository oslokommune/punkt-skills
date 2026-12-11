# Header Menu

Oslo kommune's global mega menu, built from the `megamenu` part of the shared header/footer payload. `<PktHeader type="global">` already includes it: use Header Menu on its own only when you build your own header shell.

**React:** `PktHeaderMenu` · **Elements:** `<pkt-header-menu>` · **Dark mode:** yes

It fetches from `cdn.web.oslo.kommune.no`, so the CSP needs that domain in `connect-src`, unless you pass a server-fetched payload as `data` ([csp.md](csp.md)).

## Props / Attributes

| Prop (React)       | Attribute (Elements)    | Type                             | Default          | Description                                       |
| ------------------ | ----------------------- | -------------------------------- | ---------------- | ------------------------------------------------- |
| `open`             | `open`                  | boolean                          | `false`          | Whether the menu shows. You control it            |
| `data`             | `.data` (property only) | `THeaderFooterApi`               | —                | Payload fetched on the server. When set, nothing is fetched |
| `dataUrl`          | `data-url`              | string                           | Oslo kommune CDN | Endpoint for the payload                          |
| `locale`           | `locale`                | `"nb-NO"` \| `"en-GB"` \| string | `"nb-NO"`        | Locale to pick from the payload                   |
| `mobileBreakpoint` | `mobile-breakpoint`     | number                           | `768`            | Width below which sections collapse into accordions |

## Events

| Event (React)  | Event (Elements) | Description                                   |
| -------------- | ---------------- | --------------------------------------------- |
| `onDataLoaded` | `data-loaded`    | The payload was fetched, or `data` was given  |
| `onDataError`  | `data-error`     | Fetching the payload failed                   |

## You own open state and focus

The component only renders. When you use it standalone, you must:

- toggle `open`, and set `aria-expanded` on your menu button
- move focus into the menu when it opens and back when it closes
- lock body scrolling while it is open
- close it on Escape and on clicks outside

Test Tab and Escape by hand. This is the main reason to prefer `<PktHeader type="global">`, which does all of it.

## Example

```jsx
const [open, setOpen] = useState(false)

<>
  <button aria-expanded={open} onClick={() => setOpen(!open)}>Meny</button>
  <PktHeaderMenu open={open} onDataError={(error) => reportError(error)} />
</>
```
