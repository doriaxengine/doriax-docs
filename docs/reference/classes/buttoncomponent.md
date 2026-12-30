---
description: ButtonComponent API reference (C++ and Lua).
---

# ButtonComponent

`ButtonComponent` API exposed to Lua and C++ gameplay code.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Languages |
| --- | --- |
| `label` | C++ \| Lua (read-only) |
| `textureNormal` | C++ \| Lua |
| `textureHovered` | C++ \| Lua |
| `texturePressed` | C++ \| Lua |
| `textureDisabled` | C++ \| Lua |
| `frameHovered` | C++ |
| `framePressed` | C++ |
| `frameDisabled` | C++ |
| `colorNormal` | C++ \| Lua |
| `colorHovered` | C++ \| Lua |
| `colorPressed` | C++ \| Lua |
| `colorDisabled` | C++ \| Lua |
| `scaleHovered` | C++ \| Lua |
| `scalePressed` | C++ \| Lua |
| `transitionTime` | C++ \| Lua |
| `onPress` | C++ \| Lua |
| `onRelease` | C++ \| Lua |
| `pressed` | C++ \| Lua (read-only) |
| `hovered` | C++ \| Lua (read-only) |
| `disabled` | C++ \| Lua |
| `focusable` | C++ \| Lua |
| `needUpdateButton` | C++ \| Lua |

`frameHovered`, `framePressed` and `frameDisabled` are the parts of the texture shown in each state,
like the `frame` of an [ImageComponent](imagecomponent.md). One with an empty `rect` keeps the frame
of the image. A script uses [Button.setFrameHovered](button.md#stateframes).
