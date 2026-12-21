# Modal

A dialog or side drawer over the page, for confirmations, focused tasks or detail without leaving the page. Built on the native `<dialog>`: it traps focus and closes with Escape. When to use a modal at all: [choosing-components.md](../punkt-ux-design/choosing-components.md).

**React:** `PktModal` · **Elements:** `<pkt-modal>` · **Dark mode:** yes

## Contents

- Props / Attributes
- Events
- Open and close: pick one way
- Older browsers
- Testing
- Examples

## Props / Attributes

| Prop (React)           | Attribute (Elements)   | Type                                                    | Default    | Description                                                           |
| ---------------------- | ---------------------- | ------------------------------------------------------- | ---------- | --------------------------------------------------------------------- |
| `open`                 | `open`                 | boolean                                                 | `false`    | Opens and closes the modal                                            |
| `headingText`          | `headingtext`          | string                                                  | —          | Heading. It names the dialog (`aria-labelledby`)                      |
| `headingIconName`      | `headingiconname`      | string                                                  | —          | Decorative icon before the heading. Needs `headingText`               |
| `headingIconPath`      | `headingiconpath`      | string                                                  | —          | Own path for that icon                                                |
| `size`                 | `size`                 | `"small"` \| `"medium"` \| `"large"` \| `"fit-content"` | `"medium"` | `small` for short confirmations; `fit-content` shrinks to the content |
| `variant`              | `variant`              | `"dialog"` \| `"drawer"`                                | `"dialog"` | Centred dialog or side drawer                                         |
| `drawerPosition`       | `drawerposition`       | `"left"` \| `"right"`                                   | `"right"`  | Drawer side                                                           |
| `closeOnBackdropClick` | `closeonbackdropclick` | boolean                                                 | `false`    | Closes on a click on the backdrop                                     |
| `hideCloseButton`      | `hideclosebutton`      | boolean                                                 | `false`    | Hides the close button. Then give another way to close                |
| `closeButtonSkin`      | `closebuttonskin`      | `"blue"` \| `"yellow-filled"`                           | `"blue"`   | Close button style                                                    |
| `transparentBackdrop`  | `transparentbackdrop`  | boolean                                                 | `false`    | Transparent backdrop                                                  |
| `removePadding`        | `removepadding`        | boolean                                                 | `false`    | No padding around the content                                         |

Put 1 to 3 buttons in a `<div class="pkt-modal__btn-wrapper">` inside the modal. Dropdowns from combobox, datepicker, timepicker and phone input show on top of the modal's edges; see [forms.md](forms.md#dropdowns-in-modals-cards-and-scroll-containers).

## Events

| Event (React) | Event (Elements) | Description                                                                                            |
| ------------- | ---------------- | ------------------------------------------------------------------------------------------------------ |
| `onClose`     | `close`          | Fires once when the modal closes: close button, Escape, backdrop click, `close()` or `open` turned off |
| —             | `showModal`      | Elements only: the modal opened, from the `open` attribute or `showModal()`                            |

The Elements `close` event bubbles, and so does `close` from a closable [Alert](alert.md) or [Messagebox](messagebox.md). A `close` listener on `pkt-modal` therefore also gets the `close` of an alert inside it. Check the target, or closing the alert closes the modal:

```js
modal.addEventListener('close', (event) => {
  if (event.target !== modal) return
  modalOpen = false
})
```

React's `onClose` fires only when the modal itself closes.

## Open and close: pick one way

1. **Declarative (recommended):** the `open` prop or attribute, plus `onClose` / `close` to update your state.
2. **Imperative:** `showModal()` and `close()`, on a `ref` in React or on the element in Elements.

Never mix them on one modal. If you set `open` and also call `showModal()`, your state goes out of sync.

Page scroll is locked while the modal is open, also when it is opened with `showModal()` on the dialog itself (the React `ref`). With stacked or nested modals, Escape closes only the one on top.

On close, the browser moves focus back to the element that opened the modal. To send focus somewhere else, such as a row the modal just created, move it in `onClose` / `close`. Focus moved before the modal closes is taken back.

## Older browsers

Safari before 15.4 has no `<dialog>`. Both React and Elements then load `dialog-polyfill` on their own, so `open`, `showModal()` and `close()` work there too. Other browsers never download it.

## Testing

jsdom has `HTMLDialogElement`, but not `showModal()`, `close()` or `::backdrop` ([jsdom#3294](https://github.com/jsdom/jsdom/issues/3294)), so opening and closing fails in jsdom-based unit tests. Mock them, or test the open/close flow in a real browser (Playwright, Cypress):

```ts
beforeEach(() => {
  HTMLDialogElement.prototype.showModal = vi.fn(function (this: HTMLDialogElement) {
    this.setAttribute('open', '')
  })
  HTMLDialogElement.prototype.close = vi.fn(function (this: HTMLDialogElement) {
    this.removeAttribute('open')
  })
})
```

Each instance generates its own ids, so don't select the heading or content by id. Use `.pkt-modal__headingText`, `.pkt-modal__content` or roles.

## Examples

```jsx
import { PktButton, PktModal } from '@oslokommune/punkt-react'

const [open, setOpen] = useState(false)

<PktButton onClick={() => setOpen(true)}>Slett saken</PktButton>
<PktModal open={open} headingText="Slette saken?" size="small" onClose={() => setOpen(false)}>
  <p>Du kan ikke angre dette.</p>
  <div className="pkt-modal__btn-wrapper">
    <PktButton color="red" onClick={handleDelete}>Slett</PktButton>
    <PktButton skin="tertiary" onClick={() => setOpen(false)}>Avbryt</PktButton>
  </div>
</PktModal>
```

```html
<pkt-modal id="filters" headingtext="Filtre" variant="drawer"></pkt-modal>
<script>
  const modal = document.querySelector('#filters')
  document.querySelector('#open-filters').addEventListener('click', () => modal.setAttribute('open', ''))
  modal.addEventListener('close', (event) => {
    if (event.target === modal) modal.removeAttribute('open')
  })
</script>
```
