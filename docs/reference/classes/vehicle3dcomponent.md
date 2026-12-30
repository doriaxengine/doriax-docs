---
description: Vehicle3DComponent and Vehicle3DAxle API reference (C++ and Lua).
---

# Vehicle3DComponent

The data of a [Vehicle3D](vehicle3d.md), on the entity of its [Body3D](body3d.md). In the editor it is
**3D Vehicle** in **New component**. In Lua, get it with `vehicle:getVehicle3DComponent()`.

## Properties

| Name | Default | Languages |
| --- | --- | --- |
| `axles` | `{}` | C++ \| Lua |
| `topSpeed` | `40` | C++ \| Lua |
| `acceleration` | `6` | C++ \| Lua |
| `braking` | `10` | C++ \| Lua |
| `gears` | `5` | C++ \| Lua |
| `grip` | `1.2` | C++ \| Lua |
| `steerTime` | `0.2` | C++ \| Lua |
| `bodyRoll` | `0.5` | C++ \| Lua |
| `assist` | `1` | C++ \| Lua |
| `throttle` | `0` | C++ \| Lua |
| `steering` | `0` | C++ \| Lua |
| `brake` | `0` | C++ \| Lua |
| `handbrake` | `0` | C++ \| Lua |

All of them are read at every fixed step, the axles too, so a change needs no reload. A parked
vehicle sleeps: call [activate](body3d.md#activate-deactivate) on its body to see a change of its
wheels or suspension. In Lua `axles` is a copy: change it and set it back, or use the
[methods of Vehicle3D](vehicle3d.md#axles).

## Vehicle3DAxle

| Name | Default | Description |
| --- | --- | --- |
| `leftWheel`, `rightWheel` | `NULL_ENTITY` | Entities under the vehicle, where they rest on flat ground |
| `wheelRadius` | `0.35` | Scaled with the entity, like the shapes of the body |
| `wheelWidth` | `0.25` | |
| `steerAngle` | `0` | How far it steers, always in degrees; below `0` turns the other way |
| `driven` | `false` | Pulled by the engine |
| `handbrake` | `false` | Held by the handbrake |
| `grip` | `1` | Times the vehicle's; less at the back slides more |
| `suspensionTravel` | `0.15` | How far the wheels go up, and down, from their rest, in m |
| `suspensionFrequency` | `1.8` | In Hz; more is stiffer |
| `suspensionDamping` | `0.5` | `1` stops the bouncing at once |
