# Hooks (shared utilities)

Available in `packages/react/src/hooks/`:

| Hook                                   | Purpose                                     |
| -------------------------------------- | ------------------------------------------- |
| `useElementWidth(ref, fallbackWidth?)` | ResizeObserver-based element width tracking. On the server and during hydration it returns `fallbackWidth` or `Infinity`, so breakpoint checks render the desktop layout and hydration matches; right after hydration it switches to the measured width |
| `useGeneratedId(id?)`                  | Returns `id`, or a `useId`-based id that matches between server and client and is safe in CSS selectors |
| `useScrollLock(locked)`                | iOS-safe body scroll locking                |
| `useOwnerForm(ref, formId?)`           | Resolves the `<form>` a control belongs to  |
| `usePopupPosition(open, anchorRef, popupRef, options?)` | Positions a dropdown with `position: fixed` while `open`, and closes it when another dropdown opens (see below) |

## `usePopupPosition`

Every dropdown (listbox, calendar, time picker) uses this hook, so it shows on top of the edges of
modals, cards and `overflow` containers and flips above the field near the bottom of the window. It
wraps `autoPositionPopup` from `shared-utils/popup-position`, which Elements calls directly. The
popup stays where it is in the DOM. `anchorRef` is the box the popup attaches to, usually the field's
container. Options: `matchWidth` gives the popup the anchor's width, and `onOtherPopupOpen` is
called when another Punkt dropdown opens. Pass the component's quiet close there (no refocusing),
the same one an outside click uses, so only one dropdown is open at a time. The hook runs in a
layout effect, so call it before any layout effect that scrolls or focuses inside the popup.

```tsx
usePopupPosition(isOpen, anchorRef, listboxRef, { matchWidth: true, onOtherPopupOpen: closeAndProcessInput })
```

A dropdown that closes on Escape calls `preventDefault()` and `stopPropagation()`, so a surrounding
modal stays open. A listener on `document` for that Escape uses the capture phase, so it runs before
the modal's own listeners.

## `useOwnerForm`

Composite form components (combobox, timepicker, fileupload) render their own hidden input and
listen for the form's `reset`/`submit` events. They must not use `closest('form')` for that — a
control linked with the `form` attribute sits outside the form it belongs to.

```tsx
const ownerForm = useOwnerForm(wrapperRef, form)

useEffect(() => {
  if (!ownerForm) return
  ownerForm.addEventListener('reset', handleReset)
  return () => ownerForm.removeEventListener('reset', handleReset)
}, [ownerForm])
```

Pass `form` through to the hidden input that carries the value, so the browser submits it with the
right form:

```tsx
<input type="hidden" name={name} form={form} value={value} />
```

Simple components (textinput, textarea, checkbox, radio, select) need nothing extra — they spread
`...props` onto a native control, so `form` reaches it already.
