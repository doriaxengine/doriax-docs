---
description: TerrainFoliageLayer API reference (C++ and Lua).
---

# TerrainFoliageLayer

One foliage layer of a [Terrain](terrain.md): which model it scatters, where, and how densely. `TerrainFoliageLayer()` creates one in Lua.

## Properties

| Name | Languages |
| --- | --- |
| `meshPath` | C++ \| Lua |
| `densityMap` | C++ \| Lua |
| `density` | C++ \| Lua |
| `minScale` | C++ \| Lua |
| `maxScale` | C++ \| Lua |
| `rotationJitter` | C++ \| Lua |
| `alignToNormal` | C++ \| Lua |
| `minSlope` | C++ \| Lua |
| `maxSlope` | C++ \| Lua |
| `minHeight` | C++ \| Lua |
| `maxHeight` | C++ \| Lua |
| `drawDistance` | C++ \| Lua |
| `minDrawDistance` | C++ \| Lua |
| `seed` | C++ \| Lua |
| `castShadows` | C++ \| Lua |
| `windSway` | C++ \| Lua |
| `shader` | C++ \| Lua |
| `collisionRadius` | C++ \| Lua |
| `collisionHeight` | C++ \| Lua |

Slopes are in degrees. `minHeight` and `maxHeight` are fractions of the terrain's `maxHeight`. `windSway` bends the instances toward the scene [wind](../../manual/shader-files.md#wind) with the engine's `shaders/wind.glsl`: how far their tips move in 10 m/s, with the base still (`0`, the default, keeps them still). `shader` names a mesh [shader file](../../manual/shader-files.md) the instances draw with instead, such as grass that parts round the player; the layer still sets its `windSway` and `windSwayHeight` (the mesh's height) parameters, so a file that declares them sways with the layer. The file's other parameters keep their declared defaults, and its offsets are not clamped to the wind's reach.

`collisionRadius` above `0` makes the instances solid, as part of the [terrain's body](../../manual/terrain.md#terrain-collision): a capsule of that radius from the foot of the instance up to `collisionHeight` (`2` by default, `0` makes a sphere), both in the size of the model. The body reads them when it loads.
