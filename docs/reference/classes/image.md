---
description: Image API reference (C++ and Lua).
---

# Image

**Inherits:** [UILayout](uilayout.md)  
**C++ type:** `Image`

## Description

The foundational 2D UI visual element. `Image` renders a textured or colour-filled rectangle with optional 9-patch scaling. It is the base class for [Button](button.md), [Panel](panel.md), [Progressbar](progressbar.md), [Scrollbar](scrollbar.md), and [TextEdit](textedit.md).

9-patch scaling (also called *scale-9* or *nine-slice*) divides the image into a 3×3 grid. The four corner pieces are never stretched, while the edges and centre fill the available space. This allows buttons and panel backgrounds to scale to any size without distorting the corners.

All UI elements also expose a rich set of pointer/focus callback events (inherited via `UIComponent`). See the [Callback events](#callback-events) section.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| Vector4 | [color](#color) | `(1,1,1,1)` | C++ \| Lua |
| float | [alpha](#color) | `1.0` | C++ \| Lua |
| bool | [flipY](#flipy) | `false` | C++ \| Lua |
| unsigned int | [patchMarginLeft](#patchmargin) | `0` | C++ \| Lua |
| unsigned int | [patchMarginRight](#patchmargin) | `0` | C++ \| Lua |
| unsigned int | [patchMarginTop](#patchmargin) | `0` | C++ \| Lua |
| unsigned int | [patchMarginBottom](#patchmargin) | `0` | C++ \| Lua |
| float | [patchScale](#patchscale) | `1.0` | C++ \| Lua |
| float | [textureScaleFactor](#texturescalefactor) | `0.0` | C++ \| Lua |
| Rect | [textureRect](#texturerect) | full texture | C++ \| Lua |
| float | [fillAmount](#fillamount) | `1.0` | C++ \| Lua |
| [ImageFillDirection](#imagefilldirection) | [fillDirection](#fillamount) | `LEFT_TO_RIGHT` | C++ \| Lua |
| string | [shader](#shader) | `""` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| bool | [createImage](#createimage) | C++ |
| void | [setTexture](#settexture) | C++ \| Lua |
| void | [setPatchMargin](#patchmargin) | C++ \| Lua |
| void | [setTextureRect](#texturerect) | C++ \| Lua |
| void | [addFrame](#addframe) | C++ \| Lua |
| void | [removeFrame](#removeframe) | C++ \| Lua |
| void | [setFrame](#setframe) | C++ \| Lua |
| void | [startAnimation](#startanimation) | C++ \| Lua |
| void | [pauseAnimation](#startanimation) | C++ \| Lua |
| void | [resumeAnimation](#startanimation) | C++ \| Lua |
| void | [stopAnimation](#startanimation) | C++ \| Lua |
| void | [setColor](#color) | C++ \| Lua |
| void | [setAlpha](#color) | C++ |
| AABB | [getAABB](#getaabb-getworldaabb) | C++ \| Lua |
| AABB | [getWorldAABB](#getaabb-getworldaabb) | C++ \| Lua |
| void | [setShaderUniform](#setshaderuniform) | C++ \| Lua |
| Vector4 | [getShaderUniform](#setshaderuniform) | C++ \| Lua |
| bool | [removeShaderUniform](#setshaderuniform) | C++ \| Lua |
| void | [setShaderTexture](#setshadertexture) | C++ \| Lua |
| Texture | [getShaderTexture](#setshadertexture) | C++ \| Lua |
| [ImageComponent](imagecomponent.md) | `getImageComponent` | Lua |

### Callback events

| Callback | Name | Langs |
| --- | --- | --- |
| void() | [onGetFocus](#ongetfocus-onlostfocus) | C++ \| Lua |
| void() | [onLostFocus](#ongetfocus-onlostfocus) | C++ \| Lua |
| void(float,float) | [onPointerEnter](#onpointerenter-onpointerleave) | C++ \| Lua |
| void(float,float) | [onPointerLeave](#onpointerenter-onpointerleave) | C++ \| Lua |
| void(float,float) | [onPointerMove](#onpointermove) | C++ \| Lua |
| void(float,float) | [onPointerDown](#onpointerdown-onpointerup) | C++ \| Lua |
| void(float,float) | [onPointerUp](#onpointerdown-onpointerup) | C++ \| Lua |
| void(float,float) | [onClick](#onclick-ondoubleclick) | C++ \| Lua |
| void(float,float) | [onDoubleClick](#onclick-ondoubleclick) | C++ \| Lua |
| void(float,float) | [onDragStart](#ondragstart-ondrag-ondragend) | C++ \| Lua |
| void(float,float) | [onDrag](#ondragstart-ondrag-ondragend) | C++ \| Lua |
| void(float,float) | [onDragEnd](#ondragstart-ondrag-ondragend) | C++ \| Lua |

## Property details

### color

* *Setter*: void **setColor**(Vector4 color)
* *Setter*: void **setColor**(float red, float green, float blue, float alpha)
* *Setter*: void **setColor**(float red, float green, float blue)
* *Setter*: void **setAlpha**(float alpha)
* *Getter*: Vector4 **getColor**() const
* *Getter*: float **getAlpha**() const

The tint colour multiplied with the texture, in sRGB. `(1,1,1,1)` renders the texture
as-is. Changing the colour is a cheap way to create hover/pressed states without
separate textures.

It is stored linear internally, so the value read back is the sRGB form of the stored
one. Writing [`UIComponent.color`](uicomponent.md#color) instead skips the conversion
and takes the linear value directly — which is also what a colour authored in a
`.scene` file is.

---

### flipY

* *Setter*: void **setFlipY**(bool flipY)
* *Getter*: bool **isFlipY**() const

Flips the texture vertically. Useful when a texture is loaded upside-down or for certain rendering passes.

---

### patchMargin

* *Setter*: void **setPatchMargin**(unsigned int margin)
* *Setter*: void **setPatchMargin**(unsigned int left, unsigned int right, unsigned int top, unsigned int bottom)
* Individual getters: **getPatchMarginLeft**, **getPatchMarginRight**, **getPatchMarginTop**, **getPatchMarginBottom**

Sets the 9-patch insets. When all four margins are zero (the default), the image is scaled uniformly. Setting the margins enables 9-patch mode where the corners are preserved. In an image smaller than its margins they shrink to fit.

An image clips its child elements to its rectangle inside these margins, except on a [Button](button.md). A child that should draw past that area, such as text in a short panel, sets [ignoreScissor](uilayout.md#ignorescissor).

=== "C++"
    ```cpp
    Image panel(&scene);
    panel.createImage();
    panel.setTexture("ui/panel_bg.png");
    panel.setPatchMargin(20);  // 20px on all sides
    panel.setSize(300, 200);
    ```

=== "Lua"
    ```lua
    local panel = Image(scene)
    panel:setTexture("ui/panel_bg.png")
    panel:setPatchMargin(20)
    panel:setSize(300, 200)
    ```

---

### patchScale

* *Setter*: void **setPatchScale**(float patchScale)
* *Getter*: float **getPatchScale**() const

Size on the canvas of a pixel of the [margins](#patchmargin). A picture made twice as large as it
shows takes `0.5`, so its borders keep their size and have twice the detail.

=== "C++"
    ```cpp
    panel.setTexture("ui/panel@2x.png");
    panel.setPatchMargin(40);  // pixels of the texture
    panel.setPatchScale(0.5f); // 20 on the canvas
    ```

=== "Lua"
    ```lua
    panel:setTexture("ui/panel@2x.png")
    panel:setPatchMargin(40)  -- pixels of the texture
    panel.patchScale = 0.5    -- 20 on the canvas
    ```

---

### textureScaleFactor

* *Setter*: void **setTextureScaleFactor**(float textureScaleFactor)
* *Getter*: float **getTextureScaleFactor**() const

Insets the UV rectangle by this many texels on every side, `0.0` by default. A small value such as `0.5` pulls the sampled area away from the edges of a packed atlas cell, hiding the neighbouring pixels that bilinear filtering would otherwise bleed in.

---

### textureRect

* *Setter*: void **setTextureRect**(float x, float y, float width, float height)
* *Setter*: void **setTextureRect**(Rect textureRect)
* *Getter*: Rect **getTextureRect**() const

The part of the texture the image shows, so many images can share one packed texture. It is
in pixels, or in shares of the texture when all four values are from `0` to `1`. The margins
of the nine patches, `textureScaleFactor` and `fillAmount` count inside this part, and an
image with no size of its own takes the size of the part.

The part stays when the texture changes. `Rect(0, 0, 1, 1)`, the default, shows a texture
whole.

=== "C++"
    ```cpp
    Image coin(&scene);
    coin.setTexture("ui/icons.png");
    coin.setTextureRect(64, 0, 32, 32);
    ```

=== "Lua"
    ```lua
    local coin = Image(scene)
    coin:setTexture("ui/icons.png")
    coin:setTextureRect(64, 0, 32, 32)
    ```

[addFrame](#addframe) gives the parts names. A [Button](button.md) shows the same part of
each of its state textures, unless the state has [a frame of its own](button.md#stateframes).
With a named frame, a state with another texture shows all of it.

---

### fillAmount

* *Setter*: void **setFillAmount**(float fillAmount)
* *Getter*: float **getFillAmount**() const
* *Setter*: void **setFillDirection**([ImageFillDirection](#imagefilldirection) fillDirection)
* *Getter*: [ImageFillDirection](#imagefilldirection) **getFillDirection**() const

The share of the image that is drawn, from `0.0` (nothing) to `1.0` (all of it, the
default); a value set past either end is kept at that end. The rest is cut off: the texture keeps its scale instead of being squeezed into
the smaller rectangle, so a hand-drawn health bar keeps its strokes as it empties.
`fillDirection` says which side stays. Nine-patch margins are cut the same way, so a
rounded end only shows once the fill reaches it.

=== "C++"
    ```cpp
    Image health(&scene);
    health.setTexture("ui/health_fill.png");
    health.setFillAmount(0.4f);
    ```

=== "Lua"
    ```lua
    local health = Image(scene)
    health:setTexture("ui/health_fill.png")
    health.fillAmount = 0.4
    ```

A [Progressbar](progressbar.md#fillmode) with the `CROP` fill mode sets these on its fill.

---

## Enumerations

### ImageFillDirection

* **LEFT_TO_RIGHT** — Keeps the left side (default).
* **RIGHT_TO_LEFT** — Keeps the right side.
* **TOP_TO_BOTTOM** — Keeps the top.
* **BOTTOM_TO_TOP** — Keeps the bottom.

---

## Method details

### createImage

* bool **createImage**()

Explicitly builds the image geometry and GPU buffers. This method is **C++ only** and
is normally optional because the UI system builds and rebuilds images automatically.
Use it when C++ code needs the geometry immediately.

---

### setTexture

* void **setTexture**(const std::string& path)
* void **setTexture**(const std::string& id, TextureData data)
* void **setTexture**(Framebuffer* framebuffer)

Assigns the texture to display. Pass a file path, in-memory pixel data with a cache id, or a framebuffer for render-to-texture UI.

---

### addFrame

* void **addFrame**(const std::string& name, Rect rect)
* void **addFrame**(const std::string& name, float x, float y, float width, float height)
* void **addFrame**(const std::string& name, Rect rect, Rect region)

Names a part of the texture, in pixels or in shares of it like [textureRect](#texturerect),
for [setFrame](#setframe) to show. A name the image already has takes the new rect.

`region` is for a trimmed frame, whose rect leaves out the transparent border of the picture:
the part of the image the rect fills, from 0 to 1, as in
[Sprite.addFrame](sprite.md#addframe). An image made in the editor can hold every frame of a
[sprite sheet](../../editor/sprite-sheets.md#frames-in-a-ui-image).

---

### removeFrame

* void **removeFrame**(const std::string& name)

Removes a named frame. The image goes on showing it until another one is set.

---

### setFrame

* void **setFrame**(const std::string& name)
* void **setFrame**(int id)

Shows the frame with this name, or the one at this place in the order they were added, from 0. A name the image does not have is an error in the log, and
the image stays as it is.

=== "C++"
    ```cpp
    Image medal(&scene);
    medal.setTexture("ui/medals.png");
    medal.addFrame("bronze", 0, 0, 48, 48);
    medal.addFrame("gold", 48, 0, 48, 48);
    medal.setFrame("gold");
    ```

=== "Lua"
    ```lua
    local medal = Image(scene)
    medal:setTexture("ui/medals.png")
    medal:addFrame("bronze", 0, 0, 48, 48)
    medal:addFrame("gold", 48, 0, 48, 48)
    medal:setFrame("gold")
    ```

---

### startAnimation

* void **startAnimation**(std::vector&lt;int&gt; frames, std::vector&lt;int&gt; framesTime, bool loop)
* void **startAnimation**(int startFrame, int endFrame, int interval, bool loop)
* void **startAnimation**(const std::string& name, int interval, bool loop)
* void **pauseAnimation**()
* void **resumeAnimation**()
* void **stopAnimation**()

Plays the frames of the image one after another, with times in milliseconds, as
[Sprite.startAnimation](sprite.md#startanimation) does: the frames of a list, a range with both
ends, or all whose names contain `name`. The size of the image stays, so give it frames of one shape.
The animation ends with the object that started it: keep the one that `getFillObject()` of a
[Progressbar](progressbar.md) returns, for example, while it plays.

=== "C++"
    ```cpp
    coin.addFrame("turn_1", 0, 0, 32, 32);
    coin.addFrame("turn_2", 32, 0, 32, 32);
    coin.addFrame("turn_3", 64, 0, 32, 32);
    coin.startAnimation("turn", 90, true);
    ```

=== "Lua"
    ```lua
    coin:addFrame("turn_1", 0, 0, 32, 32)
    coin:addFrame("turn_2", 32, 0, 32, 32)
    coin:addFrame("turn_3", 64, 0, 32, 32)
    coin:startAnimation("turn", 90, true)
    ```

---

### getAABB / getWorldAABB

* [AABB](aabb.md) **getAABB**() const
* [AABB](aabb.md) **getWorldAABB**() const

Returns the axis-aligned bounding box in local or world space. Useful for hit-testing or layout calculations.

---

### shader

* *Setter:* `void setShader(const std::string& path)`
* *Getter:* `std::string getShader() const`

Project-relative path of the `ui` [shader file](../../manual/shader-files.md#ui-points-and-lines) (`.glsl`) or [shader graph](../../editor/shader-graphs.md) (`.shader`) the image draws with, such as `"shaders/glow.glsl"`. Empty (default) uses the scene's [defaultUIShader](scene.md#defaultuishader), or the engine built-in. Changing it reloads the component, and a shader that fails to build draws as the built-in one. It is the `shader` field of [UIComponent](uicomponent.md#shader); see [Custom Shaders](../../editor/custom-shaders.md).

---

### setShaderUniform

* `void setShaderUniform(const std::string& name, const Vector4& value)`
* `void setShaderUniform(const std::string& name, const Vector3& value)`
* `void setShaderUniform(const std::string& name, const Vector2& value)`
* `void setShaderUniform(const std::string& name, float value)`
* `Vector4 getShaderUniform(const std::string& name) const`
* `bool removeShaderUniform(const std::string& name)`

Values of the parameters the [shader](#shader) declares with `#pragma param`, by name. Setting a value only rewrites the uploaded block, so it can run every frame; a parameter with no value reads the scene's value under a [scene default shader](scene.md#setdefaultshaderuniform), else its declared default. Same semantics as [Mesh.setShaderUniform](mesh.md#setshaderuniform); see [Custom Shaders — Shader parameters](../../editor/custom-shaders.md#shader-parameters).

=== "C++"

    ```cpp
    image.setShader("shaders/glow.glsl");
    image.setShaderUniform("strength", 0.8f);
    image.setShaderUniform("glowColor", Vector4(1.0f, 0.8f, 0.2f, 1.0f));
    ```

=== "Lua"

    ```lua
    image.shader = "shaders/glow.glsl"
    image:setShaderUniform("strength", 0.8)
    image:setShaderUniform("glowColor", Vector4(1, 0.8, 0.2, 1))
    ```

---

### setShaderTexture

* `void setShaderTexture(const std::string& name, const Texture& texture)`
* `Texture getShaderTexture(const std::string& name) const`

Sets a texture parameter the [shader](#shader) declares with `#pragma param texture2D` or `textureCube`, by name (see [Textures](../../manual/shader-files.md#textures)). An empty [Texture](texture.md) draws the declared default. The texture is bound again without reloading the component. `getShaderTexture` returns the texture set, empty when none.

=== "C++"

    ```cpp
    image.setShaderTexture("noise", Texture("textures/noise.png"));
    ```

=== "Lua"

    ```lua
    image:setShaderTexture("noise", Texture("textures/noise.png"))
    ```

---

## Callback event details

### onGetFocus / onLostFocus

* *Property*: FunctionSubscribe<void()\> **onGetFocus**
* *Property*: FunctionSubscribe<void()\> **onLostFocus**

Called when this element gains or loses keyboard focus.

---

### onPointerEnter / onPointerLeave

* *Property*: FunctionSubscribe<void(float,float)\> **onPointerEnter**
* *Property*: FunctionSubscribe<void(float,float)\> **onPointerLeave**
* *Callback*: void(float x, float y)

Called when the mouse pointer enters or leaves the element boundary. In this and the other
pointer events, `x` and `y` are canvas units from the top left corner of the element, not
turned or scaled with it.

=== "C++"
    ```cpp
    Image btn(&scene);
    btn.createImage();
    btn.getComponent<UIComponent>().onPointerEnter.add("enter", [&](float x, float y){
        btn.setColor(Vector4(0.8f, 0.8f, 1.0f, 1.0f));  // highlight
    });
    btn.getComponent<UIComponent>().onPointerLeave.add("leave", [&](float x, float y){
        btn.setColor(Vector4(1.0f, 1.0f, 1.0f, 1.0f));  // reset
    });
    ```

=== "Lua"
    ```lua
    local ui = btn:getUIComponent()
    ui.onPointerEnter = function(x, y)
        btn.color = Vector4(0.8, 0.8, 1.0, 1.0)
    end
    ui.onPointerLeave = function(x, y)
        btn.color = Vector4(1.0, 1.0, 1.0, 1.0)
    end
    ```

---

### onPointerMove

* *Property*: FunctionSubscribe<void(float,float)\> **onPointerMove**
* *Callback*: void(float x, float y)

Called each frame the pointer moves while over this element.

---

### onPointerDown / onPointerUp

* *Property*: FunctionSubscribe<void(float,float)\> **onPointerDown**
* *Property*: FunctionSubscribe<void(float,float)\> **onPointerUp**
* *Callback*: void(float x, float y)

Called on mouse/touch press and release. `onPointerDown` is called on the element pressed, and `onPointerUp` on every element except the ones another finger still holds.

---

### onClick / onDoubleClick

* *Property*: FunctionSubscribe<void(float,float)\> **onClick**
* *Property*: FunctionSubscribe<void(float,float)\> **onDoubleClick**
* *Callback*: void(float x, float y)

Called on a complete click (press + release inside the element) or double click.

---

### onDragStart / onDrag / onDragEnd

* *Property*: FunctionSubscribe<void(float,float)\> **onDragStart**
* *Property*: FunctionSubscribe<void(float,float)\> **onDrag**
* *Property*: FunctionSubscribe<void(float,float)\> **onDragEnd**
* *Callback*: void(float x, float y)

Fired when the user begins dragging, continues dragging, or releases while dragging this element.
