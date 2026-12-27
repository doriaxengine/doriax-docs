---
description: Joint2D API reference (C++ and Lua).
---

# Joint2D

Box2D joint constraint.

**Inherits:** [EntityHandle](entityhandle.md)

## Methods

| Name | Languages |
| --- | --- |
| [`setDistanceJoint`](#setdistancejoint) | C++ \| Lua |
| `setRevoluteJoint` | C++ \| Lua |
| `setPrismaticJoint` | C++ \| Lua |
| [`setMouseJoint`](#setmousejoint) | C++ \| Lua |
| `setWheelJoint` | C++ \| Lua |
| `setWeldJoint` | C++ \| Lua |
| `setMotorJoint` | C++ \| Lua |
| `getType` | C++ \| Lua |
| [`setLimits`](#limits-and-motor) | C++ \| Lua |
| [`setLimitsEnabled` / `isLimitsEnabled`](#limits-and-motor) | C++ \| Lua (property `limitsEnabled`) |
| [`getLimitsMin` / `getLimitsMax`](#limits-and-motor) | C++ \| Lua (read-only properties `limitsMin` / `limitsMax`) |
| [`setMotorEnabled` / `isMotorEnabled`](#limits-and-motor) | C++ \| Lua (property `motorEnabled`) |
| [`setMotorTargetVelocity` / `getMotorTargetVelocity`](#limits-and-motor) | C++ \| Lua (property `motorTargetVelocity`) |
| [`setMotorMaxForce` / `getMotorMaxForce`](#limits-and-motor) | C++ \| Lua (property `motorMaxForce`) |
| [`getCurrentPosition`](#limits-and-motor) | C++ \| Lua |
| `getJoint2DComponent` ([Joint2DComponent](joint2dcomponent.md)) | Lua |

## Limits and motor

A **revolute**, **prismatic** or **wheel** joint can stop at limits and drive its bodies with a
motor: a door that opens only so far, a flipper, a lift, a wheel that turns on its own. On other
joint types the values are kept but do nothing.

| Property | Default | Revolute | Prismatic | Wheel |
| --- | --- | --- | --- | --- |
| `limitsEnabled` | `false` | turns the limits on | same | same |
| `limitsMin` / `limitsMax` | `0` | angle | points along the axis | points along the axis (suspension) |
| `motorEnabled` | `false` | turns the motor on | same | same |
| `motorTargetVelocity` | `0` | angle per second | points per second | angle per second |
| `motorMaxForce` | `0` | torque limit, N·m | force limit, N | torque limit, N·m |

* Angles are in degrees, or radians when `Engine::useDegrees` is `false`, and grow
  counter-clockwise. `bodyB` is the one that turns or slides, measured from `bodyA`.
* `0` is the pose the bodies have when the joint is made. A joint rebuilt during play starts again
  from the pose of that moment.
* A revolute joint's limits go up to about 178 degrees each way.
* `setLimits(min, max)` also turns the limits on.
* `motorMaxForce` `0` means no limit. With a limit, a heavy body may turn slower than asked or
  not at all. A motor at velocity `0` with a small limit works as friction.
* `getCurrentPosition` gives the angle of a revolute joint or the position of a prismatic one, and
  `0` for the other types and during a physics step.

The setters change the live joint at once and wake its bodies; one called from a physics callback
takes effect after the step. The values are also stored on the
[Joint2DComponent](joint2dcomponent.md) and saved with the scene. In the editor they are the
**Limits** and **Motor** sections of the joint.

=== "C++"

    ```cpp
    // a flipper: rests at -30 degrees, a key swings it to 30
    Joint2D hinge(&scene);
    hinge.setRevoluteJoint(table.getEntity(), flipper.getEntity(), Vector2(-120, -300));
    hinge.setLimits(-30.0f, 30.0f);
    hinge.setMotorMaxForce(80.0f);
    hinge.setMotorEnabled(true);

    // every frame
    hinge.setMotorTargetVelocity(Input::isKeyPressed(D_KEY_Z) ? 900.0f : -900.0f);
    ```

=== "Lua"

    ```lua
    -- a flipper: rests at -30 degrees, a key swings it to 30
    local hinge = Joint2D(scene)
    hinge:setRevoluteJoint(table.entity, flipper.entity, Vector2(-120, -300))
    hinge:setLimits(-30, 30)
    hinge.motorMaxForce = 80
    hinge.motorEnabled = true

    -- every frame
    hinge.motorTargetVelocity = Input.isKeyPressed(Input.KEY_Z) and 900 or -900
    ```

## Method details

### setDistanceJoint

* `void setDistanceJoint(Entity bodyA, Entity bodyB)`
* `void setDistanceJoint(Entity bodyA, Entity bodyB, Vector2 worldAnchorOnBodyA, Vector2 worldAnchorOnBodyB, bool rope)`

Keeps two bodies at the distance their anchors have when the joint is created. The first form anchors at each body's position, the second takes anchors in world space. With `rope` set to `true` the joint acts like a rope: the bodies can move closer, but never farther apart than that distance. This is the **Rope** option of a Distance joint in the editor.

=== "C++"

    ```cpp
    // the weight hangs at most 150 points below the hook
    Joint2D rope(&scene);
    rope.setDistanceJoint(hook.getEntity(), weight.getEntity(), Vector2(0, 200), Vector2(0, 50), true);
    ```

=== "Lua"

    ```lua
    -- the weight hangs at most 150 points below the hook
    local rope = Joint2D(scene)
    rope:setDistanceJoint(hook.entity, weight.entity, Vector2(0, 200), Vector2(0, 50), true)
    ```

---

### setMouseJoint

* `void setMouseJoint(Entity bodyA, Entity bodyB, Vector2 target)`

Grabs the dynamic `bodyA` at `target`, in world space, and holds that point there with a soft
spring, so the body hangs from it and swings to rest. The target stays fixed in the world:
`bodyB` must be another body but takes no force and doesn't carry the target, and `bodyA`
still collides with it. Removing or disabling `bodyB` releases `bodyA`, and the joint comes
back when `bodyB` does.
