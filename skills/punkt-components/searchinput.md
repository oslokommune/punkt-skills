# Search Input

A search field with optional suggestions, as a local in-page search or a full-width site search. For most search fields, [Text Input](textinput.md) with `type="search"` is simpler: use Search Input only for built-in suggestions or the `global` look.

**React:** `PktSearchInput` · **Elements:** `<pkt-searchinput>` · **Dark mode:** yes

| Appearance          | Use                                        |
| ------------------- | ------------------------------------------ |
| `local` (default)   | In-page search with a search icon          |
| `local-with-button` | In-page search with a visible search button |
| `global`            | Full-width bar for site-wide search        |

## Props / Attributes

| Prop (React)  | Attribute (Elements) | Type                                                     | Default      | Description                                   |
| ------------- | -------------------- | -------------------------------------------------------- | ------------ | --------------------------------------------- |
| `id`          | `id`                 | string                                                   | **required** | Unique id                                     |
| `name`        | `name`               | string                                                   | —            | Form field name                               |
| `label`       | `label`              | string                                                   | —            | Label                                         |
| `appearance`  | `appearance`         | `"local"` \| `"local-with-button"` \| `"global"`         | `"local"`    | Look                                          |
| `value`       | `value`              | string                                                   | —            | Value                                         |
| `suggestions` | `suggestions`        | `Array<{ title?: string, text?: string, href?: string, nonInteractive?: boolean }>` | `[]` | Suggestions in a dropdown. With `href` a suggestion is a link; `nonInteractive` makes a plain row such as "Ingen resultater". React also takes JSX in `title` and `text`, and an `onClick` per suggestion |
| `action`      | `action`             | string                                                   | —            | Form action URL                               |
| `method`      | `method`             | `"get"` \| `"post"` \| `"dialog"`                        | —            | Form method                                   |
| `inputSize`   | `input-size`         | `"xsmall"` \| `"small"` \| `"medium"`                    | `"medium"`   | Field height                                  |
| `fullwidth`   | `fullwidth`          | boolean                                                  | `false`      | Full width                                    |
| `disabled`    | `disabled`           | boolean                                                  | `false`      | Disables the field                            |

Deprecated: `placeholder` → `strings={{ searchinput: { placeholder } }}` ([strings.md](strings.md)).

## Events

The Elements events have a `pkt-` prefix, unlike most Punkt events.

| Event (React)       | Event (Elements)       | Description                                                                       |
| ------------------- | ---------------------- | --------------------------------------------------------------------------------- |
| `onChange`          | —                      | React: the text changed (a `ChangeEvent`)                                         |
| `onSearch`          | `pkt-search`           | The user submitted. React: the value. Elements: `detail.value`                    |
| `onSuggestionClick` | `pkt-suggestion-click` | A suggestion was clicked. React: its index. Elements: `detail.index`, `detail.suggestion` |

## Example

```jsx
<PktSearchInput
  id="city-search"
  name="q"
  label="Søk etter bydel"
  suggestions={matches.map((m) => ({ title: m.name, href: `/bydeler/${m.slug}` }))}
  onChange={(e) => setQuery(e.target.value)}
  onSearch={(value) => search(value)}
/>
```

```html
<pkt-searchinput id="site-search" appearance="global" fullwidth></pkt-searchinput>
<script>
  document.querySelector('#site-search').addEventListener('pkt-search', (e) => search(e.detail.value))
</script>
```
