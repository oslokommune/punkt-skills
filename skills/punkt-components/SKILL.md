---
name: punkt-components
description: Builds UIs with Oslo kommune's Punkt design system components, in React (@oslokommune/punkt-react, Pkt* components such as PktButton, PktTextinput, PktModal) or as Elements web components (@oslokommune/punkt-elements, pkt-* custom elements such as <pkt-button> and <pkt-datepicker>). Covers props, Elements attributes and properties, events, slots, forms and validation, Content Security Policy (CSP) setup, UI strings and translation, and upgrading to Punkt 20. Use when building or fixing a page, form or app with Punkt components. Not for changing Punkt's own source code (use punkt-react-dev or punkt-elements-dev).
---

# Punkt Components

How to use Punkt's React components and Elements (Lit web components) in an application. CSS classes, layout and plain-HTML markup are in the **punkt-css** skill. Which component fits a need is in **punkt-ux-design** and **punkt-form-design**.

## Contents

- Core rules
- Which file to read
- Setup
- Package and file names

## Core rules

1. **Load Punkt CSS.** Every component needs it. Setup is in the punkt-css skill.
2. **Use the Elements attribute exactly as the table spells it.** Kebab-case in the Attribute column (`input-size`, `full-width`) is the only spelling that works. CamelCase there (`hasError`) is an attribute HTML reads case-insensitively: write `hasError` or `haserror`, never `has-error`. Never convert a name to kebab-case yourself.
3. **Set arrays and objects as properties** in Elements: `el.options = [...]`, or `.options=${...}` in Lit. A JSON string in the attribute also works when the table gives an attribute name. `(property only)` means there is no attribute.
4. **Rich text is JSX in React and HTML in Elements.** React `helptext`, `helptextDropdown` and `errorMessage` take JSX, and a string is shown as plain text. Elements renders these strings as HTML, so escape anything a user typed.
5. **Use the event names in the tables.** React takes the callbacks in the Event (React) column, Elements fires the DOM events in the Event (Elements) column with data in `event.detail`. Watch the exceptions: Search Input's Elements events start with `pkt-`, and Header's React callbacks `logOut`, `changeRepresentation`, `logoClick` and `serviceClick` have no `on` prefix.
6. **Override text with strings, not single-string props.** Use `strings` or `setPktStrings()` ([strings.md](strings.md)). `requiredText`, `optionalText` and `helptextDropdownButton` are deprecated.
7. **Configure CSP** whenever you set Punkt up, and tell the user to. Missing CSP is the usual cause of broken fonts, missing icons and an empty global header or footer. See [csp.md](csp.md).
8. **Use only the icon names in [icon.md](icon.md).**
9. **Elements slot content can change after render** (Vue `v-if`, a Lit parent, `appendChild`, `textContent`, `innerHTML`). No wrapper element is needed. Whitespace works as in plain HTML. When a component holds many items, such as a list, wrap them in one element (`<div>`, `<ul>`), which makes updates much faster.

In the props tables, **required** in the Default column means required by the React types.

## Which file to read

