# Slot Internals

How `src/directives/slot-content.ts` distributes slot content. Read this only when you change that file or debug slot content that moves, vanishes or is duplicated. For using slots in a component, see [slots.md](slots.md).

## Contents

- Parts
- Lifecycle
- Host layout
- Text and reactivity
- Whitespace
- Framework anchors
- DOM methods on the host
- Disconnected hosts
- Helper functions

The Elements dev app has an illustrated walkthrough in Norwegian at `/slik-virker-slots` (`src/docs/components/slot-internals.ts`). It covers host layout, a connection map per scenario, the content end, whitespace mirrors and forwarding. Keep its file map in step when sections or functions in `slot-content.ts` change.

## Parts

- **`SlotManager`**: one per host, stored in a `WeakMap` and returned by `getSlotManager(host)`. It collects and sorts children by `slot` attribute, observes mutations, notifies the directives that render its slots, and notifies managers that receive its slots through `forwardSlots()`.
- **`SlotContentDirective`** (`slotContent()`): an `AsyncDirective` that moves the collected nodes into its part itself and always returns `noChange`. It never hands Lit the node list. If it did, Lit would clear everything between the part markers on each change, including nodes it did not put there (see [Framework anchors](#framework-anchors)). It only inserts missing slot nodes before the part's end marker, and a generation counter avoids needless DOM updates.
- **`ForwardSlotsDirective`** (`forwardSlots()`): an element directive that hands a host's slot content to a child element's `SlotManager` without an intermediate element.

## Lifecycle

1. `PktElementWithSlot.connectedCallback()` calls `collectNodes()` before Lit renders. Right before the first render, the manager marks the end of the content (see [Host layout](#host-layout)).
2. A `MutationObserver` watches the host's subtree while the host is connected. New content counts when it is added as a direct child of the host, or when other code inserts it into a part that holds the host's content. Removal counts wherever the node sits, including after it has been distributed.
3. A reactive controller separates Lit's own render from everybody else's changes. Pending mutations are handled right before the host renders, and nodes Lit adds or removes while rendering are never taken for slot changes.
4. Every slot change calls `requestUpdate()` on the host, so `hasSlotContent()` stays reactive in both directions.
5. Content added between `connectedCallback()` and the first render is picked up when the host renders. Content added right after the first render is picked up by the observer without waiting for a macrotask.

## Host layout

```text
<pkt-button>
  <!--pkt-slot--> …                    content: placeholders, anchors, whitespace, options
  <!---->                              content end
  <!---->                              Lit's root marker
  <button class="pkt-btn">…</button>   the template
</pkt-button>
```

The manager appends the content end comment right before the host's first render, so Lit renders the template after it. Everything before it is the host's content.

- Content appended with `appendChild`, `append` or a framework insert with no reference node goes at the end of the content, before the template. A reference node in the template also means the end of the content. Placeholders always go in the content, so a component that switches its root template never removes them.
- `replaceContent()` empties the whole content, like the native setters do.
- The content end comment reports `nextSibling` as `null`. A Lit parent with no whitespace before the closing tag (`<pkt-button>${label}</pkt-button>`) has a part that runs to the end of the host. When that value becomes empty or changes type, Lit clears the part by walking `nextSibling` until `null`. The walk stops at the content end, so the template is never removed: focus, an open `<dialog>` and the template's own elements stay as they are.
- The clear does remove the content end comment itself. `getContentEnd()` puts it back before Lit's root marker the next time it's needed. The manager reads the real next sibling through `Node.prototype`.

## Text and reactivity

- A Lit parent updates a text binding by writing to the node after its marker, which is the placeholder once the text has been distributed. Placeholders for text nodes forward writes to `data` to the text node.
- When Lit's `repeat()` reorders items, it moves the placeholders, and the distributed content follows.
- Frameworks change text through `data` (Lit, Preact) or `nodeValue` (Vue, React, Angular), which the observer doesn't report. `watchText()` therefore gives the text nodes in the host's content and the distributed text nodes their own `data` and `nodeValue` accessors:
  - Empty text in the host (Vue keeps one for `{{ text }}` while the value is empty) becomes slot content when it gets text.
  - Distributed text that becomes empty or whitespace is released. It goes back to its placeholder's position among the host's children, and `hasSlotContent()` turns false. It becomes slot content again when it gets text.

## Whitespace

- Whitespace-only text at the start and end of the content is left out. Whitespace between two pieces of default slot content is shown: `<pkt-alert> <b>Hei</b> <i>du</i> </pkt-alert>` renders "Hei du", and so does React's `'Hei ', name, ' ', <b/>`, where every string is its own text node.
- Whitespace that has only named slot content, `<option>`s or anchors on one side counts as start or end. Text with any other characters is content and keeps its whitespace.
- The whitespace node itself stays among the host's children, because a Lit parent may use it as the end of a part (`${a} ${b}`). Moving it would make clearing `a` remove `b` too. `syncWhitespace()` gives the slot its own text node, a mirror, at that position instead.
- The whitespace node acts as the mirror's placeholder, so the mirror follows when it moves, goes when it is removed, and gets changes to its text.
- `syncWhitespace()` runs on every slot change but only looks where something can have changed: mirrors at the ends of the default slot's list, whitespace that was added or changed, and whitespace where the first or last content moved. Don't turn it into a full scan, because that makes large appends and removals quadratic.
- Mirrors are placed with the content (`placementNodes()`), but they are not content: `getNodes()` and `hasSlotContent()` leave them out.

## Framework anchors

Vue renders the host's children and keeps **anchor nodes** next to them: a `<!--v-if-->` comment where a conditional element was, and empty text nodes around fragments. When Vue later hides, shows or replaces a distributed element, it works through that element's current parent, so the change lands inside the part instead of among the host's children.

The `SlotManager` that owns the content handles such changes. For forwarded slots, that is the host the content was given to, not the element that renders it.

- **Content** (elements, non-empty text) inserted inside the part is registered as slot content where it is, with a placeholder at the matching position among the host's children. It isn't moved, so focus and state survive.
- **Anything else** (anchors) is moved to that position among the host's children, where Vue expects it. The anchor then survives the part being removed, for example when the container is only rendered while the slot has content.
- The position comes from the placeholders of the nearest distributed nodes, or of a node removed from the same place in the same batch.
- A node inserted into a part that holds none of the host's content, with nothing removed there, is left alone. Decoration a component adds to its own part (like the separators in `pkt-tabs`) is therefore not taken for slot content.

Letting Lit commit the node list would clear the whole part on each change, anchors included. Vue then crashes with "Cannot read properties of null (reading 'insertBefore')" the next time the condition turns true.

## DOM methods on the host

Vue, React and plain JavaScript change the host's children through the host's DOM methods, but distributed content is no longer a child of the host. `PktElementWithSlot` therefore overrides them.

| Method | Behavior |
| --- | --- |
| `appendChild`, `append` | Insert at the end of the content, before the template, and handle the change at once: the content is in its slot when the call returns. |
| `prepend` | Native, and the change is handled at once. |
| `insertBefore` | A distributed reference node stands at its placeholder, so keyed reordering (Vue `v-for`, React `key`) works. Another reference in a part (`ref.nextSibling`, or Vue's anchor when it swaps an element) stands next to the nearest distributed node, or at the end when the part holds none. A reference in the template means the end of the content. Moving an already distributed node (also with `appendChild`) is done in place by `SlotManager.moveDistributed()`. |
| `removeChild`, `replaceChild` | Also accept a distributed child instead of throwing `NotFoundError`. |
| `textContent`, `innerHTML`, `innerText` setters, `replaceChildren` | Replace the host's content (`SlotManager.replaceContent()`) and leave the template alone. Vue and React set `textContent` for text-only children, and `v-html` / `dangerouslySetInnerHTML` set `innerHTML`. `innerText` turns line breaks into `<br>` like the native setter, and works like `textContent` where the environment has no `innerText` (jsdom). |

- While the host renders, the methods are native: Lit inserts its own template through `insertBefore`. A microtask clears the render flag as well, since `hostUpdated` is skipped when `render()` throws.
- Before the children have been collected, the setters are native too. So is `replaceChildren` when a node contains the host, so that it throws before changing anything.
- The getters read natively, so `innerHTML` still returns the full rendered markup. The `innerText` getter falls back to `textContent` where the environment has no `innerText`.
- The `SlotManager` uses the native methods for its own DOM changes and runs them through `asOwnChange()`, which drops the observer records they cause and restores the guard flag even if a step throws.

## Disconnected hosts

The observer stops while the host is disconnected, so changes made then go unreported. When the host connects again, `SlotManager.resync()` catches up:

- Content appended meanwhile is distributed.
- Content removed meanwhile, or whose placeholder was removed (for example by a Lit parent), is dropped instead of put back.
- Placeholders that were moved (Lit's `repeat()`) reorder the distributed nodes.

That covers, for example, a cached view that is updated while detached. `replaceContent()` and `moveDistributed()` work while disconnected without waiting for `resync()`.

## Helper functions

`src/controllers/pkt-slot-utils.ts` holds the predicates the directive and the options controller share:

| Function | Purpose |
| --- | --- |
| `shouldSkip(element)` | Skip the element (dialog polyfill, `data-skip`) |
| `isOptionElement(element)` | Is `<option>` or `<data>` |
| `isTextNodeAndNotEmpty(element)` | Is a non-empty text node |
