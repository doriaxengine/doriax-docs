---
description: Button API reference (C++ and Lua).
---

# Button

**Inherits:** [Image](image.md)  
**C++ type:** `Button`

## Description

An interactive UI button widget. `Button` extends [Image](image.md) with four visual states — *normal*, *hovered*, *pressed*, and *disabled* — each of which can have a distinct texture or tint colour. An optional text label can be embedded inside the button.

Respond to a click with the `onClick` event of its [UIComponent](uicomponent.md), which fires only when the pointer is released over the button. `onPress` / `onRelease` follow the press itself, for actions held while the button is down.

Buttons can also be focused and pressed with the keyboard or a gamepad. See [Keyboard and gamepad navigation](../../manual/user-interface.md#keyboard-and-gamepad-navigation).

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| std::string | [label](#label) | `""` | C++ \| Lua |
| Vector4 | [labelColor](#label) | `(1,1,1,1)` | C++ \| Lua |
| std::string | [labelFont](#label) | system font | C++ \| Lua |
| unsigned int | [labelFontSize](#label) | `16` | C++ \| Lua |
| Vector4 | [colorNormal](#statecolors) | `(1,1,1,1)` | C++ \| Lua |
| Vector4 | [colorHovered](#statecolors) | `(1,1,1,1)` | C++ \| Lua |
| Vector4 | [colorPressed](#statecolors) | `(1,1,1,1)` | C++ \| Lua |
| Vector4 | [colorDisabled](#statecolors) | `(1,1,1,1)` | C++ \| Lua |
| float | [scaleHovered](#transitions) | `1.0` | C++ \| Lua |
| float | [scalePressed](#transitions) | `1.0` | C++ \| Lua |
| float | [transitionTime](#transitions) | `0.0` | C++ \| Lua |
| bool | [disabled](#disabled) | `false` | C++ \| Lua |
| bool | [focusable](#focusable) | `true` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| bool | [hasLabel](#haslabel) | C++ |
| [Text](text.md) | [getLabelObject](#getlabelobject) | C++ \| Lua |
| void | [setTextureNormal](#statetextures) | C++ \| Lua |
| void | [setTextureHovered](#statetextures) | C++ \| Lua |
| void | [setTexturePressed](#statetextures) | C++ \| Lua |
| void | [setTextureDisabled](#statetextures) | C++ \| Lua |
| void | [setFrameHovered](#stateframes) | C++ \| Lua |
| void | [setFramePressed](#stateframes) | C++ \| Lua |
| void | [setFrameDisabled](#stateframes) | C++ \| Lua |
| void | [setFocus](#setfocus) | C++ \| Lua |
| bool | [isFocused](#isfocused) | C++ \| Lua |

### Callback events

| Callback | Name | Langs |
| --- | --- | --- |
| void() | [onPress](#onpress-onrelease) | C++ \| Lua |
| void() | [onRelease](#onpress-onrelease) | C++ \| Lua |

*All pointer events from [Image](image.md) are also available.*

## Property details

### label

* *Setter*: void **setLabel**(const std::string& text)
* *Getter*: std::string **getLabel**() const
* *Setter*: void **setLabelColor**(Vector4 color)
* *Setter*: void **setLabelFont**(const std::string& font)
* *Setter*: void **setLabelFontSize**(unsigned int fontSize)

The text displayed inside the button. Setting a non-empty label automatically creates a child [Text](text.md) entity. Font and colour apply to that label text. The button's 9-patch margins do not clip the label, but a parent that clips the button still clips it.

---

### stateColors

* *Setter/Getter*: void **setColorNormal** / **getColorNormal**
* *Setter/Getter*: void **setColorHovered** / **getColorHovered**
* *Setter/Getter*: void **setColorPressed** / **getColorPressed**
* *Setter/Getter*: void **setColorDisabled** / **getColorDisabled**

Per-state tint colours multiplied with the current state texture. Use these to create hover and press effects with a single texture. The current state colour replaces the colour of the button's [UIComponent](uicomponent.md), so change `colorNormal` rather than the image colour.

=== "C++"
    ```cpp
    Button btn(&scene);
    btn.createImage();
    btn.setTexture("ui/button.png");
    btn.setPatchMargin(12);
    btn.setSize(160, 48);
    btn.setLabel("Play");
    btn.setColorNormal(Vector4(1.0f, 1.0f, 1.0f, 1.0f));
    btn.setColorHovered(Vector4(0.85f, 0.85f, 1.0f, 1.0f));
    btn.setColorPressed(Vector4(0.7f, 0.7f, 1.0f, 1.0f));
    ```

=== "Lua"
    ```lua
    local btn = Button(scene)
    btn:setTexture("ui/button.png")
    btn:setPatchMargin(12)
    btn:setSize(160, 48)
    btn.label = "Play"
    btn.colorNormal = Vector4(1.0, 1.0, 1.0, 1.0)
    btn.colorHovered = Vector4(0.85, 0.85, 1.0, 1.0)
    btn.colorPressed = Vector4(0.7, 0.7, 1.0, 1.0)
    ```

---

### transitions

* *Setter/Getter*: void **setScaleHovered** / float **getScaleHovered**
* *Setter/Getter*: void **setScalePressed** / float **getScalePressed**
* *Setter/Getter*: void **setTransitionTime** / float **getTransitionTime**

A hovered or pressed button grows by `scaleHovered` or `scalePressed` (`1.1` is 10%
bigger), around its [pivot](uilayout.md#pivot), so set the pivot to `(0.5, 0.5)` to grow
it from the middle. With a `transitionTime` in seconds, the state colour and scale change over that
time when the pointer enters, leaves, presses or releases the button, instead of at once.
Textures still swap at once.

=== "C++"
    ```cpp
    btn.setScaleHovered(1.08f);
    btn.setScalePressed(0.95f);
    btn.setTransitionTime(0.12f);
    ```

=== "Lua"
    ```lua
    btn.scaleHovered = 1.08
    btn.scalePressed = 0.95
    btn.transitionTime = 0.12
    ```

---

### disabled

* *Setter*: void **setDisabled**(bool disabled)
* *Getter*: bool **getDisabled**() const

When `true`, the button ignores pointer events and displays with `colorDisabled` / `textureDisabled`. Use to grey out unavailable actions.

---

### focusable

* *Setter*: void **setFocusable**(bool focusable)
* *Getter*: bool **isFocusable**() const

When `false`, keys and gamepads leave this button alone: the arrow keys, the d-pad, and the left stick skip it, and Enter, Space, or the A button never press it, so it can only be clicked. Turn it off on a button the focus shouldn't reach, like a HUD button in the same scene as a menu. Hidden and disabled buttons are always skipped.

---

### statetextures

* void **setTextureNormal**(const std::string& path)
* void **setTextureHovered**(const std::string& path)
* void **setTexturePressed**(const std::string& path)
* void **setTextureDisabled**(const std::string& path)

Assigns a unique texture for each interaction state. If not set, all states use the base texture from [Image](image.md) tinted by the state colour. Whenever the button loads or changes state, the state texture replaces the image texture, so change the button's look with `setTextureNormal`, which sets both, rather than `setTexture`.

---

### stateFrames

* void **setFrameHovered**(const std::string& name)
* void **setFramePressed**(const std::string& name)
* void **setFrameDisabled**(const std::string& name)

Shows another frame of the button in a state, so all of its looks can share one texture. The frames
are the ones of [addFrame](image.md#addframe), or of a [sprite sheet](../../editor/sprite-sheets.md#frames-in-a-ui-image).
An empty name goes back to the frame of the image.

=== "C++"
    ```cpp
    play.setTextureNormal("ui/buttons.png");
    play.addFrame("up", 0, 0, 96, 48);
    play.addFrame("over", 96, 0, 96, 48);
    play.addFrame("down", 192, 0, 96, 48);
    play.setFrame("up");
    play.setFrameHovered("over");
    play.setFramePressed("down");
    ```

=== "Lua"
    ```lua
    play:setTextureNormal("ui/buttons.png")
    play:addFrame("up", 0, 0, 96, 48)
    play:addFrame("over", 96, 0, 96, 48)
    play:addFrame("down", 192, 0, 96, 48)
    play:setFrame("up")
    play:setFrameHovered("over")
    play:setFramePressed("down")
    ```

---

## Method details

### hasLabel

* bool **hasLabel**() const

Returns `true` if a label child entity has been created for this button.

---

### getLabelObject

* [Text](text.md) **getLabelObject**() const

Returns a handle to the child [Text](text.md) entity. Useful for advanced label manipulation such as alignment or size.

---

### setFocus

* void **setFocus**()

Moves the keyboard and gamepad focus to this button and shows it, so Enter, Space, or the A button presses it. Call it when a menu opens to start on its main button: keys and gamepads stay with gameplay until a button has the focus. A button with [focusable](#focusable) turned off takes the focus but doesn't show it or react to those keys.

=== "C++"
    ```cpp
    playButton->setFocus();
    ```

=== "Lua"
    ```lua
    self.playButton:setFocus()
    ```

---

### isFocused

* bool **isFocused**() const

Returns `true` while this button has the focus, even when the mouse has hidden it. A click also gives a button the focus, but keys and gamepads only use it once a script has called [setFocus](#setfocus).

---

## Callback event details

### onPress / onRelease

* *Property*: FunctionSubscribe<void()\> **onPress**
* *Property*: FunctionSubscribe<void()\> **onRelease**

`onPress` fires when the mouse button is pressed over the button element, or when Enter, Space, or the gamepad A button is pressed while the button has the focus. `onRelease` fires when that press ends, even if the pointer has left the button. On a touch screen each finger presses and releases its own button, and one held by two fingers is released, and clicked, with the last. For a click, use the `onClick` event of the button's [UIComponent](uicomponent.md).

=== "C++"
    ```cpp
    btn.getComponent<ButtonComponent>().onPress.add("pressed", [&](){
        Log::print("Button pressed!");
    });
    ```

=== "Lua"
    ```lua
    local btnComp = btn:getButtonComponent()
    btnComp.onPress = function()
        Log.print("Button pressed!")
    end
    ```
