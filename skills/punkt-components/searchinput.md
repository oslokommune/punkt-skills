# Search Input

A search field with optional suggestions, as a local in-page search or a full-width site search. For most search fields, [Text Input](textinput.md) with `type="search"` is simpler: use Search Input only for built-in suggestions or the `global` look.

**React:** `PktSearchInput` · **Elements:** `<pkt-searchinput>` · **Dark mode:** yes

| Appearance          | Use                                         |
| ------------------- | ------------------------------------------- |
| `local` (default)   | In-page search with a search icon           |
| `local-with-button` | In-page search with a visible search button |
| `global`            | Full-width bar for site-wide search         |

## Props / Attributes

| Prop (React)  | Attribute (Elements) | Type                                             | Default    | Description                                                                                          |
| ------------- | -------------------- | ------------------------------------------------ | ---------- | ---------------------------------------------------------------------------------------------------- |
| `id`          | `id`                 | string                                           | —          | Unique id. Required in React; Elements generates one                                                 |
| `name`        | `name`               | string                                           | `id`       | Form field name                                                                                      |
| `label`       | `label`              | string                                           | —          | Label above the field, and the screen reader text of the search button. Without it, set `aria-label` |
| `appearance`  | `appearance`         | `"local"` \| `"local-with-button"` \| `"global"` | `"local"`  | Look                                                                                                 |
| `value`       | `value`              | string                                           | —          | Text in the field. A changed `value` is shown in the field                                           |
| `suggestions` | `suggestions`        | array, see below                                 | —          | Suggestions listed under the field. In Elements, set it as a JavaScript property                     |
| `action`      | `action`             | string                                           | —          | URL the search is sent to. Makes the component a form, sent with Enter or the search button          |
| `method`      | `method`             | `"get"` \| `"post"` \| `"dialog"`                | —          | Form method when `action` is set                                                                     |
| `inputSize`   | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"`            | `"medium"` | Field height                                                                                         |
| `fullwidth`   | `fullwidth`          | boolean                                          | `false`    | Full width                                                                                           |
| `disabled`    | `disabled`           | boolean                                          | `false`    | Disables the field and the button                                                                    |
| `strings`     | `strings`            | `TPktStringsOverride`                            | —          | Overrides this component's text ([strings.md](strings.md))                                           |

Deprecated: `placeholder` (default `"Søk…"`) → `strings={{ searchinput: { placeholder } }}` ([strings.md](strings.md)).

A suggestion:

```ts
{
  title?: string           // React also takes JSX
  text?: string            // React also takes JSX
  href?: string            // Renders the row as a link
  nonInteractive?: boolean // Plain row, such as «Ingen resultater». Ignored when href is set
  onClick?: () => void     // React only: called instead of onSuggestionClick
}
```

## Events

The Elements events have a `pkt-` prefix, unlike most Punkt events.

| Event (React)       | Event (Elements)       | Description                                                                                                                              |
| ------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `onChange`          | `input`                | Each keystroke. The text is in `event.target.value`                                                                                      |
| `onSearch`          | `pkt-search`           | The user searched with Enter or the search button. React: the text. Elements: `event.detail.value`                                       |
| `onSuggestionClick` | `pkt-suggestion-click` | A suggestion was chosen. React: its index, unless the suggestion has its own `onClick`. Elements: `event.detail.index` and `.suggestion` |

With `action`, the form is sent after the search event. In React, passing `onSearch` stops it. In Elements, call `preventDefault()` on `pkt-search` to stop it. `preventDefault()` on `pkt-suggestion-click` stops the navigation of a suggestion with `href`.

## Example

```jsx
<PktSearchInput
  id="city-search"
  label="Søk etter by"
  value={query}
  onChange={(event) => setQuery(event.target.value)}
  suggestions={cities.map((city) => ({ title: city.name, text: city.description }))}
  onSuggestionClick={(index) => chooseCity(cities[index])}
  onSearch={(value) => search(value)}
/>

<PktSearchInput id="site-search" label="Søk på nettstedet" appearance="global" action="/sok" fullwidth />
```

```html
<pkt-searchinput id="city-search" label="Søk etter by"></pkt-searchinput>
<script type="module">
  const search = document.getElementById('city-search')
  search.suggestions = [{ title: 'Oslo', text: 'Hovedstaden i Norge' }]
  search.addEventListener('pkt-search', (event) => handleSearch(event.detail.value))
  search.addEventListener('pkt-suggestion-click', (event) => chooseCity(event.detail.suggestion))
</script>
```
