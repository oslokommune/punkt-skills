# Hooks

Shared hooks in `packages/react/src/hooks/`. Use them instead of writing your own version.

| Hook | Purpose |
| --- | --- |
| `useGeneratedId(id?)` | Returns `id`, or an id from `useId` that matches between server and client and is safe in CSS selectors |
| `useElementWidth(ref, fallbackWidth?)` | Element width from a `ResizeObserver`. On the server and during hydration it returns `fallbackWidth` or `Infinity`, so breakpoint checks render the desktop layout and hydration matches. |
| `useScrollLock(locked)` | Locks body scroll through the shared, reference-counted lock in `shared-utils/scroll-lock`, so it coexists with other overlays |
| `useOwnerForm(ref, formId?)` | The `<form>` a control belongs to ([form owner](../punkt-elements-dev/cross-framework.md#form-owner)) |
| `usePopupPosition(open, anchorRef, popupRef, options?)` | Positions a dropdown and closes it when another opens ([dropdowns](../punkt-elements-dev/cross-framework.md#dropdowns-positioning-and-escape)) |
| `usePktStrings(namespaces, strings)` | UI text from the catalogue ([UI strings](../punkt-elements-dev/cross-framework.md#ui-strings)) |
| `useOptionGroupField(…)` | Form-field behaviour of radio and checkbox groups ([compound-components.md](compound-components.md#option-groups)) |
| `useFocusModality(forwardedRef?)` | Sets `data-navtype="pointer"` on the wrapper when focus came from a pointer, so CSS can tone down click focus. Spread the return value onto the wrapper element. |
| `useHeaderChrome(options)` | Layout, position and scroll behaviour of `PktHeaderGlobal` and `PktHeaderService` |

## usePopupPosition

```tsx
usePopupPosition(isOpen, anchorRef, listboxRef, { matchWidth: true, onOtherPopupOpen: closeAndProcessInput })
```

`anchorRef` is the box the popup attaches to, usually the field's container. `matchWidth` gives the popup the anchor's width. The hook runs in a layout effect, so call it before any layout effect that scrolls or focuses inside the popup.

## useOwnerForm

Composite form components that render their own hidden input and listen for the form's `reset` or `submit` find the form with this hook, and pass `form` on to the hidden input:

```tsx
const ownerForm = useOwnerForm(wrapperRef, form)

useEffect(() => {
  if (!ownerForm) return
  ownerForm.addEventListener('reset', handleReset)
  return () => ownerForm.removeEventListener('reset', handleReset)
}, [ownerForm])

<input type="hidden" name={name} form={form} value={value} />
```
