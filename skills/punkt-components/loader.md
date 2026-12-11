# Loader

Loading animation while content is fetched or processed. Standalone, or wrapped around content that shows when loading is done.

**React:** `PktLoader` · **Elements:** `<pkt-loader>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)           | Attribute (Elements)     | Type                                  | Default     | Description                                                       |
| ---------------------- | ------------------------ | ------------------------------------- | ----------- | ----------------------------------------------------------------- |
| `isLoading`            | `is-loading`             | boolean                               | `true`      | Loading. `false` shows the slotted content. Elements: `is-loading="false"` works |
| `message`              | `message`                | string                                | —           | Text below the animation                                          |
| `size`                 | `size`                   | `"small"` \| `"medium"` \| `"large"`  | `"medium"`  | `small` inline, `large` for a page or section                     |
| `variant`              | `variant`                | `"rainbow"` \| `"blue"` \| `"shapes"` | `"rainbow"` | Animation: multi-colour, blue, or geometric shapes                |
| `delay`                | `delay`                  | number                                | `0`         | Milliseconds before it shows, to avoid a flash on fast loads      |
| `inline`               | `inline`                 | boolean                               | `false`     | Flows with the page content                                       |
| `loadingAnimationPath` | `loading-animation-path` | string                                | Punkt CDN   | Where the animations are loaded from                              |

Deprecated: Elements attributes `isloading` and `loadinganimationpath` → `is-loading` and `loading-animation-path`.

## Slots

| Slot    | Description                       |
| ------- | --------------------------------- |
| default | Content shown when loading is done |

## Examples

```jsx
<PktLoader isLoading={isLoading} delay={300} message="Henter saker …">
  <CaseList cases={cases} />
</PktLoader>

<PktLoader size="small" variant="blue" inline />
```

```html
<pkt-loader is-loading="false">
  <div>Shown because loading is done</div>
</pkt-loader>
```
