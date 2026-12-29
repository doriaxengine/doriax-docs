---
description: UILayout API reference (C++ and Lua).
---

# UILayout

**Inherits:** [Object](object.md)  
**C++ type:** `UILayout`

## Description

Base class for all UI elements. `UILayout` extends [Object](object.md) with a pixel-based sizing and anchor system that lets widgets automatically resize and reposition relative to their parent container or the screen edges.

The anchor system works in two modes:

* **Fixed size** — the widget has an explicit `width`/`height`. The anchor points define which corner(s) of the parent the widget is attached to; anchor offsets define the pixel distance from those corners.
* **Stretch mode** — by setting anchor points on all four edges (e.g. `FULL_LAYOUT`), the widget automatically fills the available space, optionally with pixel margins.

A UI element's position is its top-left corner, and by default it scales and rotates around that corner too. Set a [pivot](#pivot) to grow it from its center instead.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| unsigned int | [width](#width-height) | `0` | C++ \| Lua |
| unsigned int | [height](#width-height) | `0` | C++ \| Lua |
| float | [anchorPointLeft](#anchorpoints) | `0.0` | C++ \| Lua |
| float | [anchorPointTop](#anchorpoints) | `0.0` | C++ \| Lua |
| float | [anchorPointRight](#anchorpoints) | `0.0` | C++ \| Lua |
| float | [anchorPointBottom](#anchorpoints) | `0.0` | C++ \| Lua |
| int | [anchorOffsetLeft](#anchoroffsets) | `0` | C++ \| Lua |
| int | [anchorOffsetTop](#anchoroffsets) | `0` | C++ \| Lua |
| int | [anchorOffsetRight](#anchoroffsets) | `0` | C++ \| Lua |
| int | [anchorOffsetBottom](#anchoroffsets) | `0` | C++ \| Lua |
| [AnchorPreset](#anchorpreset) | [anchorPreset](#anchorpreset_1) | `NONE` | C++ \| Lua |
| Vector2 | [positionOffset](#positionoffset) | `(0,0)` | C++ \| Lua |
| float | [positionXOffset](#positionoffset) | `0.0` | C++ \| Lua |
| float | [positionYOffset](#positionoffset) | `0.0` | C++ \| Lua |
| Vector2 | [pivot](#pivot) | `(0,0)` | C++ \| Lua |
| bool | [usingAnchors](#usinganchors) | `false` | C++ \| Lua |
| bool | [safeArea](#safearea) | `false` | C++ \| Lua |
| bool | [ignoreScissor](#ignorescissor) | `false` | C++ \| Lua |
| bool | [expand](#expand) | `true` | C++ \| Lua |
| float | [stretch](#stretch) | `1.0` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| void | [setSize](#width-height) | C++ \| Lua |
| void | [setAnchorPoints](#anchorpoints) | C++ \| Lua |
| void | [setAnchorOffsets](#anchoroffsets) | C++ \| Lua |
| void | [setAnchorPreset](#anchorpreset_1) | C++ |
| void | [setPositionOffset](#positionoffset) | C++ |
| void | [setPivot](#pivot) | C++ \| Lua |

## Enumerations

### AnchorPreset

Convenience presets for common anchor configurations:

* **NONE** — No anchor preset applied.
* **TOP_LEFT / TOP_RIGHT / BOTTOM_LEFT / BOTTOM_RIGHT** — Fixed-size widget anchored to a corner.
* **CENTER_LEFT / CENTER_TOP / CENTER_RIGHT / CENTER_BOTTOM** — Fixed-size widget centred on an edge.
* **CENTER** — Fixed-size widget centred in the parent.
* **LEFT_WIDE / TOP_WIDE / RIGHT_WIDE / BOTTOM_WIDE** — Stretches along one axis, fixed on the other.
* **VERTICAL_CENTER_WIDE** — Stretches vertically, centred horizontally.
* **HORIZONTAL_CENTER_WIDE** — Stretches horizontally, centred vertically.
* **FULL_LAYOUT** — Stretches to fill the entire parent.
* **AUTO** — `TOP_LEFT`, or set by a [Container](container.md#fitchildren) that fits its children: fills the share along the direction of the container and is centred across it. A child that doesn't [expand](#expand), and a [Text](text.md) that sizes itself along that direction, keep their size at the start of the share. Children of a container that have no anchors of their own get it.

---

## Property details

### width / height

* *Setter*: void **setWidth**(unsigned int width) / **setHeight**(unsigned int height)
* *Setter*: void **setSize**(unsigned int width, unsigned int height)
* *Getter*: unsigned int **getWidth**() / **getHeight**() const

Pixel dimensions of the UI element. Only used when the anchor configuration does not stretch the element.

A [Text](text.md) that sizes itself has the size of a new string from the next frame, or as soon as [createText](text.md#createtext) is called.

---

### anchorPoints

* *Setter*: void **setAnchorPoints**(float left, float top, float right, float bottom)
* Individual setters/getters: **setAnchorPointLeft**, **setAnchorPointTop**, **setAnchorPointRight**, **setAnchorPointBottom**

Normalised values in `[0, 1]` defining where each edge of this element is attached within the parent. For example, `(0, 0, 0, 0)` pins the top-left corner; `(0, 0, 1, 1)` stretches to fill the parent.

---

### anchorOffsets

* *Setter*: void **setAnchorOffsets**(int left, int top, int right, int bottom)
* Individual setters/getters: **setAnchorOffsetLeft**, **setAnchorOffsetTop**, **setAnchorOffsetRight**, **setAnchorOffsetBottom**

Pixel distances from the anchor points to the edges of the element. A positive value moves an edge right or down, so a 10-pixel margin inside the parent uses anchor points `(0, 0, 1, 1)` and offsets `(10, 10, -10, -10)`. A preset other than `NONE` sets the offsets itself on every update, so set them only with `anchorPreset` at `NONE`.

---

### anchorPreset

* *Setter*: void **setAnchorPreset**([AnchorPreset](#anchorpreset) anchorPreset)
* *Getter*: [AnchorPreset](#anchorpreset) **getAnchorPreset**() const

Applies a [AnchorPreset](#anchorpreset) that sets `anchorPoints` automatically.

=== "C++"
    ```cpp
    Image overlay(&scene);
    overlay.createImage();
    overlay.setAnchorPreset(AnchorPreset::FULL_LAYOUT);
    ```

=== "Lua"
    ```lua
    local overlay = Image(scene)
    overlay.anchorPreset = AnchorPreset.FULL_LAYOUT
    ```

---

### positionOffset

* *Setter*: void **setPositionOffset**(Vector2 positionOffset)
* Individual: **setPositionXOffset**, **setPositionYOffset**
* *Getter*: Vector2 **getPositionOffset**() const

An additional pixel offset applied to the position that the anchors give. Useful for fine-tuning placement without modifying the anchor configuration. It does nothing [without anchors](#usinganchors): set the [position](object.md#position) of the object instead.

---

### pivot

* *Setter*: void **setPivot**(Vector2 pivot)
* *Setter*: void **setPivot**(float x, float y)
* *Getter*: Vector2 **getPivot**() const

The point the element scales and rotates around, as a share of its size: `(0, 0)` is the
top-left corner (the default), `(0.5, 0.5)` the center and `(1, 1)` the bottom-right
corner. It does not move the element: the position stays the top-left corner of the
unscaled element, so anchors and layouts are unaffected. `getWorldPosition()` returns
where the top-left corner is after scaling and rotation.

A [Text](text.md) with its own *Center* or *Baseline* option moves its glyphs away from the
layout rectangle, so a pivot is measured from that rectangle, not from the glyphs.

=== "C++"
    ```cpp
    // a button that grows from its center on hover
    Button play(&scene);
    play.setPivot(0.5f, 0.5f);
    play.getComponent<UIComponent>().onPointerEnter.add("grow", [&](float x, float y){
        play.setScale(1.05f);
    });
    play.getComponent<UIComponent>().onPointerLeave.add("shrink", [&](float x, float y){
        play.setScale(1.0f);
    });
    ```

=== "Lua"
    ```lua
    play:setPivot(0.5, 0.5)
    local ui = play:getUIComponent()
    ui.onPointerEnter = function(x, y) play:setScale(1.05) end
    ui.onPointerLeave = function(x, y) play:setScale(1.0) end
    ```

---

### usingAnchors

* *Setter*: void **setUsingAnchors**(bool usingAnchors)
* *Getter*: bool **isUsingAnchors**() const

When `false`, the default, the element is positioned using the standard 3D transform from [Object](object.md) rather than the anchor system. Setting an anchor preset, point or offset turns it on.

---

### safeArea

* *Setter*: void **setSafeArea**(bool safeArea)
* *Getter*: bool **isSafeArea**() const

When `true`, the anchors use [Engine::getSafeArea](engine.md#safearea) instead of the whole canvas, so the element keeps clear of the notch and the system bars of a phone. It applies to an anchored element that is not inside another UI element; the elements inside it follow. See [Safe area](../../manual/user-interface.md#safe-area).

---

### ignoreScissor

* *Setter*: void **setIgnoreScissor**(bool ignoreScissor)
* *Getter*: bool **isIgnoreScissor**() const

When `true`, this element is not clipped to the parent's scissor rectangle. Use for tooltips or overlays that must extend beyond a scrollable container.

---

### expand

* *Setter*: void **setExpand**(bool expand)
* *Getter*: bool **isExpand**() const

For a child of a vertical or horizontal [Container](container.md): `true` gives it a share of the free space, `false` keeps its own size. In wrap containers without `useAllWrapSpace`, `true` widens its box with a part of the rest of the line. The value stays with the child when others are added, removed or hidden.

---

### stretch

* *Setter*: void **setStretch**(float stretch)
* *Getter*: float **getStretch**() const

The size of the child's share of the free space, against the stretch of its expanding siblings: `2` gets twice the space of `1`, and `0` none. Without [fitChildren](container.md#fitchildren) a child with no share keeps its own size; with it, its box is empty, and a container keeps the room its children need. See [Sharing the space](../../manual/user-interface.md#sharing-the-space).
