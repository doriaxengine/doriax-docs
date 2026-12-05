---
description: Character3D API reference — a walking 3D character on Jolt Physics' CharacterVirtual, with steps, ramps and ground detection.
---

# Character3D

## Description

`Character3D` moves a 3D character over the physics world: it walks along the ground, climbs
steps, walks up ramps that are not too steep, slides down the ones that are, keeps to the ground
going down, rides moving platforms, pushes dynamic bodies and falls with gravity. It is built on
**Jolt Physics' CharacterVirtual**, so it is not a rigid body: it never tips over, never bounces
and never slides on its own when it stands still.

The character is a [Character3DComponent](character3dcomponent.md) on the entity, added with
**Add 3D Character** in the entity's right-click menu in the Structure panel, or with
**New component → 3D Character** in the Properties window. Its capsule stands on the entity
origin, so a model whose origin is at its feet needs no offset. The entity needs no
[Body3D](body3d.md); a static Body3D under it is the ground.

Get the handle with `Character3D(scene, entity)`, or with
[getCharacter3D](object.md#getcharacter3d) of an [Object](object.md), which also adds the
component to an entity that has none, as one a script creates. A script sets where it wants to walk with
[moveVelocity](#movevelocity) and jumps with [jump](#jump); each fixed step the physics system
applies gravity, moves the character and writes its position to the entity's transform. The
rotation stays where scripts put it.

**Inherits:** [Collider3D](collider3d.md)

=== "C++"

    ```cpp
    Character3D character(scene, entity);

    character.setMoveVelocity(direction * 4.0f);
    if (character.isOnGround() && Input::isKeyPressed(D_KEY_SPACE)){
        character.jump(5.0f);
    }
    ```

=== "Lua"

    ```lua
    local character = Character3D(self.scene, self.entity)

    character.moveVelocity = direction * 4
    if character:isOnGround() and Input.isKeyPressed(Input.KEY_SPACE) then
        character:jump(5)
    end
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| Vector3 | [moveVelocity](#movevelocity) | `(0,0,0)` | C++ \| Lua |
| Vector3 | [linearVelocity](#linearvelocity) | `(0,0,0)` | C++ \| Lua |
| Vector3 | [position](#position) | — | C++ \| Lua |
| float | [maxSlopeAngle](#maxslopeangle) | `45` | C++ \| Lua |
| float | [supportAngle](#supportangle) | `90` | C++ \| Lua |
| float | [stepUp](#stepup-stepdown) | `0.4` | C++ \| Lua |
| float | [stepDown](#stepup-stepdown) | `0.5` | C++ \| Lua |
| float | [mass](#mass-maxstrength) | `70` | C++ \| Lua |
| float | [maxStrength](#mass-maxstrength) | `100` | C++ \| Lua |
| float | [gravityFactor](#gravityfactor) | `1` | C++ \| Lua |
| float | [airControl](#aircontrol) | `1` | C++ \| Lua |
| bool | [kinematic](#kinematic) | `false` | C++ \| Lua |
| uint16_t | [categoryBitsFilter](#categorybitsfilter-maskbitsfilter) | `1` | C++ \| Lua |
| uint16_t | [maskBitsFilter](#categorybitsfilter-maskbitsfilter) | `0xFFFF` | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [jump](#jump) | C++ \| Lua |
| [Character3DGroundState](#character3dgroundstate) | [getGroundState](#ground-detection) | C++ \| Lua |
| bool | [isOnGround](#ground-detection) | C++ \| Lua |
| bool | [isSupported](#ground-detection) | C++ \| Lua |
| Vector3 | [getGroundPosition](#ground-detection) | C++ \| Lua |
| Vector3 | [getGroundNormal](#ground-detection) | C++ \| Lua |
| Vector3 | [getGroundVelocity](#ground-detection) | C++ \| Lua |
| Entity | [getGroundEntity](#ground-detection) | C++ \| Lua |
| bool | [isSlopeTooSteep](#ground-detection) | C++ \| Lua |
| bool | [setShape](#setshape) | C++ \| Lua |
| float | getHeight | C++ \| Lua |
| float | getRadius | C++ \| Lua |
| void | [load](#load) | C++ \| Lua |
| void | [setBitsFilter](#categorybitsfilter-maskbitsfilter) | C++ \| Lua |
| Object | [getAttachedObject](collider3d.md#getattachedobject) | C++ \| Lua |
| JPH::CharacterVirtual* | getJoltCharacter | C++ |
| [Character3DComponent](character3dcomponent.md) | getCharacter3DComponent | Lua |

## Enumerations

### Character3DGroundState

* **ON_GROUND** — Standing on something it can walk on.
* **ON_STEEP_GROUND** — Touching a slope steeper than [maxSlopeAngle](#maxslopeangle). It
  slides down and cannot walk up it.
* **NOT_SUPPORTED** — Touching something that does not hold it up, like the side of a wall
  while falling.
* **IN_AIR** — Touching nothing.

## Property details

### moveVelocity

* *Setter:* `void setMoveVelocity(Vector3)`
* *Getter:* `Vector3 getMoveVelocity() const`

The velocity the character walks with, in world units per second. Only its horizontal part is
used, so a direction from the camera can be passed as it is. It is kept until changed: set it
every frame from input, and set it to zero to stop. Below 1 cm/s the character counts as
standing still, so input eased toward zero does not leave it creeping down a slope it can walk.

On the ground the character walks at this velocity plus the velocity of what it stands on, so
it rides moving platforms. Up a ramp it is slower, the steeper the more: Jolt's
CharacterVirtual takes out the part of the velocity that points into the slope, which leaves
about 85% of the speed on a 20 degree ramp. Down a ramp it keeps the speed. Walking into a step no higher than [stepUp](#stepup-stepdown) climbs
it; walking into a wall or a slope that is too steep slides along it. In the air,
[airControl](#aircontrol) sets how much of it applies.

---

### linearVelocity

* *Setter:* `void setLinearVelocity(Vector3)`
* *Getter:* `Vector3 getLinearVelocity() const`

The velocity the last step moved the character with, gravity, jumps and the ground's velocity
included. Walls and the ground stop the character without changing it: walking, it reads a
small downward speed, and against a wall the full walking speed. Standing still on ground that
does not move, it reads zero. Use the [ground state](#ground-detection) to tell standing from
falling.

Setting an upward velocity launches the character, like a jump pad. The horizontal part comes
from [moveVelocity](#movevelocity) on the ground, and in the air [airControl](#aircontrol)
sets how much of it stays.

---

### position

* *Setter:* `void setPosition(Vector3)`
* *Getter:* `Vector3 getPosition() const`

The feet of the character, in world space, as of the last fixed step. The entity is drawn
[between steps](../../manual/physics.md#smooth-motion-between-steps), so a camera that follows
the character reads `getAttachedObject().getWorldPosition()` instead
(`character:getAttachedObject():getWorldPosition()` in Lua). Setting it teleports the character
and the entity's transform at once and finds its contacts again, so `isOnGround` is right before
the next step. Called from a physics callback, such as a sensor's `onContactAdded3D`, the
teleport waits for the next step.

Moving the entity's [Object](object.md) transform from a script or an animation also teleports
the character at the next step.

---

### maxSlopeAngle

The steepest ground that the character walks on, in degrees, or radians when
[Engine::useDegrees](engine.md#usedegrees) is off. Steeper ground reports `ON_STEEP_GROUND`: the
character slides down it and walking into it does not climb it.

---

### supportAngle

How far up the rounded bottom of the capsule, as an angle from its lowest point, a contact still
holds the character up. Like `maxSlopeAngle`, it is in degrees or radians as
[Engine::useDegrees](engine.md#usedegrees) says. It places what Jolt Physics calls the supporting
volume: above it, what the capsule touches can block the character but never carries it. The
default `90` degrees reaches the middle of the lower sphere.

It limits how far over an edge the character can stand. The further its feet are past the edge,
the higher up the rounded bottom the edge touches, and above this angle the edge no longer holds
the character, so it drops off. A lower angle drops it sooner. While an edge holds it, a
character standing still stays where it is.

It never goes below [maxSlopeAngle](#maxslopeangle): an edge touches the rounded bottom where a
ramp of the same angle would, and a ramp the character can walk has to hold it up. Below `90`,
ramps steeper than the angle report `NOT_SUPPORTED` instead of `ON_STEEP_GROUND`, so
[isSupported](#ground-detection) is false on them. The character slides down both the same way.

---

### stepUp / stepDown

`stepUp` is the highest step, in world units, that the character climbs while walking. The
rounded bottom of the capsule rides over a low edge by itself, up to about
`radius * (1 - cos(maxSlopeAngle))` (0.09 m for the default capsule), and that height adds to
`stepUp` on a sharp edge. `0` leaves only what the rounded bottom climbs.

`stepDown` is how far the character follows the ground down when it walks off a step or down a
ramp. Without it the character would leave the ground and fall a short way at every step.
`0` turns it off. Keep it larger than the steps it walks down.

---

### mass / maxStrength

`mass` (kg) is the weight the character puts on dynamic bodies it stands on. `maxStrength` (N)
is the force it pushes dynamic bodies with when it walks into them: a body heavier than that
force can move against its friction stays where it is.

---

### gravityFactor

Scales the scene's 3D gravity for this character. `0` makes it fly where
[moveVelocity](#movevelocity) and [linearVelocity](#linearvelocity) take it.

---

### airControl

How much the character steers in the air, from `0` to `1`. `1` moves it in the air as on the
ground. `0` keeps the horizontal velocity it had when it left the ground, so a jump follows its
arc whatever the input. Values in between steer from that velocity towards
[moveVelocity](#movevelocity) at every fixed step.

---

### kinematic

A kinematic character is not simulated: no gravity, no `moveVelocity`, no jump. It stays
where its Transform is and follows it when a script or an animation moves the entity, and
its inner body still blocks other bodies. On a multiplayer client the engine sets it for
the characters that [follow the server](../../manual/multiplayer.md#entity-physics).

---

### categoryBitsFilter / maskBitsFilter

* *Setter:* `void setCategoryBitsFilter(uint16_t)`, `void setMaskBitsFilter(uint16_t)`
* *Getter:* `uint16_t getCategoryBitsFilter() const`, `uint16_t getMaskBitsFilter() const`
* `void setBitsFilter(uint16_t category, uint16_t mask)` sets both.

What the character is and what it collides with, as for
[Body3D](body3d.md#categorybitsfilter-maskbitsfilter): two collide only when each one's category
shares a bit with the other's mask. The test covers everything the character meets: the bodies
it walks into and stands on, ragdolls, soft bodies and other characters. Its inner body takes
the same bits, so dynamic bodies, sensors and [ray](ray.md) masks treat it the same way. In the
editor they are the **Category** and **Mask** rows under **Collision** in the 3D Character's
properties. A change finds the character's ground again at once, so standing on something it now
leaves out, it falls from the next fixed step. A ragdoll or a cape on the character needs the
same bits set on its own component, or the others still bump into it.

Characters of a team pass through each other when they share a category bit that their masks
leave out. They still collide with the world, which stays in category `1`, and with everyone
else:

=== "C++"

    ```cpp
    // the team on bit 2, colliding with every category but its own
    character.setBitsFilter(0x0002, 0xFFFF & ~0x0002);
    ```

=== "Lua"

    ```lua
    character:setBitsFilter(0x0002, 0xFFFD)
    ```

Leaving one side out is enough: a character whose mask leaves out a crate's category walks
through the crate, and the crate falls through the character.

## Method details

### jump

* `void jump(float speed)`

At the next fixed step the character leaves with this upward speed, added to the velocity of
the ground it stands on. It does not check the ground itself: call it when
[isOnGround](#ground-detection) is true, or count jumps for a double jump. A ceiling stops the
rise at once.

The height of a jump is about `speed * speed / (2 * gravity)`: `5` reaches about 1.25 m with the
default gravity.

---

### Ground detection

* `Character3DGroundState getGroundState() const`
* `bool isOnGround() const` — `ON_GROUND`
* `bool isSupported() const` — `ON_GROUND` or `ON_STEEP_GROUND`
* `Vector3 getGroundPosition() const` — contact point, world space
* `Vector3 getGroundNormal() const`
* `Vector3 getGroundVelocity() const` — of the ground at the contact point
* `Entity getGroundEntity() const` — the body or character it stands on or leans against, `NULL_ENTITY` when it touches nothing
* `bool isSlopeTooSteep(Vector3 normal) const`

The state of the last fixed step. Use `isOnGround` to allow a jump and `isSupported` to choose
between a walking and a falling animation, so the character does not play its falling clip
while it slides down a steep slope.

=== "Lua"

    ```lua
    local clip = "Idle"
    if not character:isSupported() then
        clip = "Fall"
    elseif moving then
        clip = "Walk"
    end
    ```

---

### setShape

* `bool setShape(float height, float radius)`

Changes the capsule while the character keeps playing, for example to crouch. It returns
`false` and keeps the old capsule when the new one would not fit where the character stands,
so a crouching character cannot stand up under a low ceiling. Like the component values, the
sizes are scaled by the entity's scale. It cannot be called from a physics callback. On a
character that is not built yet, it sets the size it will be built with and returns `true`.

=== "Lua"

    ```lua
    if Input.isKeyPressed(Input.KEY_C) then
        character:setShape(1.0, 0.35)
    elseif not character:setShape(2.0, 0.35) then
        -- still under something low, stays crouched
    end
    ```

---

### load

* `void load()`

Rebuilds the character from its [Character3DComponent](character3dcomponent.md). Call it after
changing a component value that only applies when the character is built: `height`, `radius`,
`padding` or `innerBody`. The physics system builds the character on its own when the scene
loads, and the methods that read the character build it when a script's `init` runs first.
Setting [position](#position) or calling [setShape](#setshape) before then only sets where and
how it will be built. A character that cannot be built, such as one scaled to zero, is tried
again when its scale changes.

## Contacts and the inner body

What the character walks into reaches the 3D contact events of
[PhysicsSystem](physicssystem.md) as it moves: the floor it stands on, a wall it stops at, a
crate it pushes. Each side is a [Collider3D](collider3d.md), the character first, and in Lua
the character side is the Character3D itself. `shouldCollide3D` runs for these contacts too, so
returning `false` lets the character walk through a body. Their callbacks run once the
character has moved, so they may move it, add bodies or remove the character.

With **Inner Body** on (the default), the character also carries a kinematic body inside its
capsule. Rays and sensors find the character through it: a ray from
[Ray](ray.md)`::intersects` returns the character's entity, and a sensor's
`onContactAdded3D` receives it. An entity that also has a Body3D counts as its body, and its
inner body is reported to nobody. `onBodyActivated3D` and `onBodyDeactivated3D` are for
Body3D only and skip it. Characters push each other directly, without a contact event, and
do not collide with each other's inner bodies; a kinematic character is not pushed, it blocks.
[Collision bits](#categorybitsfilter-maskbitsfilter) let characters pass through each other.

Sensors never block the character.
