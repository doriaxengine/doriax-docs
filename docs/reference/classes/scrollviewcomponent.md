---
description: ScrollViewComponent API reference (C++ and Lua).
---

# ScrollViewComponent

The data behind a [ScrollView](scrollview.md). In Lua, get it with `view:getScrollViewComponent()`.

## Properties

| Name | Languages |
| --- | --- |
| `verticalBar` | C++ \| Lua (read-only) |
| `horizontalBar` | C++ \| Lua (read-only) |
| `scrollVertical` | C++ \| Lua |
| `scrollHorizontal` | C++ \| Lua |
| `scroll` | C++ \| Lua |
| `wheelStep` | C++ \| Lua |
| `dragScroll` | C++ \| Lua |
| `autoHideBars` | C++ \| Lua |
| `followEnd` | C++ \| Lua |
| [`onScroll`](scrollview.md#onscroll) | C++ \| Lua |
| `content` | C++ \| Lua (read-only) |
| `maxScroll` | C++ \| Lua (read-only) |

The fields need no update flag: the [UISystem](uisystem.md) reads them every frame.
