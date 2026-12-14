---
description: TextComponent API reference (C++ and Lua).
---

# TextComponent

The data behind a [Text](text.md). In Lua, get it with `text:getTextComponent()`.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Languages |
| --- | --- |
| `loaded` | C++ \| Lua (read-only) |
| `font` | C++ \| Lua |
| `text` | C++ \| Lua |
| `fontSize` | C++ \| Lua |
| `multiline` | C++ \| Lua |
| `maxTextSize` | C++ \| Lua |
| `align` | C++ \| Lua |
| `visibleCharacters` | C++ \| Lua |
| `richText` | C++ \| Lua |
| `boldFont` | C++ (in `rich`) \| Lua |
| `italicFont` | C++ (in `rich`) \| Lua |
| `boldItalicFont` | C++ (in `rich`) \| Lua |
| `iconTexture` | C++ (in `rich`) \| Lua |
| `icons` | C++ (in `rich`) |
| `outlineSize` | C++ \| Lua |
| `outlineColor` | C++ \| Lua |
| `shadowOffset` | C++ \| Lua |
| `shadowColor` | C++ \| Lua |
| `selectable` | C++ \| Lua |
| `selectionColor` | C++ \| Lua |
| `selectionAnchor` | C++ \| Lua |
| `selectionEnd` | C++ \| Lua |
| [`onLinkClick`](text.md#onlinkclick-onlinkenter-onlinkleave) | C++ \| Lua |
| [`onLinkEnter`](text.md#onlinkclick-onlinkenter-onlinkleave) | C++ \| Lua |
| [`onLinkLeave`](text.md#onlinkclick-onlinkenter-onlinkleave) | C++ \| Lua |
| [`onHintEnter`](text.md#onhintenter-onhintleave) | C++ \| Lua |
| [`onHintLeave`](text.md#onhintenter-onhintleave) | C++ \| Lua |
| `charPositions` | C++ \| Lua (read-only) |
| `fixedWidth` | C++ \| Lua |
| `fixedHeight` | C++ \| Lua |
| `pivotBaseline` | C++ \| Lua |
| `pivotCentered` | C++ \| Lua |
| `needReloadAtlas` | C++ \| Lua |
| `needUpdateText` | C++ \| Lua |

### rich

The variant fonts and the icons are only kept by the texts that use them, so the others stay
small. In C++ they are in `rich`: read with `text.rich->boldFont`, which gives the defaults for a
text that has none, and write with `text.rich.edit().boldFont = "fonts/Bold.ttf"`, which makes the
part at the first write. In Lua they are plain fields of the component, as the table shows.

Set `needUpdateText` after changing the text or layout fields, and also `needReloadAtlas` after changing `font`, `fontSize`, `richText` or one of the style fonts. `visibleCharacters` and `outlineColor` need no flag. Colors are linear, while the properties of [Text](text.md) take sRGB. `font` comes to Lua as a table of four font paths, and takes back only a table of four.
