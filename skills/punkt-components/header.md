# Header

Shows the sender and the main navigation, the same on every page of a solution. One component, two variants chosen with `type`: the **service header** (`"service"`, default) for logged-in services and internal tools, and the **global header** (`"global"`) for open pages tied to oslo.kommune.no. Don't mix them: no global navigation next to local navigation, and no global search in logged-in services.

**React:** `PktHeader` · **Elements:** `<pkt-header>` · **Dark mode:** yes

## Contents

- Service header
- Global header

## Service header

### Props / Attributes

| Prop (React)              | Attribute (Elements)        | Type                                               | Default                       | Description                                                       |
| ------------------------- | --------------------------- | -------------------------------------------------- | ----------------------------- | ----------------------------------------------------------------- |
| `type`                    | `type`                      | `"service"` \| `"global"`                          | `"service"`                   | Variant                                                           |
| `serviceName`             | `service-name`              | string                                             | —                             | Service name                                                      |
| `serviceLink`             | `service-link`              | string                                             | —                             | URL of the service name                                           |
| `logoLink`                | `logo-link`                 | string                                             | `https://www.oslo.kommune.no` | URL of the logo. An empty string renders the logo without a link  |
| `hideLogo`                | `hide-logo`                 | boolean                                            | `false`                       | Hides the Oslo logo                                               |
| `compact`                 | `compact`                   | boolean                                            | `false`                       | Lower header                                                      |
| `position`                | `position`                  | `"fixed"` \| `"sticky"` \| `"relative"`            | `"fixed"`                     | Positioning                                                       |
| `scrollBehavior`          | `scroll-behavior`           | `"hide"` \| `"none"`                               | `"hide"`                      | `"hide"` hides the header when scrolling down                     |
| `user`                    | `user`                      | `{ name: string, lastLoggedIn?: string \| Date }`  | —                             | Logged-in user                                                    |
| `userMenu`                | `user-menu`                 | `Array<{ title: string, iconName?: string, target?: string \| function }>` | — | Items in the user menu                                        |
| `representing`            | `representing`              | `{ name: string, orgNumber?: string \| number }`   | —                             | Organisation the user acts for                                    |
| `canChangeRepresentation` | `can-change-representation` | boolean                                            | `false`                       | Shows a "change organisation" button                              |
| `logOutButtonPlacement`   | `log-out-button-placement`  | `"userMenu"` \| `"header"` \| `"both"` \| `"none"` | `"none"`                      | Where the log-out button shows                                    |
| —                         | `has-log-out`               | boolean                                            | `false`                       | Elements only: needed for the log-out button. React: pass `logOut` |
| `showSearch`              | `show-search`               | boolean                                            | `false`                       | Search field in the header                                        |
| `searchValue`             | `search-value`              | string                                             | —                             | Controlled search text                                            |
| `openedMenu`              | `opened-menu`               | `"none"` \| `"slot"` \| `"search"` \| `"user"`     | `"none"`                      | Menu open on load                                                 |
| `slotMenuVariant`         | `slot-menu-variant`         | `"icon-only"` \| `"icon-right"`                    | `"icon-only"`                 | Menu button on tablet and mobile                                  |
| `slotMenuText`            | `slot-menu-text`            | string                                             | `header.menu` string          | Menu button text on tablet and mobile                             |
| `mobileBreakpoint`        | `mobile-breakpoint`         | number                                             | `768`                         | Mobile layout below this width (px)                               |
| `tabletBreakpoint`        | `tablet-breakpoint`         | number                                             | `1280`                        | Tablet layout below this width (px)                               |
| `strings`                 | `strings`                   | `{ header?: { … } }`                               | —                             | Header texts ([strings.md](strings.md))                           |
| `logoClick`               | —                           | function                                           | —                             | React only: the logo was clicked                                  |
| `serviceClick`            | —                           | function                                           | —                             | React only: the service name was clicked                          |

Deprecated: `searchPlaceholder` → `strings={{ header: { search } }}`; `userOptions` and `userMenuFooter` → `userMenu`.

### Events

| Event (React)          | Event (Elements)        | Description                                      |
| ---------------------- | ----------------------- | ------------------------------------------------ |
| `logOut`               | `log-out`               | The log-out button was clicked                   |
| `changeRepresentation` | `change-representation` | The user wants to change organisation            |
| `onSearch`             | `search`                | The user submitted a search. Elements: `detail.query` |
| `onSearchChange`       | `search-change`         | The search text changed. Elements: `detail.query` |
| `logoClick` (prop)     | `logo-click`            | The logo was clicked                             |
| `serviceClick` (prop)  | `service-click`         | The service name was clicked                     |

### Navigation slot

Links and buttons passed as children (React) or in the default slot (Elements) show in the header bar on desktop and in a collapsible menu on tablet and mobile.

### Examples

