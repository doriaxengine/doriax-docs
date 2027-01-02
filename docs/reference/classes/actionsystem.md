---
description: ActionSystem API reference (C++ and Lua).
---

# ActionSystem

**Inherits:** [SubSystem](subsystem.md)

Updates actions, animations, and particles.

## Methods

| Name | Languages |
| --- | --- |
| `actionStart` | C++ \| Lua |
| `actionStop` | C++ \| Lua |
| `actionPause` | C++ \| Lua |
| `particleActionReset` | C++ \| Lua |
| `getDuration` | C++ \| Lua |
| `getFrameDuration` | C++ \| Lua |
| `setTimeScale` / `getTimeScale` | C++ |
| `timeScale` | Lua |

`actionStart(entity, newRun)` resumes a paused action. With `newRun` true, the default, a
stopped action starts over from its `startOffset`, or from a random point with `randomStart`.

`getDuration(entity)` returns an action's length in seconds, and `getFrameDuration(frame)`
the length of one [ActionFrame](actionframe.md) of an animation. `particleActionReset(entity)`
stops a particle action and clears its particles.

`timeScale` is the speed of every action, animation and particle of the scene: `1` by default,
`0.5` for slow motion, and `0` to hold them. Physics and scripts keep their time. To slow the
physics too, use the [timeScale of the scene](scene.md#timescale), which multiplies this one.

## Events

| Event | Signature | Languages |
| --- | --- | --- |
| `onPostAnimation` | `void()` | C++ \| Lua |

`onPostAnimation` runs every frame once the scene's clips have posed their targets and the
transforms are updated: world positions of bones already show the clips' pose (networked
replicas move later in the frame). Bones posed there, also ones a clip keys, are skinned and
drawn this frame. It runs before the 2D and 3D IK and the ragdolls, so IK targets placed there,
as feet on the ground, are reached the same frame; ragdoll bones show the pose under the physics
there, and `getPosition` of the ragdoll gives its bodies. Each scene has its own, and while it has subscribers the scene updates its transforms once
more a frame. A script's subscription is removed with the script, like other events.

=== "C++"

    ```cpp
    REGISTER_EVENT(getScene()->getSystem<ActionSystem>()->onPostAnimation, onPostAnimation);
    ```

=== "Lua"

    ```lua
    RegisterEvent(self, self.scene:getActionSystem().onPostAnimation, "onPostAnimation")
    ```

See [Posing bones over the clips](../../manual/animation.md#posing-bones-over-the-clips).
