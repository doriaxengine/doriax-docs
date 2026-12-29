---
description: SoftBody3DComponent API reference (C++ and Lua).
---

# SoftBody3DComponent

The data a [SoftBody3D](softbody3d.md) is built from. In the editor it is **3D Soft Body** in
**New component**. In Lua, get it with `softBody:getSoftBody3DComponent()`.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Default | Languages |
| --- | --- | --- |
| `mass` | `1` | C++ \| Lua |
| `stiffness` | `1` | C++ \| Lua |
| `bendStiffness` | `0` | C++ \| Lua |
| `pressure` | `0` | C++ \| Lua |
| `damping` | `0.1` | C++ \| Lua |
| `friction` | `0.5` | C++ \| Lua |
| `restitution` | `0` | C++ \| Lua |
| `gravityFactor` | `1` | C++ \| Lua |
| `windFactor` | `0` | C++ \| Lua |
| `windVelocity` | `(0, 0, 0)` | C++ \| Lua |
| `windTurbulence` | `0.5` | C++ \| Lua |
| `vertexRadius` | `0.01` | C++ \| Lua |
| `iterations` | `5` | C++ \| Lua |
| `tethers` | `true` | C++ \| Lua |
| `maxDistance` | `0` | C++ \| Lua |
| `backstopDistance` | `0` | C++ \| Lua |
| `categoryBits` | `1` | C++ \| Lua |
| `maskBits` | `0xFFFF` | C++ \| Lua |
| `pinnedVertices` | `{}` | C++ \| Lua |
| `needReloadSoftBody` | `true` | C++ \| Lua |

`pressure`, `damping`, `friction`, `restitution`, `gravityFactor`, `vertexRadius` and the three
of the wind are read at every fixed step. The others are used when the soft body is built: set `needReloadSoftBody`,
or call [SoftBody3D::load](softbody3d.md#load), after changing them. The
[SoftBody3D](softbody3d.md) setters set the flag themselves.

These defaults are those of cloth. Added in the editor to a closed mesh, the component starts as
a ball instead, with `pressure`, `bendStiffness` and `iterations` set as
[pressure](softbody3d.md#pressure) describes.

`pinnedVertices` lists the indices of the welded vertices that follow the entity or its skin,
in the order [getVertexPosition](softbody3d.md#vertices) numbers them. See
[SoftBody3D](softbody3d.md) for what each field does.
