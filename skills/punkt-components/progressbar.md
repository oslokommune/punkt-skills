# Progress bar

Shows how far a process has come (upload, steps done) with `role="progressbar"`, or a static measurement such as storage used with `role="meter"`.

**React:** `PktProgressbar` · **Elements:** `<pkt-progressbar>` · **Dark mode:** yes

## Props / Attributes

| Prop (React)      | Attribute (Elements) | Type                                                    | Default         | Description                                                    |
| ----------------- | -------------------- | ------------------------------------------------------- | --------------- | -------------------------------------------------------------- |
| `valueCurrent`    | `valueCurrent`       | number                                                  | **required**    | Current value                                                  |
| `valueMin`        | `valueMin`           | number                                                  | `0`             | Minimum                                                        |
| `valueMax`        | `valueMax`           | number                                                  | `100`           | Maximum                                                        |
| `title`           | `title`              | string                                                  | —               | Title above the bar                                            |
| `titlePosition`   | `titlePosition`      | `"left"` \| `"center"`                                  | `"left"`        | Title alignment                                                |
| `skin`            | `skin`               | `"dark-blue"` \| `"light-blue"` \| `"green"` \| `"red"` | `"dark-blue"`   | Colour. `dark-blue` follows the primary button colour, so it is light blue in dark mode |
| `statusType`      | `statusType`         | `"none"` \| `"percentage"` \| `"fraction"`              | `"none"`        | Progress as text: none, a percentage, or a fraction ("3 av 10") |
| `statusPlacement` | `statusPlacement`    | `"following"` \| `"left"` \| `"center"`                 | `"following"`   | Where the status text sits                                     |
| `role`            | `role`               | `"progressbar"` \| `"meter"`                            | `"progressbar"` | Progress towards completion, or a static measurement           |
| `ariaLabel`       | `ariaLabel`          | string                                                  | —               | Accessible name, when there is no title                        |
| `ariaLabelledby`  | `ariaLabelledby`     | string                                                  | —               | `id` of the element that names the bar                         |
| `ariaValueText`   | `ariaValueText`      | string                                                  | —               | Readable value, for example "3 av 10 steg fullført"            |
| `ariaLive`        | `ariaLive`           | `"off"` \| `"polite"` \| `"assertive"`                  | `"polite"`      | How updates are announced                                      |
| `id`              | `id`                 | string                                                  | —               | Unique id                                                      |

## Examples

```jsx
<PktProgressbar title="Steg fullført" valueCurrent={3} valueMax={10} statusType="fraction" skin="green" />

<PktProgressbar title="Lagring brukt" role="meter" valueCurrent={80} skin="red" ariaValueText="80 % brukt" />
```

```html
<pkt-progressbar title="Opplasting" valueCurrent="65" statusType="percentage"></pkt-progressbar>
```
