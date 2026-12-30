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
| `lodBias` | C++ \| Lua |
| `shader` | C++ \| Lua |
| `shaderUniforms` | C++ |
| `collisionRadius` | C++ \| Lua |
| `collisionHeight` | C++ \| Lua |

## Methods

| Name | Languages |
| --- | --- |
| void `setShaderUniform(name, value)` | Lua |
| Vector4 `getShaderUniform(name)` | Lua |

Slopes are in degrees. `minHeight` and `maxHeight` are fractions of the terrain's `maxHeight`. `windSway` bends the instances toward the scene [wind](../../manual/shader-files.md#wind) with the engine's `shaders/wind.glsl`: how far their tips move in 10 m/s, with the base still (`0`, the default, keeps them still). `shader` names a mesh [shader file](../../manual/shader-files.md) the instances draw with instead, such as grass that parts round the player; the layer still sets its `windSway` and `windSwayHeight` (the mesh's height) parameters, so a file that declares them sways with the layer. Its offsets are not clamped to the wind's reach. `shaderUniforms` holds the values of the file's other parameters, a `Vector4` by name; a parameter without one keeps its declared default. `lodBias` above `1` (the default) keeps the detail of the mesh for longer, as [Mesh.lodBias](mesh.md#lodenabled-lodbias) does.

A change to a layer of a running scene counts once the terrain is told:

=== "C++"

    ```cpp
    TerrainComponent& land = scene.getComponent<TerrainComponent>(terrain.getEntity());
    ShaderUniforms::set(land.foliageLayers[0].shaderUniforms, "tint", Vector4(0.8f, 0.6f, 0.2f, 1.0f));
    land.needUpdateFoliage = true;
    ```

=== "Lua"

    ```lua
    local land = terrain:getTerrainComponent()
    local layers = land.foliageLayers
    layers[1]:setShaderUniform("tint", Vector4(0.8, 0.6, 0.2, 1))
    land.foliageLayers = layers
    land.needUpdateFoliage = true
    ```

`collisionRadius` above `0` makes the instances solid, as part of the [terrain's body](../../manual/terrain.md#terrain-collision): a capsule of that radius from the foot of the instance up to `collisionHeight` (`2` by default, `0` makes a sphere), both in the size of the model. The body reads them when it loads.
