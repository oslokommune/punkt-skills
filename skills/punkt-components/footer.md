# Footer

The page footer that marks Oslo kommune as the sender. Use it in every solution.

**React:** `PktFooter`, `PktFooterSimple` · **Elements:** `<pkt-footer>`, `<pkt-footer-simple>` (both from `pkt-footer.js`) · **Dark mode:** yes

## How the footer is built

1. **The global (blue) band** is rendered automatically. Contact details, privacy and accessibility links and social media come from Oslo kommune's shared header/footer payload, the same one the global header uses. Don't add your own privacy or accessibility links.
2. **A grey band** above it holds your own links. Optional. `PktFooter` shows 1 to 3 columns; `PktFooterSimple` one compact row, for standalone solutions with little navigation.

Render the footer with no props in most solutions: the required links then stay correct without you maintaining them. If the payload can't be fetched, the global band is hidden silently and only your content renders. The payload comes from `cdn.web.oslo.kommune.no`, so the CSP needs that domain in `connect-src` ([csp.md](csp.md)). A global header and footer on the same page share one request.

## Props / Attributes

These apply to both `PktFooter` and `PktFooterSimple`.

| Prop (React)        | Attribute (Elements)    | Type                             | Default          | Description                                                                    |
| ------------------- | ----------------------- | -------------------------------- | ---------------- | ------------------------------------------------------------------------------ |
| `data`              | `.data` (property only) | `THeaderFooterApi`               | —                | Payload fetched on the server. When set, nothing is fetched                    |
| `dataUrl`           | `data-url`              | string                           | Oslo kommune CDN | Endpoint for the payload                                                       |
| `locale`            | `locale`                | `"nb-NO"` \| `"en-GB"` \| string | `"nb-NO"`        | Locale to pick from the payload                                                |
| `skipGlobal`        | `skip-global`           | boolean                          | `false`          | Leaves out the global band, for example when CSP blocks the CDN                |
| `openLinksInNewTab` | `open-links-in-new-tab` | boolean                          | `false`          | Opens your own links in a new tab                                              |
| `includeConsent`    | `include-consent`       | boolean                          | `false`          | Replaces the payload's cookie-settings link with Punkt's [consent](consent.md) dialog. Unset, that link is hidden |
| `hotjarId`, `googleAnalyticsId`, `devMode`, `cookieDomain`, `cookieSecure`, `cookieExpiryDays` | `hotjar-id`, `google-analytics-id`, `dev-mode`, `cookie-domain`, `cookie-secure`, `cookie-expiry-days` | | — | Passed to the consent dialog |
| `columns`           | `columns`               | `IPktFooterColumn[]`             | —                | `PktFooter` only: 1 to 3 columns in the grey band                                 |
| `links`             | `links`                 | `IPktFooterLink[]`               | —                | `PktFooterSimple` only: one row of links in the grey band                      |

Deprecated (React): `columnOne`/`columnTwo` → `columns`; `personvernOgInfoLink`, `tilgjengelighetLink` and `socialLinks` come from the global band now. See [upgrading.md](upgrading.md).

```ts
interface IPktFooterColumn {
  title: string
  text?: string // paragraph above the links
  links?: IPktFooterLink[]
}

interface IPktFooterLink {
  href: string
  text: string
  external?: boolean // adds the domain in parentheses: "Ledige stillinger (webcruiter.com)"
  openInNewTab?: boolean
}
```

## Events

| Event (React) | Event (Elements) | Description                                                     |
| ------------- | ---------------- | --------------------------------------------------------------- |
| `onDataError` | `data-error`     | Fetching the payload failed; the global band is hidden. Elements: `detail.error` |

## Examples

```jsx
import { PktFooter, PktFooterSimple } from '@oslokommune/punkt-react'

<PktFooter />

<PktFooter
  columns={[
    { title: 'Om tjenesten', text: 'Søk om barnehageplass i Oslo.', links: [{ href: '/om', text: 'Om tjenesten' }] },
    { title: 'Få hjelp', links: [{ href: 'https://webcruiter.com', text: 'Ledige stillinger', external: true }] },
  ]}
  includeConsent
  googleAnalyticsId="G-XXXXXXXXXX"
/>

<PktFooterSimple links={[{ href: '/hjelp', text: 'Hjelp' }]} />
```

`columns` and `links` are arrays, so in Elements set them as properties:

```html
<pkt-footer include-consent google-analytics-id="G-XXXXXXXXXX"></pkt-footer>
<script>
  const footer = document.querySelector('pkt-footer')
  footer.columns = [{ title: 'Få hjelp', links: [{ href: '/hjelp', text: 'Hjelp' }] }]
  footer.addEventListener('data-error', (e) => reportError(e.detail.error))
</script>
```
