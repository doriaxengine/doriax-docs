---
description: Body2D API reference — 2D physics body powered by Box2D, shapes, forces, filters, and contacts.
---

# Body2D

## Description

`Body2D` is the 2D rigid-body handle built on top of the **Box2D v3** physics library. Obtain one by calling `object.getBody2D()`. After creating shapes and setting properties, call `load()` to register the body with the physics world. The body position is synchronized with the parent [Object](object.md) transform automatically each physics step.

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    Sprite ball(&scene);
    ball.setTexture("ball.png");
    ball.setSize(32, 32);
    ball.createSprite();

    Body2D body = ball.getBody2D();
    body.createCircleShape(Vector2(16, 16), 16.0f);
    body.setType(BodyType::DYNAMIC);
    body.load();
    ```

=== "Lua"

    ```lua
    local ball = Sprite(scene)
    ball:setTexture("ball.png")
    ball:setSize(32, 32)

    local body = ball:getBody2D()
    body:createCircleShape(Vector2(16, 16), 16)
    body.type = BodyType.DYNAMIC
    body:load()
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| [BodyType](#bodytype) | [type](#type) | `STATIC` | C++ \| Lua |
| Vector2 | [position](#position-angle) | — | C++ \| Lua |
| float | [angle](#position-angle) | — | C++ \| Lua |
| Vector2 | [linearVelocity](#linearvelocity) | `(0,0)` | C++ \| Lua |
| float | [angularVelocity](#angularvelocity) | `0` | C++ \| Lua |
| float | [linearDamping](#lineardamping-angulardamping) | `0` | C++ \| Lua |
| float | [angularDamping](#lineardamping-angulardamping) | `0` | C++ \| Lua |
| bool | enableSleep | `true` | C++ \| Lua |
| bool | awake | `true` | C++ \| Lua |
| bool | [fixedRotation](#fixedrotation) | `false` | C++ \| Lua |
| bool | [linearXLocked](#setmotionlocks) | `false` | C++ \| Lua *(read-only)* |
| bool | [linearYLocked](#setmotionlocks) | `false` | C++ \| Lua *(read-only)* |
| bool | [bullet](#bullet) | `false` | C++ \| Lua |
| bool | enabled | `true` | C++ \| Lua |
| float | [gravityScale](#gravityscale) | `1.0` | C++ \| Lua |
| bool | [affectedByWind](#affectedbywind-winddrag-windlift-windwake) | `false` | C++ \| Lua |
| float | [windDrag](#affectedbywind-winddrag-windlift-windwake) | `1` | C++ \| Lua |
| float | [windLift](#affectedbywind-winddrag-windlift-windwake) | `0` | C++ \| Lua |
| bool | [windWake](#affectedbywind-winddrag-windlift-windwake) | `false` | C++ \| Lua |
| float | [mass](#mass-rotationalinertia) | — | C++ \| Lua |
| float | [rotationalInertia](#mass-rotationalinertia) | — | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [load](#load) | C++ \| Lua |
| int | [createBoxShape](#createboxshape) | C++ \| Lua |
| int | [createCenteredBoxShape](#createcenteredboxshape) | C++ \| Lua |
| int | [createRoundedBoxShape](#createroundedboxshape) | C++ \| Lua |
| int | [createPolygonShape](#createpolygonshape) | C++ \| Lua |
| int | [createCircleShape](#createcircleshape) | C++ \| Lua |
| int | [createCapsuleShape](#createcapsuleshape) | C++ \| Lua |
| int | [createSegmentShape](#createsegmentshape) | C++ \| Lua |
| int | [createChainShape](#createchainshape) | C++ \| Lua |
| int | [createTilemapShape](#createtilemapshape) | C++ \| Lua |
| void | [removeAllShapes](#removeallshapes) | C++ \| Lua |
| size_t | getNumShapes | C++ \| Lua |
| [Shape2DType](#shape2dtype) | getShapeType | C++ \| Lua |
| void | [setShapeDensity](#setshapedensity-setshapefriction-setshaperestitution) | C++ \| Lua |
| float | [getShapeDensity](#setshapedensity-setshapefriction-setshaperestitution) | C++ \| Lua |
| void | [setShapeFriction](#setshapedensity-setshapefriction-setshaperestitution) | C++ \| Lua |
| float | [getShapeFriction](#setshapedensity-setshapefriction-setshaperestitution) | C++ \| Lua |
| void | [setShapeRestitution](#setshapedensity-setshapefriction-setshaperestitution) | C++ \| Lua |
| float | [getShapeRestitution](#setshapedensity-setshapefriction-setshaperestitution) | C++ \| Lua |
| void | [setShapeRollingResistance](#setshaperollingresistance-setshapetangentspeed) | C++ \| Lua |
| float | [getShapeRollingResistance](#setshaperollingresistance-setshapetangentspeed) | C++ \| Lua |
| void | [setShapeTangentSpeed](#setshaperollingresistance-setshapetangentspeed) | C++ \| Lua |
| float | [getShapeTangentSpeed](#setshaperollingresistance-setshapetangentspeed) | C++ \| Lua |
| void | [setShapeSensor](#setshapesensor) | C++ \| Lua |
| bool | [isShapeSensor](#setshapesensor) | C++ \| Lua |
| void | [setShapeEnableHitEvents](#setshapeenablehitevents-setshapecontactevents-setshapepresolveevents-setshapesensorevents) | C++ \| Lua |
| void | [setShapeContactEvents](#setshapeenablehitevents-setshapecontactevents-setshapepresolveevents-setshapesensorevents) | C++ \| Lua |
| void | [setShapePreSolveEvents](#setshapeenablehitevents-setshapecontactevents-setshapepresolveevents-setshapesensorevents) | C++ \| Lua |
| void | [setShapeSensorEvents](#setshapeenablehitevents-setshapecontactevents-setshapepresolveevents-setshapesensorevents) | C++ \| Lua |
| void | [setBitsFilter](#setbitsfilter) | C++ \| Lua |
| void | [setCategoryBitsFilter](#setbitsfilter) | C++ \| Lua |
| void | [setMaskBitsFilter](#setbitsfilter) | C++ \| Lua |
| void | [setGroupIndexFilter](#setbitsfilter) | C++ \| Lua |
| void | [setMotionLocks](#setmotionlocks) | C++ \| Lua |
| void | [applyMassFromShapes](#applymassfromshapes) | C++ \| Lua |
| void | [applyForce](#applyforce) | C++ \| Lua |
| void | [applyForceToCenter](#applyforcetocenter) | C++ \| Lua |
| void | [applyTorque](#applytorque) | C++ \| Lua |
| void | [applyLinearImpulse](#applylinearimpulse-applylinearimpulsetocenter) | C++ \| Lua |
| void | [applyLinearImpulseToCenter](#applylinearimpulse-applylinearimpulsetocenter) | C++ \| Lua |
| void | [applyAngularImpulse](#applyangularimpulse) | C++ \| Lua |
| void | [applyWind](#applywind) | C++ \| Lua |
| std::vector&lt;Contact2D&gt; | [getBodyContacts](#getbodycontacts-getshapecontacts) | C++ \| Lua |
| std::vector&lt;Contact2D&gt; | [getShapeContacts](#getbodycontacts-getshapecontacts) | C++ \| Lua |
| Object | [getAttachedObject](#getattachedobject) | C++ \| Lua |
| float | [getPointsToMeterScale](#getpointstometerscale) | C++ |
| [Body2DComponent](body2dcomponent.md) | `getBody2DComponent` | Lua |

## Enumerations

### BodyType

* **STATIC** — Does not move; infinite mass. Used for ground, walls, and platforms.
* **KINEMATIC** — Moved by setting velocity directly, not by forces. Collides with dynamic bodies.
* **DYNAMIC** — Fully simulated; responds to forces, torques, and gravity.

---

### Shape2DType

* **BOX** — Rectangular polygon shape.
* **CIRCLE** — Circle shape defined by center and radius.
* **CAPSULE** — Two circles connected by a rectangle.
* **POLYGON** — Arbitrary convex polygon.
* **SEGMENT** — Line segment (edge shape, no volume). Collides on both sides.
* **CHAIN** — Connected chain of line segments; can be open or closed. Collides on one side only, see [createChainShape](#createchainshape).

## Property details

### type

* *Setter:* `void setType(BodyType type)`
* *Getter:* `BodyType getType() const`

Sets the body simulation mode. See [BodyType](#bodytype). Must be set before calling [load](#load) or changed at runtime by re-loading the body.

---

### position / angle

* *Setters:* `void setPosition(Vector2)` / `void setAngle(float angle)`
* *Getters:* `Vector2 getPosition() const` / `float getAngle() const`

The body's own pose in **world space** as of the last fixed step, read from and written straight to the simulation, and the only way to place a body from `onFixedUpdate`. The entity is drawn [between steps](../../manual/physics.md#smooth-motion-between-steps), so a camera that follows the body reads `getAttachedObject().getWorldPosition()` instead (`body:getAttachedObject():getWorldPosition()` in Lua). Setting either also updates the same part of the entity [Object](object.md) transform so rendering follows and the next step does not undo the move. Both wake the body. Box2D owns only X and Y, so the Transform's Z is left untouched.

Use these for teleports — respawns, checkpoints, portals. For continuous movement prefer [linearVelocity](#linearvelocity) or [applyForce](#applyforce), which let the solver resolve collisions instead of pushing bodies through walls.

!!! note "Parented bodies"

    The world pose is converted to the entity's local space using the parent's transform as
    of the last variable-timestep sync. Moving a body's **parent** and teleporting the body
    in the same callback therefore places it relative to the parent's *previous* pose — do
    one or the other per frame. Bodies with no parent, the common case, are exact.

=== "C++"

    ```cpp
    Body2D body = object.getBody2D();

    body.setPosition(Vector2(0, 240));     // respawn
    body.setLinearVelocity(Vector2::ZERO); // stop residual motion
    ```

=== "Lua"

    ```lua
    local body = object:getBody2D()

    body.position = Vector2(0, 240)
    body.linearVelocity = Vector2(0, 0)
    ```

!!! warning "Do not use Object::setPosition from onFixedUpdate"

    Writing an entity's [Object](object.md) transform only reaches the body between fixed
    steps. Inside `onFixedUpdate` the physics system syncs the body from the transform
    *before* stepping and writes the stepped pose back *after*, so a transform written
    there is discarded unless you also call [updateTransform](object.md#updatetransform)
    to refresh the world transform the sync reads. Prefer `Body2D::setPosition` /
    `setAngle`: one call, and it writes the simulation directly.
    `Object::setPosition` is fine from `onUpdate` and outside the update callbacks.

---

### linearVelocity

* *Setter:* `void setLinearVelocity(Vector2 linearVelocity)`
* *Getter:* `Vector2 getLinearVelocity() const`

Current velocity of the center of mass in points per second — the same units as positions,
so `setLinearVelocity(Vector2(300, 0))` crosses 300 points in one second. Forces and
impulses are not converted: they stay in Box2D units (Newtons on the meter-scaled body).

---

### angularVelocity

* *Setter:* `void setAngularVelocity(float angularVelocity)`
* *Getter:* `float getAngularVelocity() const`

Current angular velocity in radians per second (regardless of `Engine::useDegrees`).

---

### linearDamping / angularDamping

* *Setters:* `void setLinearDamping(float)` / `void setAngularDamping(float)`
* *Getters:* `float getLinearDamping() const` / `float getAngularDamping() const`

Drag coefficients that slow down translation and rotation over time. Values in `[0, ∞)`. Zero means no damping. Saved with the scene, as **Linear Damping** and **Angular Damping** in the editor.

---

### fixedRotation

* *Setter:* `void setFixedRotation(bool fixedRotation)`
* *Getter:* `bool isFixedRotation() const`

When `true`, the body cannot rotate. Useful for top-down characters that should always stay upright. It is the rotation lock of [setMotionLocks](#setmotionlocks). Saved with the scene, as **Fixed Rotation** in the editor.

---

### bullet

* *Setter:* `void setBullet(bool bullet)`
* *Getter:* `bool isBullet() const`

Enables continuous collision detection (CCD) against moving bodies, for a small fast object that would pass through them in a single time step. Static bodies stop every body without it. Two bullets don't see each other, and a fast body can still pass a bullet, so use a [ray](ray.md) for a projectile that must hit. Saved with the scene, as **Bullet** in the editor.

---

### gravityScale

* *Setter:* `void setGravityScale(float gravityScale)`
* *Getter:* `float getGravityScale() const`

Multiplier applied to global gravity for this body. `0` means the body is unaffected by gravity; negative values invert gravity. Saved with the scene, as **Gravity Scale** in the editor.

---

### affectedByWind / windDrag / windLift / windWake

* *Setter:* `void setAffectedByWind(bool)`, `void setWindDrag(float)`, `void setWindLift(float)`, `void setWindWake(bool)`
* *Getter:* `bool isAffectedByWind() const`, `float getWindDrag() const`, `float getWindLift() const`, `bool isWindWake() const`

How the scene's [2D wind](scene.md#wind2denabled-wind2dvelocity) blows on this body. While the
scene has it on, every fixed step blows the scene's wind velocity on each body with
`affectedByWind` on, with that body's `windDrag` and `windLift`, as [applyWind](#applywind)
would. `windWake` wakes a sleeping body to do it. In the editor they are the
**Affected by Wind**, **Drag**, **Lift** and **Wake** rows under **Wind** in the Body2D
properties, and they are read at every fixed step.

Only a dynamic body moves with the wind. A body asleep, like a crate that came to rest against a
wall, stays asleep without `windWake`, even when the wind turns. Turn it on for bodies that must
answer a changing wind: they never sleep while the scene wind is on, even in still air, which
costs a little each step.

---

### mass / rotationalInertia

* *Getter:* `float getMass() const` / `float getRotationalInertia() const`

Computed mass and moment of inertia. Updated automatically when [applyMassFromShapes](#applymassfromshapes) is called.

## Method details

### load

* `void load()`

Registers all shapes with the Box2D world and activates the body at the entity's transform, so its pose can be read and set right away. Must be called after creating shapes. Call it again to rebuild the body after runtime shape changes: the new body goes on with the velocity of the old one. To stop it too, set its [linearVelocity](#linearvelocity) and [angularVelocity](#angularvelocity) to zero.

---

### createBoxShape

* `int createBoxShape(float width, float height)`

Creates a rectangular polygon shape with corner at the entity's local origin. Returns the shape index (0-based).

---

### createCenteredBoxShape

* `int createCenteredBoxShape(float width, float height)`
* `int createCenteredBoxShape(float width, float height, Vector2 center, float angle)`

Creates a rectangular polygon centered at `(width/2, height/2)` relative to the entity origin. The second overload allows an explicit center offset and pre-rotation.

=== "C++"

    ```cpp
    body.createCenteredBoxShape(64.0f, 64.0f);
    ```

=== "Lua"

    ```lua
    body:createCenteredBoxShape(64, 64)
    ```

---

### createRoundedBoxShape

* `int createRoundedBoxShape(float width, float height, float radius)`

Creates a rounded rectangle (box with chamfered corners). `radius` specifies the corner rounding amount.

---

### createPolygonShape

* `int createPolygonShape(std::vector<Vector2> vertices)`

Creates a convex hull from 3 to 8 vertices, the most a polygon of Box2D has. With more of them, or without an area, there is no hull and the log tells it.

---

### createCircleShape

* `int createCircleShape(Vector2 center, float radius)`

Creates a circle shape at `center` (in local space) with the given `radius`.

---

### createCapsuleShape

* `int createCapsuleShape(Vector2 center1, Vector2 center2, float radius)`

Creates a capsule defined by two center points and a radius. Good for characters and rounded projectiles.

---

### createSegmentShape

* `int createSegmentShape(Vector2 point1, Vector2 point2)`

Creates a line segment between `point1` and `point2`. It collides on both sides and has no mass. For outlines made of many edges, use a [chain](#createchainshape) instead.

---

### createChainShape

* `int createChainShape(std::vector<Vector2> vertices, bool loop)`

Creates a chain of connected edge segments. When `loop` is `true`, the last point connects back to the first forming a closed boundary.

A chain collides on one side only, to the right of each edge going from one vertex to the next. With counter-clockwise vertices a closed chain blocks bodies outside it; with clockwise vertices it keeps them inside, like a ring or a bowl. Rotating or mirroring the body doesn't change the side. In the editor, ticks on the edges show the colliding side and **Collision Side → Reverse** flips it.

A chain needs at least 4 vertices, and an open chain doesn't collide on its first and last edges. Chains have no mass, so use them on static or kinematic bodies.

=== "C++"

    ```cpp
    // clockwise ring: keeps a ball inside
    std::vector<Vector2> ring;
    for (int i = 0; i < 16; i++){
        float a = -2.0f * M_PI * i / 16.0f;
        ring.push_back(Vector2(170.0f * cos(a), 170.0f * sin(a)));
    }
    body.createChainShape(ring, true);
    body.load();
    ```

=== "Lua"

    ```lua
    -- clockwise ring: keeps a ball inside
    local ring = {}
    for i = 0, 15 do
        local a = -2 * math.pi * i / 16
        ring[#ring + 1] = Vector2(170 * math.cos(a), 170 * math.sin(a))
    end
    body:createChainShape(ring, true)
    body:load()
    ```

---

### createTilemapShape

* `int createTilemapShape()`

Creates a polygon shape built from the tiles of the [Tilemap](tilemap.md) on the same entity. Tiles that touch are merged, first into rows and then into blocks of rows with the same width, and each block becomes one box. Tiles whose rect has [`collision`](tilerectdata.md) set to `false` are left out.

The tiles are read when the body loads. After adding or removing tiles from a script, set `needUpdateShapes` on the [Body2DComponent](body2dcomponent.md) to rebuild the boxes. The shape setters, like `setShapeFriction` or `setBitsFilter`, apply to every box, and [getShapeContacts](#getbodycontacts-getshapecontacts) returns the contacts of all of them. Removing the Tilemap removes the boxes.

The shape's own vertices aren't used, so don't read them to find where a body touched it. Use the point and normal of a contact or a [Ray](ray.md) hit instead. In C++, `PhysicsSystem::getTilemapCollisionRects` returns the boxes in the tilemap's local space.

=== "C++"

    ```cpp
    Tilemap level(&scene);
    level.addRect(0, 0, 32, 32);
    for (int i = 0; i < 10; i++){
        level.addTile(0, Vector2(i * 32, 0), 32, 32);
    }

    Body2D body = level.getBody2D();
    body.createTilemapShape(); // one 320x32 box
    ```

=== "Lua"

    ```lua
    local level = Tilemap(scene)
    level:addRect(0, 0, 32, 32)
    for i = 0, 9 do
        level:addTile(0, Vector2(i * 32, 0), 32, 32)
    end

    local body = level:getBody2D()
    body:createTilemapShape() -- one 320x32 box
    ```

---

### removeAllShapes

* `void removeAllShapes()`

Removes all shapes from the body. Call [load](#load) again after adding new shapes.

---

### setShapeDensity / setShapeFriction / setShapeRestitution

Per-shape material properties:

* **density** — Mass per unit area (affects computed mass).
* **friction** — Coulomb friction coefficient `[0, ∞)`. `0` = frictionless, `1` = high friction.
* **restitution** — Bounciness `[0, 1]`. `0` = no bounce, `1` = perfectly elastic.

All three come in two overloads: `setXxx(value)` applies to the first shape; `setXxx(index, value)` applies to the shape at `index`.

A friction or restitution change during play reaches bodies already resting on the shape: they wake up and their contacts take the new value on the next step. Rolling resistance and tangent speed work the same way, so a conveyor switched on under a sleeping crate starts carrying it.

---

### setShapeRollingResistance / setShapeTangentSpeed

* **rollingResistance** — Slows circles and capsules rolling on the shape, `[0, ∞)`. `0` (the default) lets them roll freely.
* **tangentSpeed** — Moves bodies along the shape's surface, in points per second, like a conveyor belt. Positive carries them clockwise around the shape: to the right on top of a box. `0` by default.

Both have the same two overloads as friction, and are fields of each shape in the editor (**Rolling Resistance**, **Tangent Speed**). A chain takes them on every edge.

=== "Lua"

    ```lua
    local belt = beltObject:getBody2D()
    belt:setShapeTangentSpeed(120)
    ```

---

### setShapeSensor

* `void setShapeSensor(bool sensor)`
* `void setShapeSensor(size_t index, bool sensor)`
* `bool isShapeSensor() const`
* `bool isShapeSensor(size_t index) const`

Turns a shape into a **sensor**: an overlap-only shape that never pushes anything and is
reported through `beginSensorContact2D` / `endSensorContact2D` instead of the contact events.
Pickups, triggers and hurt zones are the typical use. The shape that enters it needs its
[sensor
events](#setshapeenablehitevents-setshapecontactevents-setshapepresolveevents-setshapesensorevents)
on, which are off by default; two sensors never report each other. The flag is also a checkbox
on the shape in the editor (**Sensor**) and the `shapeSensor` property in Lua. Box2D has no
live toggle for it, so changing it rebuilds the body's shapes on the next physics step.

=== "C++"

    ```cpp
    Body2D coin = coinSprite.getBody2D();
    coin.createCircleShape(Vector2(0, 0), 22.0f);
    coin.setShapeSensor(true);
    coin.setCategoryBitsFilter(0x0010); // a category the hero can recognize
    ```

=== "Lua"

    ```lua
    local coin = coinSprite:getBody2D()
    coin:createCircleShape(Vector2(0, 0), 22)
    coin.shapeSensor = true
    ```

---

### setShapeEnableHitEvents / setShapeContactEvents / setShapePreSolveEvents / setShapeSensorEvents

Enable specific collision event callbacks for a shape. See [PhysicsSystem events](physicssystem.md) and [Events manual](../../manual/events.md#physics-events).

* **HitEvents** — Fired when two shapes collide (one-shot, not sustained), as `hitContact2D`.
* **ContactEvents** — Fired when shapes start and stop touching, as `beginContact2D` and `endContact2D`.
* **PreSolveEvents** — Fired before the physics impulse is resolved, as `preSolve2D`; allows modifying or cancelling the collision. It runs every step for an awake body, even one resting still, so a filter that changes its answer (drop through a platform while holding down) takes effect at once. Turning the flag on or off also works at once, on contacts that already touch and from inside a physics callback. For this Doriax turns off Box2D's contact reuse, so every touching contact is updated each step.
* **SensorEvents** — Lets the shape be reported when it overlaps a sensor shape. It does *not* turn the shape itself into a sensor, and it does not change the collision response. A [sensor](#setshapesensor) always has them on: `isShapeSensorEvents` returns `true` for it and the editor hides the box.

All four are off by default, both in code and in the shape's **Enable Hit Events**, **Contact Events**, **PreSolve Events** and **Sensor Events** boxes in the editor. Box2D reports a hit, contact or pre-solve event for a pair of shapes only when at least one of the two has it on, so subscribing to `beginContact2D` alone reports nothing until a shape turns **ContactEvents** on.

---

### setBitsFilter

* `void setBitsFilter(uint16_t categoryBits, uint16_t maskBits)`
* `void setBitsFilter(size_t shapeIndex, uint16_t categoryBits, uint16_t maskBits)`

Configures collision filtering using bitmasks. A body collides with another only if `(a.category & b.mask) != 0` and `(b.category & a.mask) != 0`.

Each shape keeps its own bits, saved with the scene; without a shape index they go to the first
shape. In the editor they are the **Category** and **Mask** rows at the end of each shape in the
Body2D component. A chain shape gives them to all its segments.

=== "C++"

    ```cpp
    const uint16_t LAYER_PLAYER   = 0x0001;
    const uint16_t LAYER_ENEMY    = 0x0002;
    const uint16_t LAYER_WALL     = 0x0004;

    // Player collides with enemies and walls
    playerBody.setBitsFilter(LAYER_PLAYER, LAYER_ENEMY | LAYER_WALL);
    // Enemy collides with player and walls
    enemyBody.setBitsFilter(LAYER_ENEMY, LAYER_PLAYER | LAYER_WALL);
    ```

---

### setMotionLocks

* `void setMotionLocks(bool linearX, bool linearY, bool angularZ)`
* `bool isLinearXLocked() const`
* `bool isLinearYLocked() const`

Stops the body moving along world X, along world Y, or rotating. A locked axis ignores
gravity, forces and contacts; the others move as usual. A character that only falls, or a
piston that only slides sideways, is one lock away. The rotation lock is
[fixedRotation](#fixedrotation). The position locks live on the loaded body, so set them
after [load](#load).

=== "Lua"

    ```lua
    body:load()
    body:setMotionLocks(true, false, true) -- falls straight down without spinning
    ```

---

### applyMassFromShapes

* `void applyMassFromShapes()`

Recomputes mass and inertia from the attached shapes' density values. Call after changing `setShapeDensity` at runtime.

---

### applyForce

* `void applyForce(const Vector2& force, const Vector2& point, bool wake)`

Applies a force (in Newtons) at a given world-space `point`. Pass `wake = true` to activate a sleeping body.

---

### applyForceToCenter

* `void applyForceToCenter(const Vector2& force, bool wake)`

Applies a force at the body's center of mass; produces linear acceleration but no torque.

---

### applyTorque

* `void applyTorque(float torque, bool wake)`

Applies a rotational force. Positive values spin counter-clockwise.

---

### applyLinearImpulse / applyLinearImpulseToCenter

Instantaneous velocity changes (Δv = impulse / mass). Prefer impulses over forces for one-shot events like jumps.

---

### applyAngularImpulse

* `void applyAngularImpulse(float impulse, bool wake)`

Instantaneous angular velocity change.

---

### applyWind

* `void applyWind(Vector2 velocity, float drag, float lift, bool wake)`
* `void applyWind(size_t shapeIndex, Vector2 velocity, float drag, float lift, bool wake)`

Blows air at `velocity`, in points per second, on every shape of the body, or on the shape at
`shapeIndex`. It is a force for the next fixed step only, like [applyForce](#applyforce), and its
force adds to the force of the scene's [wind](scene.md#wind2denabled-wind2dvelocity). The two
velocities are not added together: blowing the scene's own velocity again pushes twice as hard,
where air twice as fast would push four times as hard. For air that keeps blowing,
call it from `onFixedUpdate` at every step. From `onUpdate`, frames without a step would add up
and a frame with several steps would blow on the first one only.

Box2D pushes each shape with the air that meets it, `velocity - drag * shapeVelocity`. The force
is `0.5 * 1.225 * width * speed * speed` newtons along that air, where 1.225 kg/m³ is the
density of air over one meter of depth, `width` is the shape's width across the air in meters
and `speed` the speed of that air in meters per second. The force acts on the faces that meet the air, so it also turns a
body that is not centered on it.

- `drag` is how much the body's own motion counts. With `1` the body speeds up until it moves
  with the air, and with `2` until half its speed. `0` pushes it the same at any speed. A zero
  `velocity` with `drag` above zero is still air that slows what moves through it.
- `lift` pushes across the air, by how much a face is tilted against it, like a kite or a sail.
  A box facing the air square gets none, and a circle never gets any.
- `wake` wakes a sleeping body. Without it, a sleeping body is left alone.

Only dynamic bodies that are enabled move with it, and only through their circle, capsule and
polygon shapes, boxes included. Sensors, segments and chains are left out. Each shape is blown on its own, so overlapping shapes add their forces and none
shields another from the air. A body behind a wall feels the same wind as one in the open.
[Character2D](character2d.md) characters are not bodies and never move with it. Called while the
physics world steps, from a contact callback for example, it logs an error and does nothing.

How far the same wind moves a body comes from its mass, so lighter shapes, through a lower
[density](#setshapedensity-setshapefriction-setshaperestitution), blow away sooner, and friction
holds a body on the ground until the force beats it. At 64 points per meter, a wind of 256
points/s (4 m/s) pushes a 48 point box at rest with 7.35 N.

=== "C++"

    ```cpp
    // a gust from the left, every fixed step while it lasts
    Body2D body = balloon.getBody2D();
    body.applyWind(Vector2(320.0f, 0.0f), 1.0f, 0.0f, true);
    ```

=== "Lua"

    ```lua
    function Balloon:onFixedUpdate()
        self.body:applyWind(Vector2(320, 0), 1, 0, true)
    end
    ```

It is not the [wind that sways meshes](../../manual/shader-files.md#wind), which only moves
what is drawn.

---

### getBodyContacts / getShapeContacts

* `std::vector<Contact2D> getBodyContacts()`
* `std::vector<Contact2D> getShapeContacts(size_t index)`

Returns currently active contact manifolds for the entire body or for a specific shape. Useful for manual overlap queries without subscribing to per-frame events. `getShapeContacts` doesn't work on chain shapes; use `getBodyContacts` for those.

---

### getAttachedObject

* `Object getAttachedObject()`

Returns the [Object](object.md) whose entity owns this body.

---

### getPointsToMeterScale

* `float getPointsToMeterScale() const`

Returns the pixels-to-meters conversion scale used by Box2D. The physics simulation uses SI units (meters/kg/seconds); divide pixel distances by this value before passing them to physics methods, or use the engine's automatic scaling.
