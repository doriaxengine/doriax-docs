---
description: UILayoutComponent API reference (C++ and Lua).
---

# UILayoutComponent

`UILayoutComponent` API exposed to Lua and C++ gameplay code.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Languages |
| --- | --- |
| `width` | C++ \| Lua |
| `height` | C++ \| Lua |
| `anchorPointLeft` | C++ \| Lua |
| `anchorPointTop` | C++ \| Lua |
| `anchorPointRight` | C++ \| Lua |
| `anchorPointBottom` | C++ \| Lua |
| `anchorOffsetLeft` | C++ \| Lua |
| `anchorOffsetTop` | C++ \| Lua |
| `anchorOffsetRight` | C++ \| Lua |
| `anchorOffsetBottom` | C++ \| Lua |
| `positionOffset` | C++ \| Lua |
| `pivot` | C++ \| Lua |
| `anchorPreset` | C++ \| Lua |
| `usingAnchors` | C++ \| Lua |
| `safeArea` | C++ \| Lua |
| `panel` | C++ \| Lua (read-only) |
| `containerBoxIndex` | C++ \| Lua (read-only) |
| `expand` | C++ \| Lua |
| `stretch` | C++ \| Lua |
| `scissor` | C++ \| Lua |
| `ignoreScissor` | C++ \| Lua |
| `ignoreEvents` | C++ \| Lua |
| `needUpdateSizes` | C++ \| Lua |

`expand` and `stretch` are for a child of a [Container](container.md): whether it takes a share of the free space, and how big. See [UILayout](uilayout.md#expand).
