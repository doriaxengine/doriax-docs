---
description: UISystem API reference (C++ and Lua).
---

# UISystem

**Inherits:** [SubSystem](subsystem.md)

UI layout, focus, and pointer routing.

## Methods

| Name | Languages |
| --- | --- |
| `getAnchorReferenceRect` | C++ \| Lua |
| `setAnchorReferenceSize` | C++ \| Lua |
| `clearAnchorReferenceSize` | C++ \| Lua |
| `getAnchorReferenceWidth` | C++ \| Lua |
| `getAnchorReferenceHeight` | C++ \| Lua |
| `parentToLayoutSpace` | C++ \| Lua |
| `layoutToParentSpace` | C++ \| Lua |
| `isTextEditFocused` | C++ \| Lua |
| `isTextEditTyping` | C++ \| Lua |
| `hasPendingImages` | C++ \| Lua |
| `resetButtonStates` | C++ \| Lua |
| `setFocus` | C++ \| Lua |
| `hideFocus` | C++ \| Lua |
| `eventOnCharInput` | C++ \| Lua |
| `eventOnKeyDown` | C++ \| Lua |
| `eventOnPointerDown` | C++ \| Lua |
| `eventOnPointerUp` | C++ \| Lua |
| `eventOnPointerMove` | C++ \| Lua |
| `eventOnPointerScroll` | C++ \| Lua |
| `eventOnPointerLeave` | C++ \| Lua |
| `eventOnPointerCancel` | C++ \| Lua |
| `cancelPointers` | C++ |
| `scrollIntoView` | C++ \| Lua |
| `selectText` | C++ \| Lua |
| `getSelectedText` | C++ \| Lua |
| `eventOnNavigate` | C++ \| Lua |
| `eventOnSubmitDown` | C++ \| Lua |
| `eventOnSubmitUp` | C++ \| Lua |
| `eventOnSubmitCancel` | C++ \| Lua |

An anchored element's offset is measured in the space of its nearest layout parent, and its
position in its own parent's space. `parentToLayoutSpace(entity, point)` and
`layoutToParentSpace(entity, point)` convert a point between the two.

`hasPendingImages()` is true while an image still waits for its texture to build its
geometry. `resetButtonStates()` puts every pressed button back to its normal look, without
calling `onRelease`, and keeps the keyboard and gamepad focus. The engine calls it when it
removes a scene and when it adds one, so a button focused before the scene runs stays
focused.

The engine calls the pointer events for the mouse and for each finger. `eventOnPointerDown`,
`eventOnPointerUp`, `eventOnPointerMove` and `eventOnPointerLeave` take the identifier of the
finger last, and mean the mouse without it. A finger that lifts lets go of what it pressed and
leaves alone what another one still holds. `eventOnPointerCancel(pointer)` lets go without a
click, and `cancelPointers()` does it for all of them, as the engine does when it adds a scene.

`scrollIntoView(entity)` moves the [scroll views](scrollview.md) around an element until it
shows, as `setFocus` does. `selectText(entity, anchor, end)` selects characters of a
[text](text.md#select-selectall-deselect), and drops the selection of any other one.

`isTextEditTyping()` is true while a focused text edit is also visible and enabled. While
one is, in any scene, the engine leaves the arrows and the submit keys to it.

`setFocus(entity)` gives an entity the keyboard and gamepad focus and shows it, and
`NULL_ENTITY` clears it. Without a focused button, keys and gamepads stay with gameplay.
`hideFocus()` stops showing it until the next key or gamepad press, the same as moving the mouse, and the focused button doesn't take Enter, Space, or A
meanwhile. The engine calls it for a scene it removes. The engine calls `eventOnNavigate` with a
[NavigationDirection](engine.md#navigationdirection) for the arrow keys, Tab, the d-pad, and
the left stick, and `eventOnSubmitDown` / `eventOnSubmitUp` for Enter, Space, and the A
button. `eventOnSubmitCancel` lets go of the pressed button without a click, for a
controller that was unplugged or a scene that stopped taking UI events. Each returns `true`
when the scene used the event. See
[Keyboard and gamepad navigation](../../manual/user-interface.md#keyboard-and-gamepad-navigation).
