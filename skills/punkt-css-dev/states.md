# States

Hover, focus, active and disabled styles, the forced-state classes that go with them, and focus indicators.

## Contents

- Forced-state classes
- Focus indicators
- Disabled
- Avoid naming other components in `:not()`

## Forced-state classes

Every state pseudo-class has a forced modifier class **in the same selector list**, so docs, demos and screenshots can show the state without a mouse or keyboard. From `base/_link.scss`:

```scss
&:hover,
&.pkt-link--hover {
  color: var(--pkt-color-text-action-active);
  text-decoration: underline;
}

&:focus-visible,
&.pkt-link--focus {
  box-shadow:
    0px 0px 0px 0.125rem var(--pkt-color-text-action-active),
    0px 0px 0px 0.375rem var(--pkt-color-border-states-focus);
  outline: none;
  color: var(--pkt-color-text-action-active);
}
```

| Pseudo-class                                | Forced class |
| ------------------------------------------- | ------------ |
| `:hover`                                    | `--hover`    |
| `:focus`, `:focus-visible`, `:focus-within` | `--focus`    |
| `:active`                                   | `--active`   |
| `:visited`                                  | `--visited`  |

Rules:

- The class is built from the element class of the compound that carries the pseudo-class, with any modifier stripped: `&--error[type='checkbox']:hover` on `.pkt-input-check__input-checkbox` gets `&--error[type='checkbox'].pkt-input-check__input-checkbox--hover`. A bare `a` uses `pkt-link--*`.
- A negated state keeps its specificity with `:where()`: `&:focus-visible:not(:active), &.pkt-x--focus:not(:active):where(:not(.pkt-x--active))`. A plain `:not(.pkt-x--active)` adds a class and can beat later rules.
- Never put `:has()` in a selector list with the pseudo selector. Browsers without `:has()` (old iPads) drop the whole list, real state included.
- Skip rules that only reset (`:focus { outline: none }`): there is no visible state to force.

Consumers put the class on every element that would match: a container with a `:focus-within` rule needs its own `--focus` (`pkt-input__container--focus` next to `pkt-input--focus`).

## Focus indicators

Visible focus styles go on `:focus-visible`; `:focus` is only for resets. A clicked link or tab keeps focus, so a `:focus` style would stay after the click. The purple `border-states-focus` is reserved for this: never use it, or `brand-purple-1000`, for anything else.

- **Controls** (button, input, checkbox, combobox, listbox, tag, tabs, accordion) use an outline:

  ```scss
  // elements/_checkbox-radio.scss
  &[type='checkbox']:focus-visible,
  &[type='checkbox'].pkt-input-check__input-checkbox--focus {
    outline: 4px solid var(--pkt-color-border-states-focus);
    outline-offset: 0;
  }
  ```

- **Links, the card link and the radio** use the double ring: an inner `0.125rem` ring (link `text-action-active`, card `border-states-hover`, radio `input-border-active`), an outer `0.375rem` ring in `border-states-focus`, and `outline: none` (see the link excerpt above).

A container's focus style follows the same rule. Chrome and Firefox on Windows focus a checkbox on mouse click and Safari doesn't, so a `:focus-within` border stays after a click in some browsers only. Use `:has(:focus-visible)`, and keep `:focus-within` inside `@supports not selector(:has(*))` for browsers without `:has()` (see `.pkt-input-check__input--tile`).

## Disabled

Native controls use `:disabled`. Elements that can't be natively disabled carry `[data-disabled]`, as the button does for `a.pkt-btn` and `div.pkt-btn`:

```scss
// elements/_button.scss
&:disabled,
&[disabled],
&[data-disabled] {
  background-color: var(--pkt-color-button-background-disabled);
  color: var(--pkt-color-button-text-disabled);
  cursor: inherit;
  pointer-events: none;
}
```

## Avoid naming other components in `:not()`

Narrowing on the element's own state (`:not(:focus-visible)`) is fine. Naming other components to carve out exceptions is not:

```scss
// elements/_input.scss: existing, don't add more
&--small:not(:is(textarea, .pkt-timepicker__input, .pkt-datepicker__input)) { … }
```

The generic rule must then know every component built on it: add an input-based component and you have to edit `_input.scss` too. `base/_link.scss` does the same for the visited colour (`:not(.pkt-linkcard, .pkt-btn, .pkt-tabs__link)`). Prefer the inverse: make the generic rule opt-in through a modifier class the component applies.
