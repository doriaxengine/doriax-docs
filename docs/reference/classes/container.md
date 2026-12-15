---
description: Container API reference (C++ and Lua).
---

# Container

**Inherits:** [UILayout](uilayout.md)  
**C++ type:** `Container`

## Description

An invisible layout container that automatically arranges child UI elements in a vertical or horizontal stack, with optional wrapping. Add UI children as child entities of the container's [Object](object.md); the container measures and positions them each frame.

It takes up to `MAX_CONTAINER_BOXES` children, a [capacity](../build-options.md) the editor sets from the scenes of the project, and hidden ones leave no gap. Inside a [ScrollView](scrollview.md) it grows with them, for lists longer than the screen.

Each child's [expand](uilayout.md#expand) and [stretch](uilayout.md#stretch) decide its share of the free space. See [Sharing the space](../../manual/user-interface.md#sharing-the-space).

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| [ContainerType](#containertype) | [type](#type) | `VERTICAL` | C++ \| Lua |
| bool | [useAllWrapSpace](#useallwrapspace) | `false` | C++ \| Lua |
| unsigned int | [wrapCellWidth](#wrapcellwidth-wrapcellheight) | `0` | C++ \| Lua |
| unsigned int | [wrapCellHeight](#wrapcellwidth-wrapcellheight) | `0` | C++ \| Lua |
| bool | [fitChildren](#fitchildren) | `false` | C++ \| Lua |
| unsigned int | [spacing](#spacing) | `0` | C++ \| Lua |
| unsigned int | [lineSpacing](#linespacing) | `0` | C++ \| Lua |
| unsigned int | [paddingLeft](#padding) | `0` | C++ \| Lua |
| unsigned int | [paddingTop](#padding) | `0` | C++ \| Lua |
| unsigned int | [paddingRight](#padding) | `0` | C++ \| Lua |
| unsigned int | [paddingBottom](#padding) | `0` | C++ \| Lua |
| unsigned int | [contentWidth](#getcontentwidth-getcontentheight) | | Lua (read-only) |
| unsigned int | [contentHeight](#getcontentwidth-getcontentheight) | | Lua (read-only) |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| void | [resize](#resize) | C++ \| Lua |
| void | [setPadding](#padding) | C++ \| Lua |
| unsigned int | [getContentWidth](#getcontentwidth-getcontentheight) | C++ |
| unsigned int | [getContentHeight](#getcontentwidth-getcontentheight) | C++ |
| void | [setBoxExpand](#setboxexpand) | C++ \| Lua |
| [UIContainerComponent](uicontainercomponent.md) | `getUIContainerComponent` | Lua |

## Enumerations

### ContainerType

* **VERTICAL** — Children stacked top to bottom.
* **HORIZONTAL** — Children placed left to right.
* **VERTICAL_WRAP** — Children stacked vertically; new columns start when height is exhausted.
* **HORIZONTAL_WRAP** — Children placed horizontally; new rows start when width is exhausted.

---

## Property details

### type

* *Setter*: void **setType**([ContainerType](#containertype) type)
* *Getter*: [ContainerType](#containertype) **getType**() const

Layout direction.

=== "C++"
    ```cpp
    Container menu(&scene);
    menu.setAnchorPreset(AnchorPreset::CENTER);
    menu.setType(ContainerType::VERTICAL);

    Button btnPlay(&scene);
    btnPlay.setSize(200, 48);
    menu.addChild(&btnPlay);

    Button btnQuit(&scene);
    btnQuit.setSize(200, 48);
    menu.addChild(&btnQuit);
    ```

=== "Lua"
    ```lua
    local menu = Container(scene)
    menu.anchorPreset = AnchorPreset.CENTER
    menu.type = ContainerType.VERTICAL

    local btnPlay = Button(scene)
    btnPlay:setSize(200, 48)
    menu:addChild(btnPlay)

    local btnQuit = Button(scene)
    btnQuit:setSize(200, 48)
    menu:addChild(btnQuit)
    ```

---

### useAllWrapSpace

* *Setter*: void **setUseAllWrapSpace**(bool useAllWrapSpace)
* *Getter*: bool **isUseAllWrapSpace**() const

When `true` and the layout is a wrap type, the cells are distributed evenly to fill the available space.

---

### wrapCellWidth / wrapCellHeight

* *Setters/Getters*: **setWrapCellWidth** / **getWrapCellWidth**, **setWrapCellHeight** / **getWrapCellHeight**

Fixed cell size used when the layout type is `VERTICAL_WRAP` or `HORIZONTAL_WRAP`.

---

### fitChildren

* *Setter*: void **setFitChildren**(bool fitChildren)
* *Getter*: bool **isFitChildren**() const

For `VERTICAL` and `HORIZONTAL` only. When `true`, the boxes of the expanding children are shares of the free space by [stretch](uilayout.md#stretch), whatever the sizes of the children along the direction of the container, and children with the `AUTO` [anchor preset](uilayout.md#anchorpreset) fill them. A container among the children never gets less than the room its own children need, even when the others are left with none. A wrap type keeps all its lines, unless an anchor preset makes the parent set its width (its height, for `VERTICAL_WRAP`). When `false`, a child larger than its share keeps its size and the others share the rest.

=== "C++"
    ```cpp
    Container bar(&scene);
    bar.setType(ContainerType::HORIZONTAL);
    bar.setSize(400, 60);
    bar.setFitChildren(true);

    Button left(&scene);
    bar.addChild(&left);

    Button middle(&scene);
    middle.setStretch(2);   // 200 pixels, the others 100
    bar.addChild(&middle);

    Button right(&scene);
    bar.addChild(&right);
    ```

=== "Lua"
    ```lua
    local bar = Container(scene)
    bar.type = ContainerType.HORIZONTAL
    bar:setSize(400, 60)
    bar.fitChildren = true

    local left = Button(scene)
    bar:addChild(left)

    local middle = Button(scene)
    middle.stretch = 2   -- 200 pixels, the others 100
    bar:addChild(middle)

    local right = Button(scene)
    bar:addChild(right)
    ```

---

### spacing

* *Setter*: void **setSpacing**(unsigned int spacing)
* *Getter*: unsigned int **getSpacing**() const

Pixels between two boxes. In wrap types, between two items of a line.

---

### lineSpacing

* *Setter*: void **setLineSpacing**(unsigned int lineSpacing)
* *Getter*: unsigned int **getLineSpacing**() const

Pixels between two lines of a wrap type.

---

### padding

* *Setter*: void **setPadding**(unsigned int padding)
* *Setter*: void **setPadding**(unsigned int paddingLeft, unsigned int paddingRight, unsigned int paddingTop, unsigned int paddingBottom)
* Individual setters/getters: **setPaddingLeft**, **setPaddingTop**, **setPaddingRight**, **setPaddingBottom**

Pixels between the edges of the container and its boxes.

---

## Method details

### resize

* void **resize**()

Forces an immediate layout recalculation. Normally the container updates automatically each frame, but you can call this after batch-adding children to avoid a one-frame lag.

---

### getContentWidth / getContentHeight

* unsigned int **getContentWidth**() const
* unsigned int **getContentHeight**() const

Returns the total size of all laid-out children, with the padding, or `0` when no child is visible. In Lua they are the `contentWidth` and `contentHeight` properties.

---

### setBoxExpand

* void **setBoxExpand**(bool expand) — applies to all children
* void **setBoxExpand**(size_t id, bool expand)
* bool **isBoxExpand**(size_t id) const

Sets whether a box may expand, by its place: whichever child is in box `id`, now or later, as hidden ones leave the order. A child expands only when both its box and its own [expand](uilayout.md#expand) allow it. The first form sets every box, also those of children added later. `isBoxExpand` returns the setting of the box. New code sets `expand` on the child; these methods stay for older code.
