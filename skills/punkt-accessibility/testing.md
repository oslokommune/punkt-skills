# Testing

Source: [Testverktøy](https://punkt.oslo.kommune.no/latest/universell-utforming/testverktoy/). Automated tools find only about 30% of issues, so always do all five kinds of testing below.

## 1. Automated

- **In code and CI:** `@axe-core/playwright` on rendered pages, `jest-axe` in unit tests. `eslint-plugin-jsx-a11y` in React projects.
- **In the browser:** Silktide, Punkt's favourite, which also simulates a screen reader and disabilities.
- **Quick check of a running page:** `npx @axe-core/cli http://localhost:3000`.

axe lists every `pkt-select` under *needs review* for colour contrast. The chevron is a background gradient, so axe can't work out the background. The text uses the same input tokens as `pkt-textinput`, which axe passes, so treat it as a pass.

Siteimprove follows the approach UU-tilsynet uses, so it's useful before an audit.

For JSDOM tests of Elements, wait for rendering with `await customElements.whenDefined('pkt-textinput')`. Mock the `HTMLDialogElement` methods when testing modals.

## 2. Keyboard

Go through every flow with Tab, Shift+Tab, Enter, Space, the arrow keys and Esc. Focus is always visible, the order is logical, nothing is unreachable or trapped, and focus lands sensibly before, during and after each action.

## 3. Screen readers

At minimum VoiceOver on Safari (Mac) and on iOS. Where possible also NVDA or JAWS on Windows, since screen readers behave differently. Check reading order, that nothing important is skipped, and that names, roles and states are announced.

## 4. Visual, zoom and devices

- Zoom to 200% and 400%, and check at 320px width.
- Test iOS and Android, phone and tablet, portrait and landscape, and Chrome, Firefox, Edge and Safari.
- Check contrast with Punkt's [kontrastsjekker](https://punkt.oslo.kommune.no/latest/universell-utforming/kontrastsjekker/), and colour blindness with Color Oracle.
- Compare spacing, colours and layout with the design sketches.

## 5. Users

Test with people who use screen readers, keyboard-only navigation and other assistive technology. Punkt stresses this as the most important kind of testing.
