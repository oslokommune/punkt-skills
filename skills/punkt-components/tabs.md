# Tabs

Switches between related views on one page, one panel visible at a time. With links, tabs also work as a navigation menu.

**React:** `PktTabs` + `PktTabItem` · **Elements:** `<pkt-tabs>` + `<pkt-tab-item>` (both from `pkt-tabs.js`)

## Props / Attributes

### PktTabs

| Prop (React)        | Attribute (Elements)  | Type               | Default | Description                                                                                  |
| ------------------- | --------------------- | ------------------ | ------- | -------------------------------------------------------------------------------------------- |
| `arrowNav`          | `arrow-nav`           | boolean            | `true`  | Arrow-key navigation, with `role="tab"` and `aria-selected`. Elements takes `arrow-nav="false"` |
| `disableArrowNav`   | `disable-arrow-nav`   | boolean            | `false` | Navigation-menu semantics instead of tabs. Wins over `arrowNav`                              |
| `togglePanels`      | `toggle-panels`       | boolean            | `false` | The tabs track the active tab and show the panel each tab `controls` (see below)             |
| `ariaLabelledBy`    | `aria-labelledby`     | string             | —       | `id` of a visible heading that names the tabs                                                |
| `ariaLabel`         | `aria-label`          | string             | —       | Name for the tabs when there is no visible heading                                           |
| `separatorIconName` | `separator-icon-name` | string (icon name) | —       | Icon between the tabs                                                                        |
| `separatorIconPath` | `separator-icon-path` | string             | —       | Image path for the separator. Wins over `separatorIconName`                                  |

React also takes a `tabs` array (`{ text, href?, action?, disabled?, controls?, icon?, active?, tag? }`) instead of children. Prefer `PktTabItem` children; Elements only takes `<pkt-tab-item>` children.

### PktTabItem

| Prop (React) | Attribute (Elements) | Type                         | Default  | Description                                                              |
| ------------ | -------------------- | ---------------------------- | -------- | ------------------------------------------------------------------------ |
| `index`      | `index`              | number                       | `0`      | The tab's index. Set it on every tab                                     |
| `active`     | `active`             | boolean                      | `false`  | The active tab                                                           |
| `href`       | `href`               | string                       | —        | Renders the tab as a link                                                |
| `controls`   | `controls`           | string                       | —        | `id` of the tab's panel (`aria-controls`)                                |
| `icon`       | `icon`               | string (icon name)           | —        | Icon in the tab                                                          |
| `tag`        | `tag`                | string                       | —        | Badge text                                                               |
| `tagSkin`    | `tag-skin`           | any [Tag](tag.md) skin       | `"blue"` | Badge colour. Prefer a `-light` skin, such as `blue-light`               |
| `disabled`   | `disabled`           | boolean                      | `false`  | Not selectable, skipped by the arrow keys                                |

Elements exports `IPktTabsAttributes` and `IPktTabItemAttributes` with the attribute names, for typing templates.

## Events

| Event (React)          | Event (Elements) | Description                                                                         |
| ---------------------- | ---------------- | ----------------------------------------------------------------------------------- |
| `onTabSelected`        | `tab-selected`   | A tab was selected by click or keyboard (not a disabled one). React: the index. Elements: `detail.index` |
| `onClick` (PktTabItem) | `click`          | A click on a tab. The Elements event doesn't bubble out of a disabled tab           |

## Keyboard and ARIA

- Tab moves into the tab list on the active tab (or the first enabled one), then on to the panel.
- Left/Right arrows move focus and wrap; Home/End go to the first and last tab; disabled tabs are skipped.
- Enter, Space or Down arrow select the focused tab. With `togglePanels`, the arrow keys, Home and End also select. Without it they only move focus, so loading content on select isn't triggered by every key press.
- With `disableArrowNav`, the active item gets `aria-current="page"` (links) or `aria-current="true"` (buttons) instead of `aria-selected`.

## Panel switching

Without `togglePanels` you own everything: `active` is a prop, a click only fires `tab-selected` / `onTabSelected`, and `controls` only sets `aria-controls`. Keep the active index in state and show the matching panel.

With `togglePanels`:

- A click or selecting key makes the tab active. Elements moves the `active` attribute; React keeps internal state that starts from, and follows, the `active` props.
- Each tab sets `hidden` on the element in its `controls`: removed while the tab is active, set otherwise. Put `hidden` on the inactive panels in your markup too, so they don't flash before JavaScript loads.
- In tab mode (`arrowNav`, the default) each panel gets `role="tabpanel"`, `aria-labelledby` and `tabindex="0"` where missing.
- Panels are found by id in the tabs' own document or shadow root.
- `tab-selected` / `onTabSelected` still fire, but can't stop the switch. To block it (for example on unsaved changes), leave `togglePanels` off and control `active` yourself.

Use it for in-page panels, not for a navigation menu.

## Examples

```jsx
<PktTabs togglePanels ariaLabelledBy="case-heading">
  <PktTabItem index={0} controls="panel-overview" active>Oversikt</PktTabItem>
  <PktTabItem index={1} controls="panel-documents" tag="3" tagSkin="red-light">Dokumenter</PktTabItem>
</PktTabs>
<div id="panel-overview">…</div>
<div id="panel-documents" hidden>…</div>

<PktTabs disableArrowNav ariaLabel="Seksjoner">
  <PktTabItem index={0} href="/saker" active={pathname === '/saker'}>Saker</PktTabItem>
  <PktTabItem index={1} href="/rapporter" active={pathname === '/rapporter'}>Rapporter</PktTabItem>
</PktTabs>
```

```html
<pkt-tabs toggle-panels aria-labelledby="case-heading">
  <pkt-tab-item index="0" controls="panel-overview" active>Oversikt</pkt-tab-item>
  <pkt-tab-item index="1" controls="panel-documents" tag="3" tag-skin="red-light">Dokumenter</pkt-tab-item>
</pkt-tabs>
<div id="panel-overview">…</div>
<div id="panel-documents" hidden>…</div>
```
