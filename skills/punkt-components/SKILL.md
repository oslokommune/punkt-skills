---
name: punkt-components
description: Using Punkt design system components (React and Elements/Web Components). Covers component APIs, props, events, slots, and usage patterns for all Punkt UI components. Use when building UIs with Punkt components.
---

# Punkt Components

Skill for using Punkt design system components. Covers both React (`@oslokommune/punkt-react`) and Elements/Web Components (`@oslokommune/punkt-elements`).

For CSS classes, colors, typography, spacing, grid, and layout, see the **punkt-css** skill.

## Getting started

All usage patterns require Punkt CSS. See the punkt-css skill for setup instructions.

### React (NPM)

```sh
npm add @oslokommune/punkt-react
```

```jsx
import { PktButton } from '@oslokommune/punkt-react';

<PktButton skin="primary" variant="icon-left" iconName="user">
  Click me
</PktButton>
```

Punkt components load SVGs and other resources from the CDN, and icons from Oslo kommune's icon library. If your project uses a Content Security Policy (CSP), you must configure it to allow resources from `https://punkt-cdn.oslo.kommune.no/` and `https://cdn.ikoner.oslo.kommune.no/`. See the [CSP section](#content-security-policy-csp) below.

Punkt React components are pure React — they do not wrap web components, and the package has no runtime dependency on `@oslokommune/punkt-elements`. You can pick React or Elements independently; nothing forces you to ship both.

The package is tree-shakeable: bundlers only include the components you import.

#### Next.js (App Router)

Import components directly in Server Components. Components that only render markup (`PktTable` and its parts, `PktHeading`, `PktLink`, `PktStepper`) render on the server; the rest are client components.

If you build with webpack (the default in Next.js 15, `next build --webpack` in Next.js 16), add the package to `optimizePackageImports`. Without it, importing from a Server Component ships every Punkt component to the browser, including the ones you don't use. Turbopack (the default in Next.js 16) and the Pages Router don't need it.

```js
// next.config.mjs
export default {
  experimental: {
    optimizePackageImports: ['@oslokommune/punkt-react'],
  },
}
```

### Elements (NPM)

```sh
npm add @oslokommune/punkt-elements
```

```js
import '@oslokommune/punkt-elements/dist/pkt-button.js';
```

```html
<pkt-button skin="primary">Click me</pkt-button>
```

Slot content can be text or elements, and it may change after the component has rendered: from Vue (`v-if`, `{{ text }}`, `v-html`), from a Lit parent, or with plain DOM methods (`appendChild`, `insertBefore`, `removeChild`, `textContent`, `innerHTML`, `innerText`). No wrapper element is needed for that. Whitespace between elements shows like in plain HTML (`<b>Hei</b> <i>du</i>` reads "Hei du"), and whitespace at the start and end of the content is ignored. When a component holds several items, like a list, wrap them in one element (`<div>`, `<ul>`): the component then keeps track of one node instead of many, and updates are many times faster.

### Elements (CDN)

No build step required. Include CSS and component scripts directly:

```html
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt.min.css" rel="stylesheet" />
<script src="https://punkt-cdn.oslo.kommune.no/20/elements/pkt-button.js" type="module"></script>
```

