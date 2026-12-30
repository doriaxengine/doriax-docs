---
description: ImageComponent API reference (C++ and Lua).
---

# ImageComponent

The nine-patch settings of an [Image](image.md) and the part of the texture it shows. In Lua, get it with `image:getImageComponent()`.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Languages |
| --- | --- |
| `patchMarginLeft` | C++ \| Lua |
| `patchMarginRight` | C++ \| Lua |
| `patchMarginTop` | C++ \| Lua |
| `patchMarginBottom` | C++ \| Lua |
| `patchScale` | C++ \| Lua |
| `textureScaleFactor` | C++ \| Lua |
| `frame` | C++ |
| `frames` | C++ |
| `fillAmount` | C++ \| Lua |
| `fillDirection` | C++ \| Lua |
| `needUpdatePatches` | C++ \| Lua |

Set `needUpdatePatches` after changing the margins, `patchScale`, `textureScaleFactor`, `frame`,
`fillAmount` or `fillDirection`. See [Image.fillAmount](image.md#fillamount). The header of a
panel and the text of a text edit stand inside the margins: set `needUpdatePanel` or
`needUpdateTextEdit` of their component too, as the functions of [Image](image.md) do.

`frame` is the part of the texture shown, with a `name`, a `rect` and a `region`, and `frames`
are the ones [Image.setFrame](image.md#setframe) finds by name. A script uses
[Image.textureRect](image.md#texturerect) and [Image.addFrame](image.md#addframe).
