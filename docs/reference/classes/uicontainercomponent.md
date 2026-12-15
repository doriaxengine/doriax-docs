---
description: UIContainerComponent API reference (C++ and Lua).
---

# UIContainerComponent

The data behind a [Container](container.md). In Lua, get it with `container:getUIContainerComponent()`.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Languages |
| --- | --- |
| `type` | C++ \| Lua |
| `useAllWrapSpace` | C++ \| Lua |
| `wrapCellWidth` | C++ \| Lua |
| `wrapCellHeight` | C++ \| Lua |
| `fitChildren` | C++ \| Lua |
| `spacing` | C++ \| Lua |
| `lineSpacing` | C++ \| Lua |
| `paddingLeft` | C++ \| Lua |
| `paddingTop` | C++ \| Lua |
| `paddingRight` | C++ \| Lua |
| `paddingBottom` | C++ \| Lua |
| `numBoxes` | C++ \| Lua (read-only) |
| `boxes` | C++ |

`boxes` has a box for each visible child, in order, up to `numBoxes`, with its rect inside the container. `getBox(index)` gives one, and adds it when the child is still to come. A box's `expand` is what [setBoxExpand](container.md#setboxexpand) set; whether a child expands, and its stretch, are in its own [UILayoutComponent](uilayoutcomponent.md).
