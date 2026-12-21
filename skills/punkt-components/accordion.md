# Accordion

Rows that open and close, so users can scan a lot of information and open only what they need. Titles must say what is behind each row. Don't use it when everything must be read together.

**React:** `PktAccordion` + `PktAccordionItem` · **Elements:** `<pkt-accordion>` + `<pkt-accordion-item>` · **Dark mode:** yes, except the `beige` and `blue` skins

## Contents

- Skins and indicator
- Props / Attributes
- Events
- Slots
- One row open at a time
- Examples

## Skins and indicator

| Skin                   | Description                          |
| ---------------------- | ------------------------------------ |
| `borderless` (default) | Plain background                     |
| `outlined`             | Border on the rows                   |
| `gray`                 | Alternating gray rows                |
| `beige`                | Alternating beige rows, light only   |
| `blue`                 | Alternating blue rows, light only    |
| `plus-minus`           | Shows plus and minus as the icon     |

`beige` and `blue` have no dark variant: React and Elements set `data-mode="light"` on each row, so it keeps its light colours in dark mode. With plain CSS, add `data-mode="light"` to each `.pkt-accordion-item` yourself.

The icon is a chevron that turns when the row opens. `indicator="plus-minus"` shows plus when closed and minus when open, in any skin. Set it on the accordion for every item, or on one item to override. With plain CSS, put both icons in the summary instead of the chevron:

```html
<summary class="pkt-accordion-item__title">
  Title
  <pkt-icon name="plus-sign" class="pkt-accordion-item__icon pkt-accordion-item__icon--plus" aria-hidden="true"></pkt-icon>
  <pkt-icon name="minus-sign" class="pkt-accordion-item__icon pkt-accordion-item__icon--minus" aria-hidden="true"></pkt-icon>
</summary>
```

## Props / Attributes

### PktAccordion

| Prop (React)     | Attribute (Elements) | Type                                                                                 | Default        | Description                                      |
| ---------------- | -------------------- | ------------------------------------------------------------------------------------ | -------------- | ------------------------------------------------ |
| `skin`           | `skin`               | `"borderless"` \| `"outlined"` \| `"gray"` \| `"beige"` \| `"blue"` \| `"plus-minus"` | `"borderless"` | Visual style                                     |
| `compact`        | `compact`            | boolean                                                                              | `false`        | Less padding, for accordions among many elements |
| `indicator`      | `indicator`          | `"chevron"` \| `"plus-minus"`                                                        | —              | Open/closed icon; chevron when unset             |
| `ariaLabelledBy` | `aria-labelledby`    | string                                                                               | —              | `id` of the heading that names the accordion. The accordion becomes a `group` |
| `name`           | `name`               | string                                                                               | —              | Group name passed to the items                   |

### PktAccordionItem

| Prop (React)  | Attribute (Elements) | Type                          | Default      | Description                                      |
| ------------- | -------------------- | ----------------------------- | ------------ | ------------------------------------------------ |
| `id`          | `id`                 | string                        | **required** | Unique id                                        |
| `title`       | `title`              | string (React: also JSX)      | **required** | Title in the row summary                         |
| `defaultOpen` | `defaultOpen`        | boolean                       | `false`      | Open on first render                             |
| `isOpen`      | `isOpen`             | boolean                       | —            | Controlled open state                            |
| `name`        | `name`               | string                        | —            | Group name; inherited from the accordion         |
| `indicator`   | `indicator`          | `"chevron"` \| `"plus-minus"` | —            | Overrides the accordion's `indicator`            |

## Events

| Event (React) | Event (Elements) | Description                                    |
| ------------- | ---------------- | ---------------------------------------------- |
| `onClick`     | `click`          | The item summary was clicked                   |
| `onToggle`    | —                | React only: the item opened or closed          |

## Slots

| Component        | Slot    | Description                          |
| ---------------- | ------- | ------------------------------------ |
| PktAccordion     | default | Accordion items                      |
| PktAccordionItem | default | Content shown when the item is open  |

## One row open at a time

Items with the same `name` are rendered as `<details name>`, which browsers that support it treat as exclusive: opening one closes the others. Older browsers ignore it. To guarantee one open row everywhere, control `isOpen` from your own state. In Elements, also call `preventDefault()` in the click handler, so the native toggle doesn't fight the controlled state:

```jsx
const [openId, setOpenId] = useState('')

<PktAccordion compact>
  {items.map((item) => (
    <PktAccordionItem
      key={item.id}
      id={item.id}
      title={item.title}
      isOpen={openId === item.id}
      onClick={() => setOpenId(openId === item.id ? '' : item.id)}
    >
      {item.content}
    </PktAccordionItem>
  ))}
</PktAccordion>
```

```ts
// Lit
html`<pkt-accordion>
  ${this.items.map(
    (item) => html`<pkt-accordion-item
      id=${item.id}
      title=${item.title}
      .isOpen=${this.openId === item.id}
      @click=${(e: MouseEvent) => {
        e.preventDefault()
        this.openId = this.openId === item.id ? '' : item.id
      }}
    >
      <p>${item.content}</p>
    </pkt-accordion-item>`,
  )}
</pkt-accordion>`
```

## Examples

```jsx
<PktAccordion skin="outlined" ariaLabelledBy="faq-heading">
  <PktAccordionItem id="faq-1" title="Hvem kan søke?">
    Alle som bor i Oslo kommune.
  </PktAccordionItem>
  <PktAccordionItem id="faq-2" title="Hva koster det?">
    Det er gratis å søke.
  </PktAccordionItem>
</PktAccordion>
```

```html
<pkt-accordion skin="outlined" aria-labelledby="faq-heading">
  <pkt-accordion-item id="faq-1" title="Hvem kan søke?">
    <p>Alle som bor i Oslo kommune.</p>
  </pkt-accordion-item>
</pkt-accordion>
```
