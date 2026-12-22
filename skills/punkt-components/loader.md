# Loader

Loading animation while content is fetched or processed. Standalone, or wrapped around content that shows when loading is done.

**React:** `PktLoader` · **Elements:** `<pkt-loader>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)           | Attribute (Elements)     | Type                                  | Default     | Description                                                                          |
| ---------------------- | ------------------------ | ------------------------------------- | ----------- | ------------------------------------------------------------------------------------ |
| `isLoading`            | `is-loading`             | boolean                               | `true`      | Loading. `false` shows the slotted content. Elements: `is-loading="false"` works     |
| `message`              | `message`                | string                                | —           | Text below the animation                                                             |
| `size`                 | `size`                   | `"small"` \| `"medium"` \| `"large"`  | `"medium"`  | `small` inline, `large` for a page or section                                        |
| `variant`              | `variant`                | `"rainbow"` \| `"blue"` \| `"shapes"` | `"rainbow"` | Animation: multi-colour, blue, or geometric shapes                                   |
| `delay`                | `delay`                  | number                                | `0`         | Milliseconds before it shows, to avoid a flash on fast loads                         |
| `seasonal`             | `seasonal`               | boolean \| season list                | `false`     | Seasonal animation instead of the variant. See [Seasonal loaders](#seasonal-loaders) |
| `inline`               | `inline`                 | boolean                               | `false`     | Flows with the page content                                                          |
| `loadingAnimationPath` | `loading-animation-path` | string                                | Punkt CDN   | Where the animations are loaded from                                                 |

Deprecated: Elements attributes `isloading` and `loadinganimationpath` → `is-loading` and `loading-animation-path`.

## Seasonal loaders

Source: [Loader](https://punkt.oslo.kommune.no/latest/komponenter-og-maler/komponenter/loader/).

With `seasonal`, the loader replaces the variant with a seasonal animation during set periods of the year, and shows the variant the rest of the year. Off when `seasonal` is not set.

| Season (`TPktLoaderSeason`) | Period               | Animation |
| --------------------------- | -------------------- | --------- |
| `winter`                    | 1 December–6 January | `snowman` |

- **`true` or a list:** `true` turns on every season, including seasons added in later versions. A list (`['winter']`) turns on only those. Elements: the attribute is a space-separated list (`seasonal="winter"`), an empty attribute turns on every season, `"false"` turns it off, and unknown seasons are ignored.
- **Inline always shows the variant.** A seasonal loader would make a line of text or a button taller.
- **Bigger:** the seasonal animation is 1.5 times the height of the spinner at the same `size`. Check the layout where it is used.
- **Test it** by adding `?pkt-season=winter` to the page URL, or `?pkt-season=none` to see the variant during a season. The parameter only forces seasons that are turned on.
- **Reduced motion:** with `prefers-reduced-motion`, the seasonal animation pauses on a still frame. The variants keep spinning.
- **Date:** the season comes from the date on the user's device. With React server rendering, the server's date is used for the first render.
- **HTML recipe:** the Astro recipe works out the season when the page renders. On a static page that is the build date, `?pkt-season=` has no effect, and the animation does not pause for reduced motion. Use React or Elements if that matters.
- **When to use:** only where a playful loader fits. Not in services where the user may be in a difficult situation, such as barnevern, sosialhjelp, or messages about errors and loss. The animation is decorative and hidden from screen readers.

## Slots

| Slot    | Description                        |
| ------- | ---------------------------------- |
| default | Content shown when loading is done |

## Examples

```jsx
<PktLoader isLoading={isLoading} delay={300} message="Henter saker …">
  <CaseList cases={cases} />
</PktLoader>

<PktLoader size="small" variant="blue" inline />

<PktLoader seasonal />
<PktLoader seasonal={['winter']} />
```

```html
<pkt-loader is-loading="false">
  <div>Shown because loading is done</div>
</pkt-loader>
```
