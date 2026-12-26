---
description: Text API reference (C++ and Lua).
---

# Text

**Inherits:** [UILayout](uilayout.md)  
**C++ type:** `Text`

## Description

Renders a unicode string with a TrueType or OpenType font. `Text` produces a quad mesh from glyph data at the specified font size. It supports multi-line wrapping, fixed-size constraints, an outline and a shadow, and exposes per-character layout information.

With [richText](#richtext) on, BBCode tags in the string style parts of it, and add icons, links, hints, effects, lists and tables. See [Rich Text](../../manual/rich-text.md) for the tags and for dialogues and chat logs.

Text is shaped before it is drawn, so scripts that need contextual glyph forms work without any extra setup: Arabic letters join, ligatures and kerning are applied, and right-to-left runs are reordered by the Unicode Bidirectional Algorithm. A line mixing Arabic and Latin is laid out with each run in its own direction.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| std::string | [text](#text) | `""` | C++ \| Lua |
| std::string | [font](#font) (slot 0) | `""` (built-in) | C++ \| Lua |
| unsigned int | [fontSize](#fontsize) | `20` | C++ \| Lua |
| bool | [multiline](#multiline) | `true` | C++ \| Lua |
| [TextAlign](#textalign) | [align](#align) | `LEFT` | C++ \| Lua |
| int | [visibleCharacters](#visiblecharacters) | `-1` (all) | C++ \| Lua |
| bool | [richText](#richtext) | `false` | C++ \| Lua |
| std::string | [boldFont](#boldfont-italicfont-bolditalicfont) | `""` | C++ \| Lua |
| std::string | [italicFont](#boldfont-italicfont-bolditalicfont) | `""` | C++ \| Lua |
| std::string | [boldItalicFont](#boldfont-italicfont-bolditalicfont) | `""` | C++ \| Lua |
| std::string | [iconTexture](#icontexture) | `""` | C++ \| Lua |
| float | [outlineSize](#outlinesize-outlinecolor) | `0` | C++ \| Lua |
| Vector4 | [outlineColor](#outlinesize-outlinecolor) | `(0,0,0,1)` | C++ \| Lua |
| Vector4 | [shadowColor](#shadowcolor-shadowoffset) | `(0,0,0,0)` (none) | C++ \| Lua |
| Vector2 | [shadowOffset](#shadowcolor-shadowoffset) | `(2,2)` | C++ \| Lua |
| bool | [selectable](#selectable) | `false` | C++ \| Lua |
| Vector4 | [selectionColor](#selectable) | `(0.54,0.70,0.93,0.6)` | C++ \| Lua |
| unsigned int | [maxTextSize](#maxtextsize) | `100` | C++ \| Lua |
| Vector4 | [color](#color) | `(1,1,1,1)` | C++ \| Lua |
| float | [alpha](#color) | `1.0` | C++ \| Lua |
| bool | [fixedWidth](#fixedwidth-fixedheight) | `false` | C++ \| Lua |
| bool | [fixedHeight](#fixedwidth-fixedheight) | `false` | C++ \| Lua |
| bool | [flipY](#flipy) | `false` | C++ \| Lua |
| bool | [pivotBaseline](#pivotbaseline-pivotcentered) | `false` | C++ \| Lua |
| bool | [pivotCentered](#pivotbaseline-pivotcentered) | `false` | C++ \| Lua |
| string | [shader](#shader) | `""` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| bool | [createText](#createtext) | C++ \| Lua |
| void | [appendText](#appendtext) | C++ \| Lua |
| std::string | [getPlainText](#getplaintext) | C++ \| Lua |
| std::string | [escapeTags](#escapetags) (static) | C++ \| Lua |
| void | [addIcon](#icontexture) | C++ \| Lua |
| void | [clearIcons](#icontexture) | C++ \| Lua |
| void | [select](#select-selectall-deselect) | C++ \| Lua |
| void | [selectAll](#select-selectall-deselect) | C++ \| Lua |
| void | [deselect](#select-selectall-deselect) | C++ \| Lua |
| std::string | [getSelectedText](#select-selectall-deselect) | C++ \| Lua |
| int | [getSelectionStart](#select-selectall-deselect) | C++ \| Lua |
| int | [getSelectionEnd](#select-selectall-deselect) | C++ \| Lua |
| float | [getAscent](#getascent-getdescent-getlinegap-getlineheight) | C++ \| Lua |
| float | [getDescent](#getascent-getdescent-getlinegap-getlineheight) | C++ \| Lua |
| float | [getLineGap](#getascent-getdescent-getlinegap-getlineheight) | C++ \| Lua |
| int | [getLineHeight](#getascent-getdescent-getlinegap-getlineheight) | C++ \| Lua |
| unsigned int | [getNumChars](#getnumchars) | C++ \| Lua |
| Vector2 | [getCharPosition](#getcharposition) | C++ \| Lua |
| float | [getCharWidth](#getcharwidth) | C++ \| Lua |
| [AABB](aabb.md) | [getAABB](#getaabb-getworldaabb) | C++ \| Lua |
| [AABB](aabb.md) | [getWorldAABB](#getaabb-getworldaabb) | C++ \| Lua |
| void | [setShaderUniform](#setshaderuniform) | C++ \| Lua |
| Vector4 | [getShaderUniform](#setshaderuniform) | C++ \| Lua |
| bool | [removeShaderUniform](#setshaderuniform) | C++ \| Lua |
| void | [setShaderTexture](#setshadertexture) | C++ \| Lua |
| Texture | [getShaderTexture](#setshadertexture) | C++ \| Lua |
| [TextComponent](textcomponent.md) | `getTextComponent` | Lua |
| [UIComponent](uicomponent.md) | `getUIComponent` | Lua |

### Callback events

They live on the [TextComponent](textcomponent.md).

| Callback | Name | Langs |
| --- | --- | --- |
| void(std::string) | [onLinkClick](#onlinkclick-onlinkenter-onlinkleave) | C++ \| Lua |
| void(std::string) | [onLinkEnter](#onlinkclick-onlinkenter-onlinkleave) | C++ \| Lua |
| void(std::string) | [onLinkLeave](#onlinkclick-onlinkenter-onlinkleave) | C++ \| Lua |
| void(std::string) | [onHintEnter](#onhintenter-onhintleave) | C++ \| Lua |
| void(std::string) | [onHintLeave](#onhintenter-onhintleave) | C++ \| Lua |

## Enumerations

### TextAlign

* **LEFT** — Lines start at the left edge.
* **CENTER** — Lines are centered.
* **RIGHT** — Lines end at the right edge.
* **JUSTIFY** — Lines reach both edges, except the last one of a paragraph.

---

## Property details

### text

* *Setter*: void **setText**(const std::string& text)
* *Getter*: std::string **getText**() const

The string to render. Supports UTF-8 encoded unicode.

=== "C++"
    ```cpp
    Text label(&scene);
    label.createText();
    label.setFont("fonts/Roboto-Regular.ttf");
    label.setFontSize(24);
    label.setText("Score: 0");
    label.setAnchorPreset(AnchorPreset::TOP_LEFT);
    ```

=== "Lua"
    ```lua
    local label = Text(scene)
    label.font = "fonts/Roboto-Regular.ttf"
    label.fontSize = 24
    label.text = "Score: 0"
    label.anchorPreset = AnchorPreset.TOP_LEFT
    ```

---

### font

* *Setter*: void **setFont**(const std::string& font)
* *Setter*: void **setFont**(unsigned int index, const std::string& font)
* *Getter*: std::string **getFont**() const
* *Getter*: std::string **getFont**(unsigned int index) const

File path to a TTF/OTF font file, or a TrueType collection (`.ttc`). The `font`
property and the overloads without an index read or write slot `0`, the main font.
Setting the main font does not clear the fallback slots.

Doriax stores a fixed `FontArray` with `MAX_TEXT_FONTS` slots (four by default). Index
`0` is the main font; indexes `1` through `3` are tried in order when an earlier font
does not contain a character. Empty slots are skipped. Indexes are zero-based in both
C++ and Lua.

Two fonts are built into the engine and always close the chain: a Roboto subset covering
Latin, Cyrillic, Greek and Vietnamese, and an Arabic subset of Noto Sans Arabic. Any
codepoint the custom fonts do not cover is drawn from them, so setting an Arabic-only
font still renders Latin, and leaving slot `0` unset still renders Arabic. A codepoint
no font in the chain covers is drawn as the missing-glyph box.

A missing main-font file prevents that atlas from loading. A missing fallback is logged
and skipped, so later fallbacks and the built-in fonts can still render the text.

Use the indexed overloads to assign fallback fonts:

=== "C++"
    ```cpp
    Text label(&scene);
    label.setFont("fonts/MyLatin.ttf");
    label.setFont(1, "fonts/NotoKufiArabic.ttf");
    label.setFont(2, "fonts/NotoSansCJK.ttc");
    label.setText("hello مرحبا 你好");
    ```

=== "Lua"
    ```lua
    local label = Text(scene)
    label.font = "fonts/MyLatin.ttf"
    label:setFont(1, "fonts/NotoKufiArabic.ttf")
    label:setFont(2, "fonts/NotoSansCJK.ttc")
    label.text = "hello مرحبا 你好"
    ```

!!! note
    Texts only share a glyph atlas when their whole chain matches, so keep the slots
    identical across elements that use the same font.

An out-of-range index is rejected and logged. `getFont(index)` returns an empty string
for an invalid index.

At the component level, `TextComponent::font` is the same `FontArray`, so direct C++
component access uses `text.font[0]` for the main font and `text.font[1]` onward for
fallbacks.

!!! warning "Migrating from fontFallbacks"
    The `fontFallbacks` property and `setFontFallbacks` / `getFontFallbacks` methods no
    longer exist. Replace a semicolon-separated fallback list with one indexed
    `setFont` call per font. The editor still accepts the former scalar `font` scene
    field as slot `0`; newly saved scenes write `font` as an ordered sequence.

---

### fontSize

* *Setter*: void **setFontSize**(unsigned int fontSize)
* *Getter*: unsigned int **getFontSize**() const

The glyph render size in pixels (points at 72 DPI).

---

### multiline

* *Setter*: void **setMultiline**(bool multiline)
* *Getter*: bool **getMultiline**() const

When `true`, the text wraps to multiple lines at the element's width boundary.

---

### align

* *Setter*: void **setAlign**([TextAlign](#textalign) align)
* *Getter*: [TextAlign](#textalign) **getAlign**() const

Alignment of every paragraph inside the width of the element, in plain and rich texts. Tags like `[center]` change it for their paragraphs. It shows when the text is wider than its lines: with more than one line, or with a [fixed width](#fixedwidth-fixedheight).

---

### visibleCharacters

* *Setter*: void **setVisibleCharacters**(int visibleCharacters)
* *Getter*: int **getVisibleCharacters**() const

How many characters show, from the start of the string, and `-1` for all of them. The layout doesn't change, so words keep their place while they appear, and neither does the geometry, so it can change every frame. Count up to [getNumChars](#getnumchars) for a [typewriter](../../manual/rich-text.md#typewriter).

---

### richText

* *Setter*: void **setRichText**(bool richText)
* *Getter*: bool **isRichText**() const

Reads BBCode tags in the string. Off, the brackets show as they are. See [Rich Text](../../manual/rich-text.md) for every tag.

=== "C++"
    ```cpp
    label.setRichText(true);
    label.setText("The [b]old sword[/b] deals [color=gold]12[/color] damage.");
    ```

=== "Lua"
    ```lua
    label.richText = true
    label.text = "The [b]old sword[/b] deals [color=gold]12[/color] damage."
    ```

---

### boldFont / italicFont / boldItalicFont

* *Setters*: void **setBoldFont**(const std::string& font), **setItalicFont**, **setBoldItalicFont**
* *Getters*: std::string **getBoldFont**() const, **getItalicFont**, **getBoldItalicFont**

Font files that `[b]`, `[i]` and both together use in a rich text. Where one is empty, the engine makes the style from the main font, so any font has them.

---

### iconTexture

* *Setter*: void **setIconTexture**(const std::string& path)
* *Getter*: std::string **getIconTexture**() const
* void **addIcon**(const std::string& name, const Rect& rect)
* void **clearIcons**()

Texture with the icons that `[img=name]` finds by name. In the editor, drop a [sprite sheet](../../editor/sprite-sheets.md) on the **Icons** row to fill the names from its images. From a script, `addIcon` names a part of the texture, in pixels; one with the same name replaces it.

=== "C++"
    ```cpp
    label.setIconTexture("ui/buttons.png");
    label.addIcon("a", Rect(0, 0, 32, 32));
    label.setText("Press [img=a] to jump");
    ```

=== "Lua"
    ```lua
    label.iconTexture = "ui/buttons.png"
    label:addIcon("a", Rect(0, 0, 32, 32))
    label.text = "Press [img=a] to jump"
    ```

---

### outlineSize / outlineColor

* *Setter*: void **setOutlineSize**(float outlineSize)
* *Getter*: float **getOutlineSize**() const
* *Setter*: void **setOutlineColor**(Vector4 color)
* *Getter*: Vector4 **getOutlineColor**() const

Line drawn around the letters, with its width in pixels. The glyphs of the outline are made from the font and share its atlas, so it stays sharp at any size. The color is sRGB, and changing it rebuilds nothing.

---

### shadowColor / shadowOffset

* *Setter*: void **setShadowColor**(Vector4 color)
* *Getter*: Vector4 **getShadowColor**() const
* *Setter*: void **setShadowOffset**(Vector2 offset)
* *Getter*: Vector2 **getShadowOffset**() const

A copy of the letters behind them, moved by `shadowOffset` pixels. With an outline, the outline casts it. A transparent color, the default, draws no shadow.

---

### selectable

* *Setter*: void **setSelectable**(bool selectable)
* *Getter*: bool **isSelectable**() const
* *Setter*: void **setSelectionColor**(Vector4 color)
* *Getter*: Vector4 **getSelectionColor**() const

Lets the mouse [select a part](../../manual/rich-text.md#selecting-and-copying) of the text and Ctrl+C copy it, in plain and rich texts. `selectionColor` is the color behind the selected letters, in sRGB. A selectable text takes the pointer over its whole area.

---

### maxTextSize

* *Setter*: void **setMaxTextSize**(unsigned int maxTextSize)
* *Getter*: unsigned int **getMaxTextSize**() const

Number of characters the vertex buffer is preallocated for. It is not a limit: a longer string grows the buffer by itself. Raise it up front for text that is known to be long, to avoid the reallocation.

---

### color

* *Setter*: void **setColor**(Vector4 color)
* *Setter*: void **setAlpha**(float alpha)
* *Getter*: Vector4 **getColor**() const / float **getAlpha**() const

RGBA tint colour applied to all glyphs, in sRGB. It is stored linear internally, so the value read back is the sRGB form of the stored one.

---

### fixedWidth / fixedHeight

* *Setter*: void **setFixedWidth**(bool fixedWidth) / **setFixedHeight**(bool fixedHeight)
* *Setter*: void **setFixedSize**(bool fixedSize) — sets both at once
* *Getter*: bool **isFixedWidth**() / **isFixedHeight**() const

When `fixedWidth` is `false`, the text element automatically resizes its width to fit the rendered text. Same applies for height. Set to `true` to keep a fixed size and clip/wrap text instead.

---

### flipY

* *Setter*: void **setFlipY**(bool flipY)
* *Getter*: bool **isFlipY**() const

Flips glyph texture coordinates vertically. The engine normally picks this automatically from the camera; calling the setter takes over and pins the value.

---

### pivotBaseline / pivotCentered

* *Setter*: void **setPivotBaseline**(bool pivotBaseline) / **setPivotCentered**(bool pivotCentered)
* *Getter*: bool **isPivotBaseline**() / **isPivotCentered**() const

Controls the local-space pivot point. `pivotBaseline` moves the pivot to the text baseline; `pivotCentered` centres it on the bounding box.

---

## Method details

### createText

* bool **createText**()

Lays the text out and builds its geometry now, on the CPU; the renderer uploads it when it draws. It
is normally optional because the UI system builds and rebuilds text automatically, once a frame.
Use it when a script needs the size of a new text right away, as `getWidth()` still returns the old one
until then:

=== "Lua"

    ```lua
    text.text = "Game over"
    text:createText()
    local width = text.width
    ```

=== "C++"

    ```cpp
    text.setText("Game over");
    text.createText();
    unsigned int width = text.getWidth();
    ```

---

### appendText

* void **appendText**(const std::string& text)

Adds to the end of the string, tags included. Paragraphs that were already laid out are reused, so a log can grow long; see [Chat and logs](../../manual/rich-text.md#chat-and-logs).

---

### getPlainText

* std::string **getPlainText**() const

The string without its tags, as it reads on screen: paragraphs are separated by line breaks and the cells of a table by tabs. It returns the string itself when [richText](#richtext) is off.

---

### escapeTags

* static std::string **escapeTags**(const std::string& text)

Returns `text` written so a rich text shows its brackets instead of reading them as tags. Use it for names and messages that players type.

---

### select / selectAll / deselect

* void **select**(int start, int end)
* void **selectAll**()
* void **deselect**()
* int **getSelectionStart**() const
* int **getSelectionEnd**() const
* std::string **getSelectedText**() const

The selection as a range of characters, from `start` up to `end`, counted like [getNumChars](#getnumchars) without tags and line breaks. It works on any text, [selectable](#selectable) or not. One text of the scene has a selection at a time. `getSelectedText` gives it without tags, or an empty string.

=== "C++"
    ```cpp
    // a Copy button
    System::instance().setClipboardText(log.getSelectedText());
    ```

=== "Lua"
    ```lua
    -- a Copy button
    System.setClipboardText(log:getSelectedText())
    ```

---

### getAscent / getDescent / getLineGap / getLineHeight

* float **getAscent**() const
* float **getDescent**() const
* float **getLineGap**() const
* int **getLineHeight**() const

Font metrics in pixels for the current `fontSize`. Useful for precise cursor or selection rendering.

---

### getNumChars

* unsigned int **getNumChars**() const

Number of codepoints in the current string, excluding line breaks and tags; an icon counts as one. This differs from `strlen` for multi-byte UTF-8 input, and from the number of glyphs drawn: shaping can merge codepoints into one ligature or expand one into several marks.

---

### getCharPosition

* Vector2 **getCharPosition**(unsigned int index) const

Returns the local-space pen position after the codepoint at `index`, in logical (string) order. Codepoints that shaping merged into a single cluster share one position.

For a caret or a selection in text that can be right-to-left, this is not enough on its own, because logical order and screen order differ. [TextEdit](textedit.md) handles that case internally.

---

### getCharWidth

* float **getCharWidth**(uint32_t codepoint) const

Returns the advance width of `codepoint` in pixels at the current font size, taken from the first font in the chain that covers it. Returns `0` when the font is not loaded yet.

This is the advance of the glyph in isolation. It is not the width the codepoint takes inside a string, where shaping may change the form, apply kerning, or merge it into a ligature.

---

### getAABB / getWorldAABB

* [AABB](aabb.md) **getAABB**() const
* [AABB](aabb.md) **getWorldAABB**() const

Returns the axis-aligned bounding box of the rendered text in local or world space.

---

### shader

* *Setter:* `void setShader(const std::string& path)`
* *Getter:* `std::string getShader() const`

Project-relative path of the `ui` [shader file](../../manual/shader-files.md#ui-points-and-lines) (`.glsl`) or [shader graph](../../editor/shader-graphs.md) (`.shader`) the text draws with, such as `"shaders/outline.glsl"`. Its hooks see the font sample as `textureColor`. Empty (default) uses the scene's [defaultUIShader](scene.md#defaultuishader), or the engine built-in. Changing it reloads the component, and a shader that fails to build draws as the built-in one. It is the `shader` field of [UIComponent](uicomponent.md#shader); see [Custom Shaders](../../editor/custom-shaders.md).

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
    text.setShader("shaders/outline.glsl");
    text.setShaderUniform("strength", 0.8f);
    text.setShaderUniform("glowColor", Vector4(1.0f, 0.8f, 0.2f, 1.0f));
    ```

=== "Lua"

    ```lua
    text.shader = "shaders/outline.glsl"
    text:setShaderUniform("strength", 0.8)
    text:setShaderUniform("glowColor", Vector4(1, 0.8, 0.2, 1))
    ```

---

### setShaderTexture

* `void setShaderTexture(const std::string& name, const Texture& texture)`
* `Texture getShaderTexture(const std::string& name) const`

Sets a texture parameter the [shader](#shader) declares with `#pragma param texture2D` or `textureCube`, by name (see [Textures](../../manual/shader-files.md#textures)). An empty [Texture](texture.md) draws the declared default. The texture is bound again without reloading the component. `getShaderTexture` returns the texture set, empty when none.

=== "C++"

    ```cpp
    text.setShaderTexture("gradient", Texture("textures/gold_gradient.png"));
    ```

=== "Lua"

    ```lua
    text:setShaderTexture("gradient", Texture("textures/gold_gradient.png"))
    ```

---

## Callback event details

### onLinkClick / onLinkEnter / onLinkLeave

* *Property*: FunctionSubscribe<void(std::string)\> **onLinkClick**, **onLinkEnter**, **onLinkLeave** of the [TextComponent](textcomponent.md)
* *Callback*: void(std::string link)

Called when a link of a rich text is clicked, and when the mouse comes over it and leaves. `link` is the value of its `[url]` tag.

=== "C++"
    ```cpp
    label.getComponent<TextComponent>().onLinkClick.add("help", [](std::string link){
        openPage(link);
    });
    ```

=== "Lua"
    ```lua
    label:getTextComponent().onLinkClick:add("help", function(link)
        openPage(link)
    end)
    ```

---

### onHintEnter / onHintLeave

* *Property*: FunctionSubscribe<void(std::string)\> **onHintEnter**, **onHintLeave** of the [TextComponent](textcomponent.md)
* *Callback*: void(std::string hint)

Called when the mouse comes over a `[hint]` of a rich text and leaves it. While `onHintEnter` has a handler, the built-in box doesn't show, so the game draws its own.
