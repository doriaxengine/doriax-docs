---
description: Character2D API reference, a walking 2D character moved with Box2D's mover queries, with ramps, moving platforms and ground detection.
---

# Character2D

## Description

`Character2D` moves a 2D character through the Box2D world. It walks along the ground and up
ramps that are not too steep, slides down the ones that are, keeps to the ground going down,
rides moving and turning platforms, stops at walls and ceilings, and falls with gravity. It is
a capsule that the physics system moves with Box2D's mover queries, not a rigid body: it never
tips over, never bounces and never slides on its own when it stands still.

The character is a [Character2DComponent](character2dcomponent.md) on the entity. In a 2D scene,
add it with **Add 2D Character** in the entity's right-click menu in the Structure panel, with
**New component → 2D Character** in the Properties window, or as a new entity with
**Create entity → Physics → Character 2D**. The entity needs no [Body2D](body2d.md) and cannot
have one, since both would move the same Transform. A static Body2D under it is the ground.

The capsule stands on the entity origin, its feet, and always stays upright against the scene's
2D gravity, or along +Y when there is none. It needs a uniform, positive scale. Put its sprite in
a child entity: the child can flip with a negative scale to face left, and turning the entity
turns only what it draws, never the capsule.

Get the handle with `Character2D(scene, entity)`, or with
[getCharacter2D](object.md#getcharacter2d) of an [Object](object.md), which also adds the
component to an entity that has none. A script sets where it wants to walk with
[moveVelocity](#movevelocity) and jumps with [jump](#jump). Each fixed step the physics system
applies gravity, moves the character and writes its position to the entity's transform, drawn
[between steps](../../manual/physics.md#smooth-motion-between-steps) like a body.

Sizes are in points and velocities in points per second, as for [Body2D](body2d.md). The physics
system works in meters, divided by the [points to meter scale](#getpointstometerscale). It needs
**2D Physics**, on by default in [Project Settings → Build](../../editor/project-settings.md#physics-backends).

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    Character2D character(scene, entity);

    character.setMoveVelocity(Vector2(direction * 240.0f, 0.0f));
    if (character.isOnGround() && Input::isKeyPressed(D_KEY_SPACE)){
        character.jump(460.0f);
    }
    ```

=== "Lua"

    ```lua
    local character = Character2D(self.scene, self.entity)

    character.moveVelocity = Vector2(direction * 240, 0)
    if character:isOnGround() and Input.isKeyPressed(Input.KEY_SPACE) then
        character:jump(460)
    end
    ```

The setters refuse NaN and infinite values, log an error, and keep the old value, so a
division by zero in a script does not lose the character.

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| Vector2 | [moveVelocity](#movevelocity) | `(0,0)` | C++ \| Lua |
| Vector2 | [linearVelocity](#linearvelocity) | `(0,0)` | C++ \| Lua |
| Vector2 | [position](#position) | — | C++ \| Lua |
| float | [maxSlopeAngle](#maxslopeangle) | `45` | C++ \| Lua |
| float | [stepDown](#stepdown) | `16` | C++ \| Lua |
| float | [gravityFactor](#gravityfactor) | `1` | C++ \| Lua |
| float | [airControl](#aircontrol) | `1` | C++ \| Lua |
| bool | [kinematic](#kinematic) | `false` | C++ \| Lua |
| uint16_t | [categoryBitsFilter](#categorybitsfilter-maskbitsfilter) | `1` | C++ \| Lua |
| uint16_t | [maskBitsFilter](#categorybitsfilter-maskbitsfilter) | `0xFFFF` | C++ \| Lua |
| float | [pointsToMeterScale](#getpointstometerscale) | `64` | C++ \| Lua *(read-only)* |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [jump](#jump) | C++ \| Lua |
| [Character2DGroundState](#character2dgroundstate) | [getGroundState](#ground-detection) | C++ \| Lua |
| bool | [isOnGround](#ground-detection) | C++ \| Lua |
| bool | [isSupported](#ground-detection) | C++ \| Lua |
| Vector2 | [getGroundNormal](#ground-detection) | C++ \| Lua |
| Vector2 | [getGroundVelocity](#ground-detection) | C++ \| Lua |
| Entity | [getGroundEntity](#ground-detection) | C++ \| Lua |
| bool | [setShape](#setshape) | C++ \| Lua |
| float | getHeight | C++ \| Lua |
| float | getRadius | C++ \| Lua |
| void | [load](#load) | C++ \| Lua |
| void | [setBitsFilter](#categorybitsfilter-maskbitsfilter) | C++ \| Lua |
| float | [getPointsToMeterScale](#getpointstometerscale) | C++ |
| [Character2DComponent](character2dcomponent.md) | getCharacter2DComponent | Lua |

## Enumerations

### Character2DGroundState

* **ON_GROUND**: standing on something it can walk on.
* **ON_STEEP_GROUND**: touching a slope steeper than [maxSlopeAngle](#maxslopeangle). It slides
  down and cannot walk up it.
* **IN_AIR**: standing on nothing. Touching only a wall or a ceiling counts as in the air.

## Property details

### moveVelocity

* *Setter:* `void setMoveVelocity(Vector2)`
* *Getter:* `Vector2 getMoveVelocity() const`

The velocity the character walks with, in points per second. Only its part across the up
direction is used, X with the default gravity, so it never makes the character rise or fall.
It is kept until changed: set it every frame from input, and set it to zero to stop.

On the ground the character walks along the ground at this speed, plus the velocity of what it
stands on, so it rides moving platforms. Up and down a ramp it keeps the speed, measured along
the ramp. A wall, or a slope steeper than [maxSlopeAngle](#maxslopeangle), stops it. In the
air, [airControl](#aircontrol) sets how much of it applies.

`moveVelocity` can be set from `onUpdate` or `onFixedUpdate`: it is a request the next step
reads, not a pose.

---

### linearVelocity

* *Setter:* `void setLinearVelocity(Vector2)`
* *Getter:* `Vector2 getLinearVelocity() const`

The velocity the last step moved the character with, in points per second, gravity, jumps and
the ground's velocity included. On the ground it runs along the ground, so standing still on
ground that does not move reads zero, and standing on a moving platform reads the platform's
velocity. A wall or a ceiling takes out the part that points into it.

Setting a velocity that points away from the ground, up with the default gravity, launches the
character, like a jump pad. In the air it is where the next step starts, so setting an upward
velocity there makes a double jump. From there [airControl](#aircontrol) steers its part across
towards [moveVelocity](#movevelocity), as after a jump. On the ground, a velocity along the
ground or into it changes nothing: the next step walks with `moveVelocity`.

---

### position

* *Setter:* `void setPosition(Vector2)`
* *Getter:* `Vector2 getPosition() const`

The feet of the character, in world points, as of the last fixed step. The entity is drawn
between steps, so a camera that follows the character reads the entity's world position
instead. Setting it teleports the character and the entity's transform at once and finds the
ground again, so [isOnGround](#ground-detection) is right before the next step. It keeps its
velocity, so a respawn also sets [linearVelocity](#linearvelocity) to zero. Called while the
physics world steps, such as from a contact callback, the teleport waits for the next step. The
Z of the transform stays as it is.

Moving the entity's [Object](object.md) transform from a script or an animation also teleports
the character, at the next step.

At rest the feet can sit up to Box2D's linear slop inside the ground, 0.005 m or about a third
of a point at 64 points per meter, as bodies do.

---

### maxSlopeAngle

The steepest ground that the character walks on, from `0` to `90` degrees. It is in degrees,
or radians when [Engine::useDegrees](engine.md#usedegrees) is off. Steeper ground reports `ON_STEEP_GROUND`: the
character slides down it, and walking into it does not climb it.

There is no step climbing. The rounded bottom of the capsule rolls over a low edge by itself, up
to about `radius * (1 - cos(maxSlopeAngle))`, 4.7 points for the default capsule. A higher
step stops the character like a wall, and it jumps onto it.

---

### stepDown

How far, in points, the character follows the ground down when it walks off a ledge or over
the top of a ramp, so that it does not leave the ground and fall a short way at each one. It
only applies going down, never while the character rises or jumps, and only onto ground it can
walk on. `0` turns it off. Unlike the capsule, it is not scaled with the entity.

---

### gravityFactor

Scales the scene's 2D gravity for this character. `0` makes it fly where
[moveVelocity](#movevelocity) and [linearVelocity](#linearvelocity) take it. Up always points
away from the scene's gravity, whatever the factor.

---

### airControl

How much the character steers in the air, from `0` to `1`. `1` moves it in the air at
[moveVelocity](#movevelocity), so the speed across of a platform it left is gone after one step.
`0` keeps the velocity across it had when it left the ground, a platform's included, so a jump
follows its arc whatever the input. Values in between steer from that velocity towards
[moveVelocity](#movevelocity) at every fixed step. Sliding down a slope that is too steep,
input only steers away from the slope, never back into it.

---

### kinematic

A kinematic character is not simulated: no gravity, no `moveVelocity`, no jump. It stays where
its Transform is and follows it when a script, an animation or the network moves the entity. A
platform does not carry it. It finds its ground at every step, so `isOnGround` keeps working and
turns false when a platform moves out from under it. A jump asked for while it is kinematic is
dropped. On a multiplayer client the engine sets it for the characters that
[follow the server](../../manual/multiplayer.md#entity-physics).

---

### categoryBitsFilter / maskBitsFilter

* *Setter:* `void setCategoryBitsFilter(uint16_t)`, `void setMaskBitsFilter(uint16_t)`
* *Getter:* `uint16_t getCategoryBitsFilter() const`, `uint16_t getMaskBitsFilter() const`
* `void setBitsFilter(uint16_t category, uint16_t mask)` sets both.

What the character is and what it collides with, as for
[2D shapes](body2d.md#setbitsfilter): a shape blocks the character only when the shape's
category shares a bit with the character's mask, and the shape's mask shares a bit with the
character's category. In the editor they are the **Category** and **Mask** rows under
**Collision** in the 2D Character's properties. They are read at every fixed step, so standing
on something it now leaves out, the character falls from the next step.

A character that walks through the bodies of category 4, like a ghost through crates:

=== "C++"

    ```cpp
    character.setBitsFilter(0x0001, 0xFFFF & ~0x0004);
    ```

=== "Lua"

    ```lua
    character:setBitsFilter(0x0001, 0xFFFB)
    ```

## Method details

### jump

* `void jump(float speed)`

At the next fixed step, if the character stands on ground it can walk on, it leaves with this
upward speed in points per second, added to the velocity of the ground. From the next step
[airControl](#aircontrol) steers its speed across: at `0` the jump keeps the speed of the
platform it jumps from, and at the default `1` it moves at [moveVelocity](#movevelocity)
instead. A rising platform's upward speed adds to the jump either way. A jump asked for in the air, or on a slope that is too steep, is
dropped at that step and never waits for the landing. For a double jump, set
[linearVelocity](#linearvelocity) in the air instead. A ceiling stops the rise at once.

A jump rises a little under `speed * speed / (2 * g * pointsToMeterScale)` points, with `g`
the character's gravity in meters per second squared: `460` rises about 165 points with the
default gravity and 64 points per meter.

---

### Ground detection

* `Character2DGroundState getGroundState() const`
* `bool isOnGround() const`: `ON_GROUND`
* `bool isSupported() const`: `ON_GROUND` or `ON_STEEP_GROUND`
* `Vector2 getGroundNormal() const`
* `Vector2 getGroundVelocity() const`: in points per second, how fast the ground carried the character in the last step, turning included
* `Entity getGroundEntity() const`: the body it stands on or slides down, `NULL_ENTITY` in the air or once that body is gone

The state of the last fixed step. Use `isOnGround` to allow a jump and `isSupported` to choose
between a walking and a falling animation, so the character does not play its falling clip
while it slides down a steep slope. A gap between two steep slopes that the capsule cannot
slide down holds it up, and counts as `ON_GROUND`.

In a script's `init` the scene's bodies may not be built yet, and the character reads `IN_AIR`.
It finds its ground again when the scene finishes loading, and at its first fixed step.

=== "Lua"

    ```lua
    local color = Vector4(0.95, 0.78, 0.25, 1)
    if not character:isSupported() then
        color = Vector4(1, 1, 1, 1) -- falling
    end
    ```

---

### setShape

* `bool setShape(float height, float radius)`

Changes the capsule while the character keeps playing, for example to crouch. The feet stay
where they are. It returns `false` and keeps the old capsule when the new one would overlap a
body the character collides with, so a crouching character cannot stand up under a low
ceiling. The sizes are in points and scaled with the entity, and a height under twice the radius
makes a circle. It also returns `false` while the physics world steps, from a contact callback
for example. On a character that is not loaded yet, it sets the size it starts with and returns
`true`.

=== "Lua"

    ```lua
    if Input.isKeyPressed(Input.KEY_DOWN) then
        character:setShape(32, 16)
    elseif not character:setShape(64, 16) then
        -- still under something low, stays crouched
    end
    ```

---

### load

* `void load()`

Starts the character again from its Transform: it takes the entity's position, drops its
velocity and finds its ground. The physics system loads each character when the scene loads,
after the bodies are built, and the methods that read the character load it when a script's
`init` runs first. Nothing else needs a reload, because the component values are all read at
every fixed step.

---

### getPointsToMeterScale

* `float getPointsToMeterScale() const`

The points per meter of the scene's 2D physics, `pointsToMeterScale` in Lua. Sizes and
velocities of the character are in points and divided by it, while the scene's
[2D gravity](scene.md#gravity2d) is in meters per second squared.

## What it collides with

The capsule is not a body in the Box2D world. Each fixed step, once the bodies have moved, the
physics system moves it against their shapes:

- Static, kinematic and dynamic bodies block it. It stands on any of them and rides it when it
  moves or turns. It leaves with that velocity when it jumps or walks off, and
  [airControl](#aircontrol) decides how much of it stays across.
- A kinematic body that moves into the character pushes it, as a moving platform does.
- It never pushes dynamic bodies and does not weigh on them: walking into a crate stops it at
  the crate. A dynamic body that moves into the character shoves it at that body's speed, but
  never into static ground or a wall. Held there, the body passes through it, so a crate that
  falls on the character ends up around it instead of pressing it through the floor.
- Sensors never block it, and it sends them no events.
- Nothing hits the character: bodies pass through it, rays do not find it, and characters pass
  through each other.
- The [2D wind](body2d.md#affectedbywind-winddrag-windlift-windwake) does not move it. To push it,
  change its [linearVelocity](#linearvelocity) or [moveVelocity](#movevelocity).

To react when the character reaches a place, compare its [position](#position) with that place
in a script.

## Differences from Character3D

[Character3D](character3d.md) is the 3D counterpart, on Jolt Physics. Next to it, a
Character2D:

- Has no `stepUp`: it rolls over low edges only and jumps onto steps.
- Never pushes bodies or weighs on them, so it has no `mass` or `maxStrength`.
- Has no inner body: rays, sensors and contact events do not see it, and other characters pass
  through it.
- Drops a jump asked for away from walkable ground, where a Character3D jumps from anywhere.
- Walks up a ramp as fast as down it.
- Reads a `linearVelocity` without the part a wall or the ground stops.
- Has no `NOT_SUPPORTED` state, `supportAngle`, `padding`, `getGroundPosition` or
  `isSlopeTooSteep`.
- Works in points and points per second.
