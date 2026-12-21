# UU Checklists

Source: [Sjekklister for UU](https://punkt.oslo.kommune.no/latest/god-praksis/sjekkliste-uu/) (English summary). Report each item as ✅ pass / ❌ fail / ⚠️ not verified. Pick the checklist items that are relevant for the project you are currently working on. No need to check form accessibility for a project without any form elements.

## Contents

- 1. Tidlig sjekk: while designing and building
- 2. Siste sjekk: before merging a PR
- 3. Sjekk igjen: after fixes and updates

## 1. Tidlig sjekk: while designing and building

**Basics**

- [ ] Text zooms to 200 % without loss of content or function
- [ ] Colour is never the only carrier of information (text, icon or pattern too)
- [ ] Responsive; works in Chrome, Safari, Firefox and Edge

**Structure and semantics**

- [ ] Landmarks used: header, nav, main, footer, section, article, aside, form
- [ ] Headings in logical order, h1–h6 used correctly
- [ ] Semantic HTML; any non-native element choice is documented (e.g. in an issue)
- [ ] Custom components expose correct name, role and value
- [ ] ARIA only where necessary
- [ ] WAI-ARIA Authoring Practices patterns followed where they exist

**Keyboard and focus**

- [ ] All functionality works by keyboard, no keyboard traps
- [ ] Focus visible; tab order logical
- [ ] Focus alone never triggers a change of context
- [ ] "Hopp til hovedinnhold" skip link visible on focus and correctly placed
- [ ] Navigation, links and buttons behave as expected
- [ ] Dropdowns use `aria-expanded` (and `aria-haspopup` where relevant)
- [ ] Links and buttons have descriptive text or `aria-label`
- [ ] Clear visual focus, hover and active states

**Forms**

- [ ] Every field has a label linked via for/id
- [ ] Correct `type`, `autocomplete` and input purpose
- [ ] Related fields grouped with fieldset/legend (especially radios and checkboxes)
- [ ] Error messages specific and linked via `aria-describedby`
- [ ] Alternative input methods for e.g. dates and sliders
- [ ] Errors not indicated by colour alone

**Images**

- [ ] Meaningful images have alt text (or the option); decorative have empty alt / `aria-hidden`
- [ ] No images of text
- [ ] Meaningful images not added via CSS
- [ ] Images understandable in greyscale; complex images explained nearby

**Modals and overlays**

- [ ] Focus moves into the modal, is trapped, and returns on close
- [ ] Background not focusable, interactive or scrollable while open (test on mobile)
- [ ] Closable by keyboard (Esc)

**Tables**

- [ ] Header cells use `th` with correct `scope`
- [ ] `caption` when the table has a title

**Animation, motion and contrast**

- [ ] Users can pause/stop/hide motion; `prefers-reduced-motion` respected
- [ ] Nothing flashes more than 3 times per second

**Visual**

- [ ] Contrast meets WCAG AA
- [ ] Targets at least 24 × 24 px, or spaced apart (WCAG 2.5.8). 44 × 44 px where possible, especially primary actions and on touch screens (WCAG 2.5.5)
- [ ] Text over images has sufficient contrast

**Mobile and small screens**

- [ ] Inputs have labels and the right keyboard type
- [ ] Contrast holds on small screens
- [ ] Text scales via browser/OS settings without loss of function
- [ ] Tested with VoiceOver on iOS

**Screen reader and state**

- [ ] All significant elements focusable and read in logical order
- [ ] Focus starts in a sensible place after navigation/page change
- [ ] State changes announced (e.g. `aria-live`)
- [ ] Users warned before session expiry or content disappearing
- [ ] Important automatic updates announced via `aria-live` without stealing focus

**Testing and tools**

- [ ] Screen reader: VoiceOver in Safari on Mac
- [ ] Automated: axe, WAVE, Silktide
- [ ] Browsers: Chrome, Firefox, Edge (BrowserStack for older versions)
- [ ] Devices: mobile and tablet on iOS and Android
- [ ] Spacing, colours and layout compared to sketches; hover behaviour checked

## 2. Siste sjekk: before merging a PR

- [ ] Semantics: correct elements; headings and structure make sense in code
- [ ] Keyboard: everything works, no traps, visible focus
- [ ] Screen reader: correct name, role, value and states (expanded, pressed, selected)
- [ ] Images/icons: decorative hidden, meaningful have accessible names
- [ ] Forms: labels, type, autocomplete; errors described in text and linked to the field
- [ ] Contrast and size: WCAG AA; targets at least 24 × 24 px (WCAG 2.5.8); works at 200 % zoom
- [ ] Modal/overlay: focus trapped, background inert, closable by keyboard
- [ ] Responsive across sizes and devices without loss of content or function
- [ ] Quick test: axe/Lighthouse/WAVE + a screen-reader pass (e.g. VoiceOver)

## 3. Sjekk igjen: after fixes and updates

- [ ] Keyboard and focus still work (Tab, Shift+Tab, Enter, Space); focus lands sensibly before, during and after the action
- [ ] Screen reader: name, role and state of affected elements still correct
- [ ] Visual: no new contrast, readability or small-screen issues