If using CSP, see the [CSP section](#content-security-policy-csp) below.

## Form field sizes

Form fields accept an `inputSize` prop (`input-size` attribute in Elements) with three values:

| Value      | Use                                                                    |
| ---------- | ---------------------------------------------------------------------- |
| `"medium"` | Default. Standard forms — the right choice unless you have a reason     |
| `"small"`  | Dense interfaces such as toolbars, filter bars and table rows           |
| `"xsmall"` | Very tight spaces where a small field is still too tall                 |

Supported by: checkbox, checkbox group, combobox, datepicker, radio button, radio group, searchinput,
phone input, select, textarea, textinput and timepicker. Checkboxes and radio buttons without `inputSize` inherit
the size of the surrounding group or Input Wrapper.

```jsx
<PktTextinput label="Search" id="q" inputSize="small" />
```

```html
<pkt-textinput label="Search" id="q" input-size="small"></pkt-textinput>
```

Keep the size consistent across fields that sit next to each other — mixing sizes in one form makes the fields look misaligned. Smaller fields also mean smaller touch targets, so prefer `"medium"` on touch-first interfaces.

## Fields outside the form

A form field does not have to sit inside its `<form>`. Set `form` to the form's `id` and the browser
submits the field with that form, wherever it is on the page:

```jsx
<form id="application" onSubmit={handleSubmit} />

<PktTextinput id="name" name="name" label="Name" form="application" />
<PktRadioButton id="p1" name="priority" value="normal" label="Normal" form="application" />
<PktRadioButton id="p2" name="priority" value="express" label="Express" form="application" />
```

```html
<form id="application"></form>

<pkt-textinput id="name" name="name" label="Name" form="application"></pkt-textinput>
<pkt-radiobutton id="p1" name="priority" value="normal" label="Normal" form="application"></pkt-radiobutton>
<pkt-radiobutton id="p2" name="priority" value="express" label="Express" form="application"></pkt-radiobutton>
```

Radio buttons linked to the same form form one group, whether they are inside it or outside it, so
selecting one clears the others. Form reset works the same way.

Supported by: checkbox, combobox, datepicker, fileupload, phone input, radiobutton, select,
textarea, textinput and timepicker. Button also takes `form`, to submit or reset a form it sits outside of.

## Custom validation

Form fields validate like native fields: `required`, `minlength` and `maxlength`, `min`, `max` and `step`, and `pattern` on textinput and phoneinput. For rules of your own, call `setCustomValidity()` as on a native field. A non-empty message makes the field invalid and stops the form from submitting. An empty string clears it. The message stays until you clear it, also when the value changes.

```js
const field = document.querySelector('pkt-textinput#username')
field.setCustomValidity(taken ? 'Brukernavnet er opptatt' : '')
```

Every Elements form field also has `validity`, `validationMessage`, `willValidate`, `checkValidity()` and `reportValidity()`. Punkt does not show the message in the field by itself: set `hasError` and `errorMessage` for that, or call `reportValidity()` for the browser's own message.

In React, textinput, textarea, select, checkbox and radio forward `ref` to the native field, so call the same methods on `ref.current`. Combobox, datepicker, timepicker and phoneinput don't expose them in React.

## Dropdowns in modals, cards and scroll containers

Combobox, datepicker, timepicker and phone input open their dropdown with `position: fixed`, so it shows on top
of the edges of a modal, a card or any container with `overflow: hidden` or `auto`. The dropdown
stays in place in the DOM. It opens below the field and flips above it when only that side has
room. When neither side has room, it opens on the side with more room and scrolls. It follows the
field when the page or a container scrolls, and hides while the field is scrolled out of view.

An ancestor with `transform`, `filter`, `perspective`, `backdrop-filter`, `contain: paint` or
`layout`, or `will-change: transform` traps `position: fixed`. Inside such an ancestor, the dropdown
flips and shrinks to fit the ancestor's visible area instead of showing on top of its edges.

Escape closes an open dropdown and nothing else. A surrounding modal stays open, and the next
Escape closes it.

Only one dropdown is open at a time. Opening one, with the mouse or the keyboard, closes any other
open combobox, datepicker, timepicker or phone input dropdown on the page.

## Content Security Policy (CSP)

Punkt components load fonts and other resources from `https://punkt-cdn.oslo.kommune.no/`, and icons (SVG) from `https://cdn.ikoner.oslo.kommune.no/`. If the application uses a Content Security Policy, the CSP must allow both origins. This applies to all setup methods (NPM and CDN).

**Required CSP directives:**

```
Content-Security-Policy:
  default-src 'self';
  font-src 'self' https://punkt-cdn.oslo.kommune.no/;
  img-src 'self' https://punkt-cdn.oslo.kommune.no/;
  script-src 'self' https://punkt-cdn.oslo.kommune.no/;
  style-src 'self' 'unsafe-inline' https://punkt-cdn.oslo.kommune.no/;
  connect-src 'self' https://punkt-cdn.oslo.kommune.no/ https://cdn.ikoner.oslo.kommune.no/;
```

**Why `'unsafe-inline'` in `style-src`?** Because of the intricacies of SVG styling and certain web component features, Punkt requires `'unsafe-inline'` in the `style-src` directive. Without it, some styles will be blocked by the browser. CSP nonces can be used as an alternative but require server-side configuration.

> **Important:** Always instruct users to configure CSP when setting up Punkt components. Missing CSP configuration is a common cause of broken fonts, missing icons, and invisible components.

### Components needing a second domain

`PktHeader type="global"`, `PktFooter` / `PktFooterSimple`, `PktHeaderMenu`, and `PktConsent` also reach `https://cdn.web.oslo.kommune.no/` — a **different** domain from the one above. The directives above are not enough for them:

| Component                          | Extra directive                                            | Why                                      |
| ---------------------------------- | ---------------------------------------------------------- | ---------------------------------------- |
| Global header, footer, header menu | `connect-src https://cdn.web.oslo.kommune.no/`             | Fetches the shared header/footer payload |
| Consent                            | `script-src` + `style-src` for the same domain             | Loads a script and stylesheet from it    |
| Global header search field         | `form-action https://www.oslo.kommune.no/`                 | Submits a `GET` form to the search target |

They share the endpoint, so one `connect-src` entry covers all three. See [header.md](header.md), [footer.md](footer.md), [header-menu.md](header-menu.md) and [consent.md](consent.md) for details and for the server-side `data` workaround.

## Strings

All UI text comes from a single shared catalogue and can be overridden globally, per
subtree, or per component. See [Strings and overrides](strings.md).

## Components

1. [Accordion](accordion.md)
2. [Alert](alert.md)
3. [Backlink](backlink.md)
4. [Breadcrumbs](breadcrumbs.md)
5. [Button](button.md)
6. [Card](card.md)
7. [Checkbox](checkbox.md)
8. [Checkbox Group](checkbox-group.md)
9. [Combobox](combobox.md)
10. [Consent](consent.md)
11. [Datepicker](datepicker.md)
12. [File Upload](fileupload.md)
13. [Footer](footer.md)
14. [Header Menu](header-menu.md)
15. [Header](header.md)
16. [Icon](icon.md)
17. [Input Wrapper](input-wrapper.md)
18. [Link](link.md)
19. [LinkCard](linkcard.md)
20. [Loader](loader.md)
21. [Messagebox](messagebox.md)
22. [Modal](modal.md)
23. [Pagination](pagination.md)
24. [Phone Input](phoneinput.md)
25. [Progressbar](progressbar.md)
26. [Radio Button](radiobutton.md)
27. [Radio Group](radio-group.md)
28. [Search Input](searchinput.md)
29. [Select](select.md)
30. [Steps](steps.md)
31. [Switch](switch.md)
32. [Table](table.md)
33. [Tabs](tabs.md)
34. [Tag](tag.md)
35. [Text Input](textinput.md)
36. [Textarea](textarea.md)
37. [Timepicker](timepicker.md)
