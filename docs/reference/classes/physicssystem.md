---
description: PhysicsSystem API reference — Box2D and Jolt (C++ and Lua).
---

# PhysicsSystem

**Inherits:** [SubSystem](subsystem.md)

2D (Box2D) and 3D (Jolt) simulation. `scene:getPhysicsSystem()`.

## Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| Vector2 | gravity2D | `(0,-9.81)` | C++ \| Lua |
| Vector3 | gravity3D | `(0,-9.81,0)` | C++ \| Lua |
| Vector3 | gravity | `(0,-9.81,0)` | C++ \| Lua |
| float | pointsToMeterScale2D | `64.0` | C++ \| Lua |
| bool | lock3DBodies | `true` | C++ \| Lua |
| bool | interpolation | `true` | C++ \| Lua |
| bool | steppingWorld2D | `false` | C++ \| Lua *(read-only)* |
| bool | steppingWorld3D | `false` | C++ \| Lua *(read-only)* |

`gravity2D` and `gravity3D` set each world's gravity independently (m/s²); the legacy `gravity` / `setGravity(...)` sets both worlds at once and reads back the 3D value. The same values are exposed directly on [Scene](scene.md#gravity2d) — `scene.gravity2D` / `scene.gravity3D` — which is what the editor's scene **Physics** section edits and saves.

=== "Lua"

    ```lua
    local physics = scene:getPhysicsSystem()
    physics.gravity2D = Vector2(0, -20)
    physics.gravity3D = Vector3(0, -3.7, 0)
    ```

`lock3DBodies` decides whether 3D body access takes Jolt's body locks. Leave it on unless
you drive the world from a worker thread. It is ignored while `steppingWorld3D` is true,
since the step already holds those locks.

`interpolation` draws each 2D and 3D body between its poses at the last two fixed steps,
so bodies move smoothly at frame rates above the step rate. The entity's transform then
trails the body by less than one step: read the body pose for gameplay and the transform
for what follows the body on screen. Off, the transform holds the body pose of the last
step. See [Smooth motion between steps](../../manual/physics.md#smooth-motion-between-steps).

`steppingWorld2D` is true while the 2D world simulates, which is when `preSolve2D` and
`shouldCollide2D` run. `steppingWorld3D` is true while the 3D world simulates, which is
exactly when the 3D callbacks below run.

## Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [explode2D](#explode2d) | C++ \| Lua |

### explode2D

* `void explode2D(Vector2 position, float radius, float falloff, float impulsePerLength)`
* `void explode2D(Vector2 position, float radius, float falloff, float impulsePerLength, uint16_t maskBits)`

Pushes the 2D dynamic bodies around `position` away from it. Shapes within `radius` take the
full impulse, which fades to zero over `falloff` beyond it; both are in points. Each shape is
pushed by `impulsePerLength` for every metre of its outline facing the explosion, so big
crates fly less than small debris. A negative value pulls them in. `maskBits` picks the shape
categories it reaches, all by default. Circles, capsules and polygons are pushed; segments and
chains are not. It is refused while the world is stepping.

=== "Lua"

    ```lua
    function Bomb:explode()
        local position = Object(self.scene, self.entity).position
        self.scene:getPhysicsSystem():explode2D(Vector2(position.x, position.y), 120, 80, 2)
    end
    ```

## Events

**2D:** `beginContact2D`, `endContact2D`, `hitContact2D`, sensor contacts, `preSolve2D`, `shouldCollide2D`

**3D:** `onContactAdded3D`, `onContactPersisted3D`, `onContactRemoved3D`, `onBodyActivated3D`, `onBodyDeactivated3D`, `shouldCollide3D`

The 3D contact events and `shouldCollide3D` pass a [Collider3D](collider3d.md) for each side, a
Body3D, a Character3D or a ragdoll part; the activation events pass a [Body3D](body3d.md).

=== "Lua"

    ```lua
    RegisterEvent(self, physics.beginContact2D, "onHit")
    ```

See [Events](../../manual/events.md). Use `onFixedUpdate` for forces.

`clearSubscriptions()` removes every callback from these events, and
`removeSubscriptionsByTag(substring)` removes the ones whose tag contains `substring`.

!!! warning "A filter callback must return a value"
    `preSolve2D`, `shouldCollide2D`, and `shouldCollide3D` are the events whose return
    value is read. A Lua handler that falls off the end returns `nil`, which is read as
    `false` and **rejects the contact**. The `true` default only applies when nothing is
    subscribed at all, so always end the handler with an explicit `return`.

    ```lua
    function Trap:init()
        RegisterEvent(self, self.scene:getPhysicsSystem().shouldCollide3D, "shouldCollide")
    end

    function Trap:shouldCollide(colliderA, colliderB, offset, result)
        if colliderA.entity == self.ghostEntity then
            return false
        end
        return true          -- without this, nothing collides
    end
    ```

### Inside a 3D callback

3D events fire while Jolt is stepping, on a thread that already holds the body locks:

* Reading bodies is fine — velocity, position, ray casts. The engine uses Jolt's lock-free
  interfaces for the whole step.
* Changing a body is not. A velocity, position, rotation, force, impulse, `activate()` or
  `deactivate()` races with Jolt's other threads, and the call is not refused: do it in
  `onFixedUpdate`. Collision bits, a 3D character's `position` and joint motors wait for
  the next step on their own.
* `onContactRemoved3D` is the exception: Jolt holds both bodies there, so its sides only
  tell which entities parted. Reading their position or velocity trips a Jolt assertion in
  debug builds.
* Creating a body or joint is **refused** and logged; the next update retries it.
* Destroying one is **queued** and applied when the step ends, so removing a
  `Body3DComponent` from a callback tears its body down properly.

`onBodyActivated3D` and `onBodyDeactivated3D` are queued instead and run once the step is
over, and a 3D character's contacts once it has moved, so none of these limits apply to
them. See [What a 3D callback may do](../../manual/physics.md#what-a-3d-callback-may-do).

Anything else belongs in `onUpdate` or `onFixedUpdate`. Check `steppingWorld3D` when a
helper can be called from both places.