```jsx
import { PktHeader, PktLink } from '@oslokommune/punkt-react'

<PktHeader
  serviceName="Min side"
  serviceLink="/"
  user={{ name: 'Kari Nordmann', lastLoggedIn: '2026-01-15T10:30:00' }}
  userMenu={[{ title: 'Min profil', iconName: 'user', target: '/profil' }]}
  representing={{ name: 'Oslo Bygg AS', orgNumber: '123456789' }}
  canChangeRepresentation
  changeRepresentation={() => showOrgPicker()}
  logOutButtonPlacement="userMenu"
  logOut={() => handleLogout()}
>
  <PktLink href="/saker">Mine saker</PktLink>
  <PktLink href="/innstillinger">Innstillinger</PktLink>
</PktHeader>
```

`user`, `userMenu` and `representing` are objects, so in Elements set them as properties:

```html
<pkt-header service-name="Min side" service-link="/" log-out-button-placement="header" has-log-out>
  <pkt-link href="/saker">Mine saker</pkt-link>
</pkt-header>
<script>
  const header = document.querySelector('pkt-header')
  header.user = { name: 'Kari Nordmann' }
  header.addEventListener('log-out', () => handleLogout())
</script>
```

Both variants render a spacer that takes the header's height, so a fixed header doesn't cover the content and you don't need to change `position` inside a layout such as `.pkt-layout`.

A `fixed` or `sticky` header writes its height to `--pkt-header-scroll-padding` on `<html>`, and Punkt CSS uses it as `scroll-padding-top`. Anchor links and elements that get focus then land below the header instead of under it. Your own `scroll-padding-top` on `html` wins.

## Global header

The kommune-wide header for open public pages. Menu, search and contact link come from the shared header/footer payload published by oslo.kommune.no (`https://cdn.web.oslo.kommune.no/header-footer/header-footer.json`), so the menu stays current without you maintaining it. A global header and footer on the same page share one request. CSP: the domain must be in `connect-src`, and in `form-action` if you use that directive ([csp.md](csp.md)).

`PktHeaderGlobal` / `<pkt-header-global>` also exist, but prefer `PktHeader type="global"`: switching variant stays a one-word change.

### Props / Attributes

`serviceName`, `serviceLink`, `compact`, `openedMenu`, `searchValue`, `slotMenuVariant` and `slotMenuText` are not supported, and there is no navigation slot: the menu comes from the payload. These props work as in the service header: `logoLink`, `user`, `userMenu`, `representing`, `canChangeRepresentation`, `logOutButtonPlacement`, `has-log-out`, `position`, `scrollBehavior`, `mobileBreakpoint`, `strings`. Differences and additions:

| Prop (React)       | Attribute (Elements)    | Type                             | Default          | Description                                                       |
| ------------------ | ----------------------- | -------------------------------- | ---------------- | ----------------------------------------------------------------- |
| `data`             | `.data` (property only) | `THeaderFooterApi`               | —                | Payload fetched on the server. When set, nothing is fetched       |
| `dataUrl`          | `data-url`              | string                           | Oslo kommune CDN | Endpoint for the payload                                          |
| `locale`           | `locale`                | `"nb-NO"` \| `"en-GB"` \| string | `"nb-NO"`        | Locale to pick from the payload                                   |
| `logoPath`         | `logo-path`             | string                           | —                | Own path for the logo files                                       |
| `showSearch`       | `show-search`           | boolean                          | `true`           | Search field                                                      |
| `showContact`      | `show-contact`          | boolean                          | `true`           | Contact link from the payload                                     |
| `tabletBreakpoint` | `tablet-breakpoint`     | number                           | `1024`           | Tablet layout below this width (px); the service header uses 1280 |

An override of `header.menu` or `header.search` in `strings` wins over the payload's texts.

### Events

| Event (React)          | Event (Elements)        | Description                                                         |
| ---------------------- | ----------------------- | ------------------------------------------------------------------- |
| `onSearch`             | `search`                | The user submitted a search. When set, navigation is up to you      |
| `logOut`               | `log-out`               | The log-out button was clicked                                      |
| `changeRepresentation` | `change-representation` | The user wants to change organisation                               |
| `logoClick` (prop)     | `logo-click`            | The logo was clicked                                                |
| `onDataLoaded`         | `data-loaded`           | The payload arrived. React gets it as argument, Elements in `detail.data` |
| `onDataError`          | `data-error`            | Fetching failed. React gets the error, Elements `detail.error`      |

### Examples

```jsx
<PktHeader type="global" />

<PktHeader
  type="global"
  locale="en-GB"
  user={{ name: 'Kari Nordmann' }}
  logOutButtonPlacement="userMenu"
  logOut={() => handleLogout()}
  onSearch={(query) => router.push(`/sok?q=${encodeURIComponent(query)}`)}
  onDataError={(error) => reportError(error)}
/>
```

```html
<pkt-header type="global" log-out-button-placement="userMenu" has-log-out></pkt-header>
<script>
  const header = document.querySelector('pkt-header')
  header.user = { name: 'Kari Nordmann' }
  header.addEventListener('search', (e) => (location.href = `/sok?q=${encodeURIComponent(e.detail.query)}`))
</script>
```
