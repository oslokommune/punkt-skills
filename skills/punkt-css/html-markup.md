# HTML Markup Without React or Elements

For server-rendered sites (Twig, PHP, .NET, plain HTML) that use Punkt CSS without a JavaScript
framework. `@oslokommune/punkt-css` ships the markup the components render, so it doesn't have to be
copied from the browser.

## Where the markup is

| Path in the package | Contents |
|---|---|
| `dist/html/{component}/{example}.html` | Rendered examples, one file per variant |
| `dist/html/index.json` | List of components and examples |
| `dist/astro/*.astro` | The Astro components the examples are rendered from |

The examples are the same ones the Preview in the docs offers: the default setup, then each option
changed one at a time. `dist/html/alert/skin-warning.html` is the alert with `skin="warning"`.

The markup is tested against the React and Elements components on every pull request, so it is the
same markup those components produce.

Only components that work without JavaScript are included: alert, accordion, backlink, breadcrumbs,
button, card, checkbox, checkbox group, input wrapper, link, linkcard, loader, messagebox,
pagination, progressbar, radio group, radiobutton, select, tag, textarea and textinput. Interactive
components (combobox, datepicker, modal, tabs, header, footer and others) need Punkt Elements.
Pagination needs `hrefTemplate` to work without JavaScript: without it the pages are buttons, and
the page has to handle the clicks itself. Phoneinput needs JavaScript too, both for the country
picker and to combine the country code and number into the submitted value. For a phone field
without JavaScript, use textinput with `type="tel"` and `autocomplete="tel"`.

## Rules when writing the markup yourself

- **Keep every class and attribute**, including `role`, `aria-*` and `id`. They are part of the
  markup, not decoration.
- **Ids are explicit.** Every `id` in the examples is referenced by `for`, `aria-labelledby` or
  `aria-describedby`, which also points to the error message. Use your own unique ids, and keep
  the suffixes (`-label`, `-helptext`, `-error`, `-check-label`).
- **Texts like «Lukk» and «Må fylles ut»** come from Punkt's Norwegian strings. Translate them if
  the page is in another language.

## Icons need the pkt-icon element

Icons are `<pkt-icon name="…">` elements, also in plain HTML. Without JavaScript they are empty.
Load the icon element on the page:

```html
<script type="module" src="/path/to/@oslokommune/punkt-elements/dist/pkt-icon.js"></script>
```

or from a bundler:

```js
import '@oslokommune/punkt-elements/dist/pkt-icon.js'
```

Keep the `pkt-icon` class on the element, so the icon takes up its space before the script runs.

## Using the Astro components directly

An Astro site can import the components instead of copying the markup:

```astro
---
import Alert from '@oslokommune/punkt-css/dist/astro/Alert.astro'
import CheckboxGroup from '@oslokommune/punkt-css/dist/astro/CheckboxGroup.astro'
import Checkbox from '@oslokommune/punkt-css/dist/astro/Checkbox.astro'
---

<Alert skin="warning" title="Driftsmelding">Systemet er nede i kveld.</Alert>

<CheckboxGroup id="varsling" name="varsling" label="Hvordan vil du bli varslet?">
  <Checkbox id="varsling-epost" value="epost" label="E-post" />
  <Checkbox id="varsling-sms" value="sms" label="SMS" />
</CheckboxGroup>
```

Props have the same names and types as in Punkt React, because both use the shared prop types.
Texts are overridden with the same `strings` prop, for example
`strings={{ forms: { optional: 'Optional' } }}`. Props that need JavaScript, like `delay` on the
loader, `renderLink` and event handlers, are left out. Groups pass `name`, `hasTile`, `hasError` and
`disabled` on to their checkboxes and radio buttons, like in React. The page still needs the
`pkt-icon` element for icons. The Astro extension for VS Code (`astro-build.astro-vscode`) checks
the props as you type.

Slot content, `helptext` and `errorMessage` are rendered as HTML, like in Punkt Elements. The `text`
prop is plain text, so use the slot for links or emphasis. Escape anything the user typed before it
goes into HTML.
