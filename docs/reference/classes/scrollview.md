---
description: ScrollView API reference (C++ and Lua).
---

# ScrollView

**Inherits:** [Image](image.md)  
**C++ type:** `ScrollView`

## Description

A UI widget that shows part of something larger than itself: a long list, a chat, a map. The [Image](image.md) is its background, its first child is the content that moves, and two [scrollbars](scrollbar.md) show where it is. The content is clipped to the view, and clipped parts take no clicks.

The content scrolls with the mouse wheel, with a finger or a mouse that holds and drags it, with its bars, and with the keyboard or a gamepad when they move the [focus](../../manual/user-interface.md#keyboard-and-gamepad-navigation) to a button inside it. Views can be nested: a row that goes sideways inside a list that goes down each takes its own direction.

What to use as the content:

* A [Container](container.md), for lists and grids. It grows and shrinks with its children. The editor creates a view with one, named **Content**.
* A [Text](text.md), for a chat, a log or a long page. It wraps in the width of the view, and its height follows the lines.
* Any other element with a size of its own, like an [Image](image.md) larger than the view.

Content without [anchors](uilayout.md) gets them when it enters the view: a container or a text of a view that only goes down takes its whole width, and everything else starts at the top left corner.

=== "C++"
    ```cpp
    ScrollView view(&scene);
    view.setSize(300, 400);

    Container list(&scene);
    view.addChild(&list);

    for (int i = 0; i < 50; i++){
        Button item(&scene);
        item.setEntityOwned(false); // stays after the loop
        item.setSize(280, 40);
        item.setLabel("Item " + std::to_string(i + 1));
        list.addChild(&item);
    }
    ```

=== "Lua"
    ```lua
    local view = ScrollView(scene)
    view:setSize(300, 400)

    local list = Container(scene)
    view:addChild(list)

    for i = 1, 50 do
        local item = Button(scene)
        item.entityOwned = false -- stays after the loop
        item:setSize(280, 40)
        item.label = "Item " .. i
        list:addChild(item)
    end
    ```

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| Vector2 | [scroll](#scroll) | `(0,0)` | C++ \| Lua |
| bool | [scrollVertical](#scrollvertical-scrollhorizontal) | `true` | C++ \| Lua |
| bool | [scrollHorizontal](#scrollvertical-scrollhorizontal) | `false` | C++ \| Lua |
| float | [wheelStep](#wheelstep) | `40` | C++ \| Lua |
| bool | [dragScroll](#dragscroll) | `true` | C++ \| Lua |
| bool | [autoHideBars](#autohidebars) | `true` | C++ \| Lua |
| bool | [followEnd](#followend) | `false` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| Vector2 | [getMaxScroll](#getmaxscroll) | C++ \| Lua |
| void | [scrollToStart](#scrolltostart-scrolltoend) | C++ \| Lua |
| void | [scrollToEnd](#scrolltostart-scrolltoend) | C++ \| Lua |
| void | [scrollTo](#scrollto) | C++ \| Lua |
| [Scrollbar](scrollbar.md) | [getVerticalBarObject](#getverticalbarobject-gethorizontalbarobject) | C++ \| Lua |
| [Scrollbar](scrollbar.md) | [getHorizontalBarObject](#getverticalbarobject-gethorizontalbarobject) | C++ \| Lua |
| [ScrollViewComponent](scrollviewcomponent.md) | `getScrollViewComponent` | Lua |

### Callback events

| Callback | Name | Langs |
| --- | --- | --- |
| void(float, float) | [onScroll](#onscroll) | C++ \| Lua |

## Property details

### scroll

* *Setter*: void **setScroll**(Vector2 scroll)
* *Setter*: void **setScroll**(const float x, const float y)
* *Getter*: Vector2 **getScroll**() const

How far the content moved, in pixels: `(0, 0)` is its start, and [getMaxScroll](#getmaxscroll) its end. The next update keeps it between the two.

---

### scrollVertical / scrollHorizontal

* *Setter*: void **setScrollVertical**(bool scrollVertical) / **setScrollHorizontal**(bool scrollHorizontal)
* *Getter*: bool **isScrollVertical**() / **isScrollHorizontal**() const

The directions the content can go. With both on, a drag follows the pointer freely, Shift with the wheel goes sideways, and a wheel over a view that only goes sideways moves it too.

---

### wheelStep

* *Setter*: void **setWheelStep**(float wheelStep)
* *Getter*: float **getWheelStep**() const

Pixels the content moves for each notch of the mouse wheel.

---

### dragScroll

* *Setter*: void **setDragScroll**(bool dragScroll)
* *Getter*: bool **isDragScroll**() const

Lets a finger or a mouse hold the content and drag it. Let go while it moves, and it goes on for a moment and slows down. A drag that starts on a button scrolls the view and doesn't click the button. Elements with a use for the drag keep it: a [TextEdit](textedit.md), a [selectable](text.md#selectable) text under the mouse, a bar, and any element with a handler for `onDragStart` or `onDrag`, such as an item to carry out of an inventory.

---

### autoHideBars

* *Setter*: void **setAutoHideBars**(bool autoHideBars)
* *Getter*: bool **isAutoHideBars**() const

Hides each bar while the content fits in its direction. A [direction](#scrollvertical-scrollhorizontal) that is off never has a bar. The space of a visible bar is not part of the area of the content. A view that only scrolls down keeps the room of its bar while it is hidden, so a text doesn't wrap again when the bar shows.

---

### followEnd

* *Setter*: void **setFollowEnd**(bool followEnd)
* *Getter*: bool **isFollowEnd**() const

A view at its end stays there when the content grows, as a chat does. Scrolled up, it stays where it is, until the player comes back to the end.

---

## Method details

### getMaxScroll

* Vector2 **getMaxScroll**() const

The largest [scroll](#scroll) of the last update, which is the size of the content minus the area it shows in. Zero in a direction means nothing is hidden there.

---

### scrollToStart / scrollToEnd

* void **scrollToStart**()
* void **scrollToEnd**()

Moves to the first or the last part of the content.

---

### scrollTo

* void **scrollTo**(Entity entity)

Moves just enough to show an element of the content, such as the selected one of a list. Views around this one move too. An entity that is not inside this view moves nothing.

---

### getVerticalBarObject / getHorizontalBarObject

* [Scrollbar](scrollbar.md) **getVerticalBarObject**() const
* [Scrollbar](scrollbar.md) **getHorizontalBarObject**() const

The bars, to change their textures, colors and thickness. The view sets their position and the size of the handle.

=== "C++"
    ```cpp
    Scrollbar bar = view.getVerticalBarObject();
    bar.setWidth(14);
    bar.setBarTexture("ui/handle.png");
    ```

=== "Lua"
    ```lua
    local bar = view:getVerticalBarObject()
    bar.width = 14
    bar:setBarTexture("ui/handle.png")
    ```

---

## Callback event details

### onScroll

* *Property*: FunctionSubscribe<void(float, float)\> **onScroll** of the [ScrollViewComponent](scrollviewcomponent.md)
* *Callback*: void(float x, float y)

Called when the content moves, with the new [scroll](#scroll).
