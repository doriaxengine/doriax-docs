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
| `boldFont` | C++ \| Lua |
| `italicFont` | C++ \| Lua |
| `boldItalicFont` | C++ \| Lua |
| `iconTexture` | C++ \| Lua |
| `icons` | C++ |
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

Set `needUpdateText` after changing the text or layout fields, and also `needReloadAtlas` after changing `font`, `fontSize`, `richText` or one of the style fonts. `visibleCharacters` and `outlineColor` need no flag. Colors are linear, while the properties of [Text](text.md) take sRGB. `font` comes to Lua as a table of four font paths, and takes back only a table of four.