| Area       | Task                                                                                  | Read                                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Setup      | Install, import, Next.js, CDN                                                         | [Setup](#setup) below                                                                                                                      |
| Setup      | Content Security Policy                                                               | [csp.md](csp.md)                                                                                                                           |
| Setup      | Change or translate UI text                                                           | [strings.md](strings.md)                                                                                                                   |
| Setup      | Upgrade from Punkt 19, old prop or skin names                                         | [upgrading.md](upgrading.md)                                                                                                               |
| Forms      | Field sizes, fields outside `<form>`, validation, option groups, dropdowns in modals | [forms.md](forms.md)                                                                                                                       |
| Forms      | Which input to use                                                                    | [choosing-inputs.md](../punkt-form-design/choosing-inputs.md) (punkt-form-design)                                                          |
| Forms      | Text, numbers, e-mail, search                                                         | [textinput.md](textinput.md), [textarea.md](textarea.md), [searchinput.md](searchinput.md) (only for suggestions or global search)           |
| Forms      | Phone number with country code                                                        | [phoneinput.md](phoneinput.md)                                                                                                             |
| Forms      | One of several options                                                                | [radio-group.md](radio-group.md), [radiobutton.md](radiobutton.md), [select.md](select.md)                                                 |
| Forms      | Several options, consent, on/off                                                      | [checkbox-group.md](checkbox-group.md), [checkbox.md](checkbox.md), [switch.md](switch.md)                                                 |
| Forms      | Many options, search, free text                                                       | [combobox.md](combobox.md)                                                                                                                 |
| Forms      | Date, dates, period, time                                                             | [datepicker.md](datepicker.md), [timepicker.md](timepicker.md)                                                                             |
| Forms      | File upload                                                                           | [fileupload.md](fileupload.md)                                                                                                             |
| Forms      | Label, help text and error around your own field                                      | [input-wrapper.md](input-wrapper.md)                                                                                                       |
| Actions    | Buttons                                                                               | [button.md](button.md)                                                                                                                     |
| Navigation | Links, back link, breadcrumbs                                                         | [link.md](link.md), [backlink.md](backlink.md), [breadcrumbs.md](breadcrumbs.md)                                                           |
| Navigation | Tabs, pages of results, steps in a process                                            | [tabs.md](tabs.md), [pagination.md](pagination.md), [stepper.md](stepper.md)                                                               |
| Navigation | Card that is one link                                                                 | [linkcard.md](linkcard.md)                                                                                                                 |
| Feedback   | Status message (info, success, warning, error)                                        | [alert.md](alert.md)                                                                                                                       |
| Feedback   | Non-critical callout or tip                                                           | [messagebox.md](messagebox.md)                                                                                                             |
| Feedback   | Dialog or drawer                                                                      | [modal.md](modal.md)                                                                                                                       |
| Feedback   | Loading, progress, labels and statuses                                                | [loader.md](loader.md), [progressbar.md](progressbar.md), [tag.md](tag.md)                                                                 |
| Content    | Cards, expandable rows, tables, icons                                                 | [card.md](card.md), [accordion.md](accordion.md), [table.md](table.md), [icon.md](icon.md)                                                 |
| Page shell | Header (service or global), footer, cookie consent                                    | [header.md](header.md), [footer.md](footer.md), [consent.md](consent.md)                                                                   |
| Page shell | Global mega menu in your own header                                                   | [header-menu.md](header-menu.md)                                                                                                           |

## Setup

### React

```sh
npm add @oslokommune/punkt-react
```

```jsx
import { PktButton } from '@oslokommune/punkt-react'

<PktButton skin="primary" variant="icon-left" iconName="user">
  Click me
</PktButton>
```

The React components are pure React. They don't wrap the web components and don't depend on `@oslokommune/punkt-elements`. The package is tree-shakeable: bundlers include only the components you import.

#### Next.js (App Router)

Import components directly in Server Components. Components that only render markup (`PktTable` and its parts, `PktHeading`, `PktLink`, `PktStepper`) render on the server; the rest are client components.

If you build with webpack (the default in Next.js 15, `next build --webpack` in Next.js 16), add the package to `optimizePackageImports`. Without it, importing from a Server Component ships every Punkt component to the browser. Turbopack (the default in Next.js 16) and the Pages Router don't need it.

```js
// next.config.mjs
export default {
  experimental: {
    optimizePackageImports: ['@oslokommune/punkt-react'],
  },
}
```

### Elements (npm)

```sh
npm add @oslokommune/punkt-elements
```

```js
import '@oslokommune/punkt-elements/dist/pkt-button.js'
```

```html
<pkt-button skin="primary">Click me</pkt-button>
```

### Elements (CDN)

No build step. Load the CSS and one script per component:

```html
<link href="https://punkt-cdn.oslo.kommune.no/20/css/pkt.min.css" rel="stylesheet" />
<script src="https://punkt-cdn.oslo.kommune.no/20/elements/pkt-button.js" type="module"></script>
```

Then set up CSP: [csp.md](csp.md).

## Package and file names

Each component file starts with a line such as `**React:** PktButton · **Elements:** <pkt-button>`. The imports follow one pattern:

| Package        | Pattern                                                                                       |
| -------------- | --------------------------------------------------------------------------------------------- |
| React          | `import { PktButton } from '@oslokommune/punkt-react'`                                        |
| Elements (npm) | `import '@oslokommune/punkt-elements/dist/pkt-button.js'` registers `<pkt-button>`            |
| Elements (CDN) | `<script src="https://punkt-cdn.oslo.kommune.no/20/elements/pkt-button.js" type="module">`    |

Exceptions:

| Component                     | Exception                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------- |
| Accordion, Tabs               | `pkt-accordion.js` also registers `<pkt-accordion-item>`, `pkt-tabs.js` `<pkt-tab-item>`    |
| Checkbox Group, Radio Group   | `pkt-checkbox-group.js` also registers `<pkt-checkbox>`, `pkt-radio-group.js` `<pkt-radiobutton>` |
| Footer                        | `pkt-footer.js` registers both `<pkt-footer>` and `<pkt-footer-simple>`                     |
| Switch                        | Not its own component: `PktCheckbox isSwitch` / `<pkt-checkbox isSwitch>`                   |
| Stepper, Table                | React only. Table also works as plain HTML with CSS classes                                 |
| Back link, Link card          | React `PktBackLink`, `PktLinkCard`; Elements `<pkt-backlink>`, `<pkt-linkcard>`             |
