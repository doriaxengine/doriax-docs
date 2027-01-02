---
description: Integrated 2D and 3D physics in Doriax, powered by Box2D and Jolt Physics.
---

# Physics

Doriax includes integrated physics for both 2D and 3D games, so you can add realistic
movement, collisions, and interactions without external libraries.

![A platform's Body3D box shape drawn in the editor](../assets/screenshots/editor-physics.png)

## Physics backends

| Dimension | Backend |
| --- | --- |
| 2D | [Box2D](https://box2d.org/) |
| 3D | [Jolt Physics](https://github.com/jrouwe/JoltPhysics) |

Both backends are integrated into the engine and exposed through the same ECS-based
workflow. Each one can be left out of exported games that do not use it — see
[Project Settings → Physics backends](../editor/project-settings.md#physics-backends).
The editor and Play always have both.

## Core concepts

- **Rigid bodies** — give entities physical behavior so they respond to forces and
  gravity. Bodies can be static, kinematic, or dynamic.
- **Colliders / shapes** — define the volume used for collision detection (boxes,
  spheres, capsules, polygons, and more).
- **Joints** — constrain bodies together to model hinges, sliders, and other
  mechanical connections.
- **3D characters** — a capsule that walks over the world, climbs steps and ramps and
  knows when it stands on the ground, without being a rigid body.
- **Collision detection** — the physics system detects overlaps and contacts between
  bodies each step.

## Typical workflow

1. Add a physics body component to an entity (**New component → 2D Physics Body** or
   **3D Physics Body**), or create an empty body or a joint from
   **Create entity → Physics** in the Structure panel.
2. Attach one or more collision shapes that match its geometry.
3. Configure mass, friction, restitution, and body type.
4. Let the physics system step the simulation each frame, updating transforms.

![The Physics submenu of Create entity, over a character with its capsule collider](../assets/screenshots/editor-physics-menu.png)

You can react to collisions in your game logic to trigger gameplay events such as
damage, pickups, or sounds.

## Gravity

Each scene has its own gravity, because each scene has its own physics worlds (see
[Physics across scenes](#physics-across-scenes)). The 2D and 3D worlds are independent:
`gravity2D` drives the Box2D world and `gravity3D` drives the Jolt world. Both default to
`(0, -9.81)` m/s².

In the editor, select the scene in the Properties window and set **Gravity** in the
**Physics** section — 2D scenes edit the 2D world, 3D scenes the 3D world. The value is
saved with the scene and applied in exported projects. A 2D scene also sets its
[wind](#2d-wind) there.

=== "C++"

    ```cpp
    scene.setGravity2D(Vector2(0, -20));       // snappier platformer fall
    scene.setGravity3D(Vector3(0, -3.7f, 0));  // Mars
    ```

=== "Lua"

    ```lua
    scene.gravity2D = Vector2(0, -20)
    scene.gravity3D = Vector3(0, -3.7, 0)
    ```

Scale the response per body with [Body2D — gravityScale](../reference/classes/body2d.md#gravityscale)
or [Body3D — gravityFactor](../reference/classes/body3d.md#gravityfactor). Changing
gravity at runtime does not wake sleeping bodies — they pick up the new value when
something wakes them.

## 2D physics

2D physics uses Box2D. A body can contain several shapes and each shape can have
density, friction, restitution, rolling resistance, a tangent speed for conveyor belts,
sensor state, and collision filtering. In exported games
a body holds at most `MAX_SHAPES_2D` shapes and a shape at most `MAX_SHAPE_POINTS_2D`
points. They default to 4 and 8, and the export raises them when your scenes or bundles
use more. For bodies a script builds with more, raise them in
[Project Settings → Build → Capacities](../editor/project-settings.md#capacities).

| Shape | Use it for |
| --- | --- |
| Box/polygon | Platforms, crates, walls, characters with simple silhouettes |
| Circle | Balls, radial triggers, wheels |
| Capsule | Characters, rounded obstacles |
| Segment | Thin walls and edges that block from both sides |
| Chain | Terrain outlines and hollow containers; blocks from one side only |

```cpp
Body2D body = object.getBody2D();
body.createBoxShape(64, 32);
body.setType(BodyType::DYNAMIC);
body.setLinearVelocity(Vector2(200, 0)); // points per second
```

### Chain shapes

A chain is a line of connected edges for level outlines: bodies slide along it without
catching where edges meet. It collides on one side only, to the right of each edge going
from one vertex to the next. Counter-clockwise vertices make a closed chain solid from the
outside, like a platform. Clockwise vertices make it solid from the inside, like a ring
that keeps a ball in. Rotating or mirroring the body doesn't change the side.

When a body is selected, ticks on its chain edges point to the colliding side, and
**Collision Side → Reverse** in the shape's properties flips it. **Loop** closes the chain.
An open chain doesn't collide on its first and last edges, so add one extra vertex at each
end. Chains have no mass, so use them on static or kinematic bodies. See
[Body2D — createChainShape](../reference/classes/body2d.md#createchainshape) for code.

### Tilemap collision

A Polygon shape can take its geometry from the [Tilemap](../reference/classes/tilemap.md)
on the same entity. In the editor, set the shape's **Source** to **Entity Tilemap**; in
code, call `createTilemapShape()`. Tiles that touch are joined into boxes, and tiles
whose rect has **Collision** turned off are left out. However many boxes it makes, it
counts as one shape toward `MAX_SHAPES_2D`.

The tiles are read when the body loads. After a script changes tiles, set
`needUpdateShapes` on the Body2DComponent to rebuild the boxes.

=== "C++"

    ```cpp
    Body2D body = level.getBody2D(); // level is a Tilemap with its tiles placed
    body.createTilemapShape();
    ```

=== "Lua"

    ```lua
    local body = level:getBody2D() -- level is a Tilemap with its tiles placed
    body:createTilemapShape()
    ```

See [Tileset Slicer](../editor/tileset-slicer.md#adding-collision) for the editor steps.

## 3D physics

3D physics uses Jolt Physics. Bodies can use primitives, compound shapes, mesh shapes,
or height fields. Use simple primitives for dynamic bodies whenever possible, and
reserve mesh shapes for static world geometry.

| Shape | Use it for |
| --- | --- |
| Box/sphere/capsule/cylinder | Dynamic props and characters |
| Convex hull | Medium-complexity dynamic objects |
| Mesh | Static level collision |
| Height field | Terrain collision, [solid foliage](terrain.md#foliage) included |

How much a body grips and bounces is its **Friction** and **Restitution** in Properties, the
same for all of its shapes. In its **Velocity** section, **Linear Damping** and **Angular Damping**
slow a dynamic body down by itself, and **Max Linear** and **Max Angular** are the fastest it can
move and turn. See [Body3D — linearDamping](../reference/classes/body3d.md#lineardamping-angulardamping).

Each scene's 3D world holds up to 10,240 bodies, with up to 20,480 pairs of them in contact in
one step. Past that, Jolt ignores the extra contacts and the log warns; see
[Engine capacity macros](../reference/build-options.md#engine-capacity-macros) to raise the
limits. In exported games a body holds at most `MAX_SHAPES_3D` shapes, 4 by default and
raised by the export when your scenes or bundles use more; for bodies a script builds with
more, raise it in [Project Settings → Build → Capacities](../editor/project-settings.md#capacities).

A mesh shape's **Build Quality** favors faster collision queries by default; **Favor Build
Speed** makes a large mesh load sooner, at a cost on every query against it. A height field's
**Bits Per Sample** (8 by default, up to 16) sets how precisely it stores each height: more
bits follow steep terrain closer and use more memory. See
[Body3D — setShapeBuildQuality](../reference/classes/body3d.md#setshapebuildquality) and
[setShapeBitsPerSample](../reference/classes/body3d.md#setshapebitspersample).

A hull, mesh or height field made from a model or a terrain waits for its file. While
[`loadScene`](../reference/classes/scenemanager.md#loadscene) loads a scene, its 3D bodies and
characters hold still until all these shapes are ready, so nothing falls through a ground that
is still loading. A body added later, by a bundle for example, joins when its file is ready
and the others keep moving meanwhile.

```cpp
Body3D body = object.getBody3D();
body.createCapsuleShape(0.8f, 0.25f);
body.setType(BodyType::DYNAMIC);
body.setAllowedDOFs2DPlane();
```

`setAllowedDOFs2DPlane()` keeps the body on the XY plane, as 2D gameplay in a 3D scene needs.

A body turns and balances around its center of mass, which its shapes give. **Override Center** in
Properties, or [centerOfMass](../reference/classes/body3d.md#centerofmass) from code, puts it
elsewhere, as at the bottom of a toy that always stands up again. The scene view marks it with an amber
cross.

In the editor, the Body3D component of a dynamic body has an **Axis Lock** section: tick
**Position Z** and **Rotation X** and **Y** for the same result. Physics does not move a locked
axis, and one axis always stays free. From code, see
[Body3D — setAllowedDOFs](../reference/classes/body3d.md#setalloweddofsall-setalloweddofs2dplane-setalloweddofs).

### 2D sensors

In 2D the flag lives on each **shape**, so one body can mix solid and trigger shapes (a
character with a solid box and a foot sensor, a chest with a solid lid and a pickup zone).
Tick **Sensor** on the shape in the Body2D component of the Properties window — the editor
draws sensor shapes in orange — or set it from code with
[Body2D — setShapeSensor](../reference/classes/body2d.md#setshapesensor). A sensor never
pushes anything; its overlaps arrive through `beginSensorContact2D` / `endSensorContact2D`
on the [PhysicsSystem](../reference/classes/physicssystem.md), which name the sensor first
and the visitor second. The visitor's shape is only reported with its **Sensor Events** on,
which are off by default: tick them on the hero's shape. Give shapes a category bit so the
callback can tell a coin from a spike:

=== "C++"

    ```cpp
    Body2D coin = coinSprite.getBody2D();
    coin.createCircleShape(Vector2(0, 0), 22.0f);
    coin.setShapeSensor(true);
    coin.setCategoryBitsFilter(0x0010);

    // on the hero
    Body2D(scene, getEntity()).setShapeSensorEvents(true);
    REGISTER_EVENT(scene->getSystem<PhysicsSystem>()->beginSensorContact2D, onSensor);

    void Hero::onSensor(Body2D sensor, unsigned long shape, Body2D visitor, unsigned long) {
        if (visitor.getEntity() != getEntity()) return;
        if (sensor.getCategoryBitsFilter(shape) & 0x0010) collect(sensor.getEntity());
    }
    ```

=== "Lua"

    ```lua
    local coin = coinSprite:getBody2D()
    coin:createCircleShape(Vector2(0, 0), 22)
    coin.shapeSensor = true
    coin:setCategoryBitsFilter(0x0010)

    -- on the hero
    hero:getBody2D().shapeSensorEvents = true
    ```

Two sensors never report each other. Ray casts do hit sensors, in 2D and in 3D: leave them out
with a category of their own.

### 3D sensors

A whole 3D body can be turned into a trigger volume with the **Sensor** flag: it still
reports contacts, but produces no collision response. Use it for checkpoints, pickup
volumes, damage zones, and detection areas.

In the editor, tick **Sensor** in the Body3D component of the Properties window. The flag
is stored on the component, so it is saved with the scene, applied in exported projects,
and kept when the body is rebuilt (for example after changing shapes). From code, set it
with [Body3D — sensor](../reference/classes/body3d.md#sensor) before or after `load()`:

=== "C++"

    ```cpp
    Body3D trigger = checkpoint.getBody3D();
    trigger.createBoxShape(2, 2, 2);
    trigger.setIsSensor(true);
    trigger.load();
    ```

=== "Lua"

    ```lua
    local trigger = checkpoint:getBody3D()
    trigger:createBoxShape(2, 2, 2)
    trigger.sensor = true
    trigger:load()
    ```

Sensor overlaps arrive through the regular 3D contact events below, and the
[Contact3D](../reference/classes/contact3d.md) passed to them carries a `sensor` flag so
trigger contacts can be told apart from solid ones. A static sensor only sees **awake**
dynamic and kinematic bodies; make the sensor itself dynamic or kinematic when it must
also detect sleeping bodies.

A [3D character](#3d-characters) reaches these events too. Each side is a
[Collider3D](../reference/classes/collider3d.md): `isCharacter3D()` tells a character from a
body, and `getCharacter3D()` or `getBody3D()` gives its own handle. In Lua the side already is
the Character3D or the Body3D.

=== "C++"

    ```cpp
    void Checkpoint::onContactAdded(Collider3D colliderA, Collider3D colliderB, Contact3D contact){
        if (colliderA.getEntity() != entity && colliderB.getEntity() != entity) return;
        Collider3D other = (colliderA.getEntity() == entity) ? colliderB : colliderA;
        if (contact.isSensor() && other.isCharacter3D()){
            reached = true;
        }
    }
    ```

=== "Lua"

    ```lua
    function Checkpoint:onContactAdded(colliderA, colliderB, contact)
        if colliderA.entity ~= self.entity and colliderB.entity ~= self.entity then return end
        local other = colliderA.entity == self.entity and colliderB or colliderA
        if contact.sensor and other:isCharacter3D() then
            self.reached = true
        end
    end
    ```

### Buoyancy

A dynamic 3D body floats in a [Water](../reference/classes/water.md) once its
**buoyancy** is above `0`. Every fixed step, while the body's centre of mass is inside the
water's area, the engine pushes it up by the part of its shape below the wave surface and
tilts it with the waves, then drags it with the water. No script is needed.

In the editor, the Body3D component of a dynamic body has a **Buoyancy** section:

| Field | Default | Purpose |
| --- | --- | --- |
| **Buoyancy** | `0` | `1` is neutral, more floats and less sinks. `0` ignores the water. |
| **Drag** | `0.5` | How much the water slows the body down. Shown when Buoyancy is above `0`. |
| **Angular Drag** | `0.01` | How much the water slows the body rotation. Shown when Buoyancy is above `0`. |

A box with a buoyancy of `2` floats about half under, `1.4` about 70% under, and `0.8`
sinks slowly. The values are saved with the scene and applied in exported projects; from
code they are [Body3D — buoyancy](../reference/classes/body3d.md#buoyancy),
`waterDrag`, and `waterAngularDrag`:

=== "C++"

    ```cpp
    Body3D body = barrel.getBody3D();
    body.createCylinderShape(0.5f, 0.4f);
    body.setType(BodyType::DYNAMIC);
    body.setBuoyancy(2.0f);
    body.load();
    ```

=== "Lua"

    ```lua
    local body = barrel:getBody3D()
    body:createCylinderShape(0.5, 0.4)
    body.type = BodyType.DYNAMIC
    body.buoyancy = 2
    body:load()
    ```

The water has no current: a floating body bobs and rocks with the waves but is not carried
along by them. Bodies outside every water's area, and static or kinematic bodies, are not
affected. Neither are bodies inside a
[Water Exclusion](../reference/classes/waterexclusion.md), so cargo rests on the floor of a
boat; the boat, which owns the volume, still floats. For an object without physics, read the surface with
[Water.getHeight](../reference/classes/water.md#getheight-getnormal) instead.

To react to the water, such as a splash when a body enters it or a state when it sinks, ask
how much of it is under with
[Body3D.getSubmergedVolume](../reference/classes/body3d.md#getsubmergedvolume). It takes a
surface point and normal, so it also serves a body floated by your own forces.

The Water component has a **Buoyancy** section too:

| Field | Default | Purpose |
| --- | --- | --- |
| **Buoyancy** | On | Floats the bodies whose Buoyancy is above `0`. Turn it off for water that is only for show. |
| **Depth** | `0` | How far below the surface bodies still float. `0` has no bottom. Shown when Buoyancy is on. |

Where waters overlap, a body floats in the one with the highest bottom that it is still
above, so a pool with a **Depth** over a lake floats only the bodies inside it and the lake
floats the rest. The bottom is not a floor: a body that plunges below it sinks through, so
give a pool a collider too. From code they are
[Water — buoyancy](../reference/classes/water.md#buoyancy-buoyancydepth) and
`buoyancyDepth`.

## Moving a body

A physics body owns its own pose. The engine syncs it with the entity's transform once
per fixed step: **transform → body** before the step, **body → transform** after it. Which
API you use depends on where your code runs.

| Where | Continuous movement | Teleport |
| --- | --- | --- |
| `onFixedUpdate` | `setLinearVelocity` / `applyForce` | `Body2D`/`Body3D` `setPosition` |
| `onUpdate`, input events | not recommended for bodies | `Object::setPosition` also works, but not for a kinematic body |

!!! warning "Transform positions and rotations written in onFixedUpdate are discarded"

    `Engine::onFixedUpdate` runs **between** those two syncs. A position or rotation
    written to the transform there is read back over by the post-step sync before
    anything renders it, so the write silently does nothing — no error, no warning,
    unless you also call `Object::updateTransform()` to refresh the world transform the
    pre-step sync reads. Moving a **parent** of a body-carrying entity has the same
    effect on the body. The body pose API below avoids the whole ordering question, except
    when a parent moved in the same callback: call `updateTransform()` on the parent before
    placing the body.

    The exact scope is worth knowing:

    - **3D bodies** — always. The post-step sync writes back every body each step.
    - **2D bodies** — only when Box2D reports the body as moved. A sleeping or static
      `Body2D` produces no move event, so a transform write there survives and reaches
      the body on the next sync. Do not rely on it: whether a body sleeps is the
      simulation's decision, not yours.
    - **Scale** — not affected. Neither path writes scale back, so `Object::setScale`
      persists. Only its effect is delayed: the collider is resized once the world
      scale refreshes in the next variable-timestep pass.

Use the body's own pose API instead. It writes to the simulation directly and updates
the transform for you, so it works from any callback:

=== "C++"

    ```cpp
    void Player::onFixedUpdate() {
        // Continuous movement: let the solver do the work
        body.setLinearVelocity(Vector3(input.x * speed, body.getLinearVelocity().y, input.z * speed));

        // Teleport: write the body pose, never the transform
        if (fellOffTheMap) {
            body.setPosition(spawnPoint);
            body.setLinearVelocity(Vector3::ZERO);
        }
    }
    ```

=== "Lua"

    ```lua
    function Player:onFixedUpdate()
        body.linearVelocity = Vector3(input.x * speed, body.linearVelocity.y, input.z * speed)

        if fellOffTheMap then
            body.position = spawnPoint
            body.linearVelocity = Vector3(0, 0, 0)
        end
    end
    ```

Entities **without** a physics body have no such restriction — `Object::setPosition`
works from `onFixedUpdate` as usual.

Outside `onFixedUpdate`, a transform write reaches the body only in the part it changed.
Turning the entity with `Object::setRotation`, such as a sprite that tilts with its speed
every frame, leaves the position to the simulation, so the body keeps moving at its own
velocity; moving it with `Object::setPosition` leaves its rotation. Box2D does not own Z,
so the Z of a `Body2D` entity can change at any time, for example to sort sprites by depth.

Prefer velocities and forces over teleporting whenever the motion is continuous.
Teleporting skips collision detection between the old and new pose, so a body can pass
straight through walls. Do not scale forces or torques by `Engine::getDeltatime()`: the
solver already integrates them over the fixed step.

A **kinematic** body is the exception to teleporting: when its transform changes outside
the fixed step — an [animation](animation.md#keyframe-tracks-timeline-authored), a moving
parent, or `Object::setPosition` in `onUpdate` — the body moves there with a velocity over
the fixed steps of the frame. That velocity carries the bodies standing on a moving
platform and pushes the ones in its way. Only the changed part is driven: a kinematic body
turned by its transform keeps the linear velocity a script gave it.

A jump of a hundred metres is then a speed of thousands of metres a second, and what touches
the body is thrown. To put a kinematic body somewhere instead, use its own `setPosition` and
`setRotation`, or `setAngle` in 2D: it is there at once, and then goes on following its
transform. The jump gives it no velocity, but one that a script set before stays, so clear it if
the body has to stand still. When its parent jumps, move the parent first and then put the body. The parts of a
[3D](#3d-ragdolls) or [2D](2d-skeletons.md#2d-ragdolls) ragdoll follow the animation the same way,
so after its model jumps call the ragdoll's `load`.

=== "C++"

    ```cpp
    // a horse back at the farm, a Body3D
    body.setPosition(stable);
    body.setRotation(facingOut);
    body.setLinearVelocity(Vector3(0, 0, 0));
    body.setAngularVelocity(Vector3(0, 0, 0));
    ```

=== "Lua"

    ```lua
    -- a horse back at the farm, a Body3D
    body.position = stable
    body.rotation = facingOut
    body.linearVelocity = Vector3(0, 0, 0)
    body.angularVelocity = Vector3(0, 0, 0)
    ```

### Smooth motion between steps

The simulation advances in fixed steps, 60 per second by default, while frames come as
fast as the display allows. So that a body does not jump once per step and stand still
in between, its transform is **interpolated**: every frame it is drawn between the body's
poses at the last two steps. The transform then trails the body by less than one step.
A [2D character](#2d-characters), a [3D character](#3d-characters) and the bones of a
[3D ragdoll](#3d-ragdolls) are drawn the same way.

- Gameplay logic reads the body: `Body2D`/`Body3D` `getPosition` and `getRotation`.
- Whatever follows the body on screen, such as a camera, reads the transform
  (`Object::getWorldPosition`). Following the body pose brings the per-step jumps back.
- `setPosition` on the body or the object is a jump: the body is drawn there at once,
  not on its way there.
- A body moved by its transform, like an animated kinematic platform, is drawn where the
  transform puts it.

=== "C++"

    ```cpp
    // camera target, not Body3D(scene, entity).getPosition()
    Vector3 focus = Object(scene, entity).getWorldPosition();
    ```

=== "Lua"

    ```lua
    -- camera target, not body.position
    local focus = Object(self.scene, self.entity):getWorldPosition()
    ```

To have the transform hold the body pose of the last step instead, turn it off with
`PhysicsSystem::setInterpolation(false)` (`scene:getPhysicsSystem().interpolation = false`
in Lua).

### Slow motion

The [timeScale](../reference/classes/scene.md#timescale) of the scene slows the physics down
or speeds it up, together with its actions, particles and water. Each fixed step then covers
less or more time, so slow bodies still move smoothly.

## 3D characters

A player or an NPC that walks is usually not a dynamic body: a dynamic capsule tips over,
bounces off steps, slides down every slope and needs its ground found by hand. Doriax has a
**3D Character** for this, built on Jolt Physics' `CharacterVirtual`. Right-click the model in
the Structure panel and choose **Add 3D Character**, or use **New component → 3D Character**;
the entity needs no Body3D. **Create entity → Physics → Character 3D** makes a new entity with
one.

![A character's capsule and its step height drawn in the editor, with the 3D Character properties](../assets/screenshots/tutorial-character-edit.png)

The capsule stands on the entity origin, so a model with its origin at its feet needs no
offset. The editor draws it, with an amber ring at the **Step Up** height.

| Property | Default | What it does |
| --- | --- | --- |
| **Height** / **Radius** | `1.8` / `0.3` | Size of the capsule, scaled with the entity |
| **Max Slope** | `45` | Steepest ramp it walks up, in degrees; it slides down steeper ones |
| **Support Angle** | `90` | How far up its rounded bottom a contact holds it up, from Max Slope to `90`; lower drops it off edges sooner |
| **Step Up** | `0.4` | Highest step it climbs while walking |
| **Step Down** | `0.5` | How far down it keeps to the ground on ramps and stairs, `0` to turn off |
| **Gravity Factor** | `1` | Scales the scene's 3D gravity |
| **Air Control** | `1` | `1` steers in the air as on the ground, `0` keeps the momentum of the jump |
| **Mass** / **Max Strength** | `70` / `100` | Weight on what it stands on (kg), force it pushes bodies with (N) |
| **Padding** | `0.02` | Gap it keeps from what it touches |
| **Inner Body** | on | A kinematic body in the capsule, so rays and sensors find it |
| **Category** / **Mask** | `1` / all | What it is and what it collides with, see [Contacts and filtering](#contacts-and-filtering) |

A script sets where it walks and when it jumps; the physics system does the rest every
fixed step: gravity, sliding along walls, steps, ramps, moving platforms and pushing
dynamic bodies. The character writes its position to the transform, drawn smoothly between
steps like a body, and leaves the rotation to the script.

=== "Lua"

    ```lua
    function Player:onUpdate()
        local character = Character3D(self.scene, self.entity)

        -- along the ground, kept until changed
        character.moveVelocity = direction * self.speed

        if character:isOnGround() and Input.isKeyPressed(Input.KEY_SPACE) then
            character:jump(5)
        end
    end
    ```

=== "C++"

    ```cpp
    void Player::onUpdate(){
        Character3D character(getScene(), getEntity());

        character.setMoveVelocity(direction * speed);

        if (character.isOnGround() && Input::isKeyPressed(D_KEY_SPACE)){
            character.jump(5.0f);
        }
    }
    ```

`moveVelocity` can be set from `onUpdate` or `onFixedUpdate`: it is a request the next step
reads, not a pose. To teleport, set `position` on the character or move the entity's transform.

**Ground detection** comes with it: `isOnGround()` is true on walkable ground,
`isSupported()` also on a slope too steep to walk, and `getGroundState()` tells the four cases
apart. `getGroundNormal()`, `getGroundVelocity()` and `getGroundEntity()` describe what it
stands on — a moving platform, a crate, another character. Read them after the step, in
`onUpdate`, to choose animations or allow a jump.

Characters push each other. Players of the same team, or a crowd of NPCs, pass through each
other instead when they share a category bit that their masks leave out (cell 2 on in
**Category** and off in **Mask**, under **Collision**). They still walk on the ground and push
everyone else. A ragdoll or a cape on them needs the same bits, set on its own component:

=== "Lua"

    ```lua
    character:setBitsFilter(0x0002, 0xFFFD) -- category 2, every mask bit but 2
    ```

=== "C++"

    ```cpp
    character.setBitsFilter(0x0002, 0xFFFF & ~0x0002);
    ```

The [3D Character tutorial](../tutorials/3d-character.md) builds a level with a ramp, stairs
and a crate and walks a character over it. See [Character3D](../reference/classes/character3d.md)
for the whole API, crouching with `setShape` included.

## 2D characters

A platformer hero walks better as a **2D Character** than as a dynamic body, for the same
reasons as in 3D. Right-click the entity in the Structure panel of a 2D scene and choose
**Add 2D Character**, or use **New component → 2D Character**. **Create entity → Physics →
Character 2D** makes a new entity with one. The entity needs no Body2D and cannot have one.

The capsule is not a Box2D body. Each fixed step, once the bodies have moved, the physics
system moves it through the world with Box2D's mover queries. It stands on the entity origin and
always stays upright against the scene's 2D gravity. The editor draws it in green, with a mark at
the feet, and in red when physics cannot move it, such as on an entity with an uneven scale. Put
the sprite in a child entity with its **Pivot** on **Bottom Center**, so the capsule and the
picture share the feet, and flip the child to face left.

| Property | Default | What it does |
| --- | --- | --- |
| **Height** / **Radius** | `64` / `16` | Size of the capsule in points, caps included, scaled with the entity |
| **Max Slope** | `45` | Steepest ramp it walks up, in degrees; it slides down steeper ones |
| **Step Down** | `16` | How far down, in points, it keeps to the ground past ledges and ramp tops, `0` to turn off |
| **Gravity Factor** | `1` | Scales the scene's 2D gravity |
| **Air Control** | `1` | `1` steers in the air as on the ground, `0` keeps the momentum of the jump |
| **Category** / **Mask** | `1` / all | What it is and what it collides with, see [Contacts and filtering](#contacts-and-filtering) |

A script sets the walking velocity, in points per second, and asks for jumps:

=== "Lua"

    ```lua
    function Player:onUpdate()
        local character = Character2D(self.scene, self.entity)

        local direction = 0
        if Input.isKeyPressed(Input.KEY_LEFT) then direction = direction - 1 end
        if Input.isKeyPressed(Input.KEY_RIGHT) then direction = direction + 1 end

        -- along the ground, kept until changed
        character.moveVelocity = Vector2(direction * 240, 0)

        if character:isOnGround() and Input.isKeyPressed(Input.KEY_SPACE) then
            character:jump(460)
        end
    end
    ```

=== "C++"

    ```cpp
    void Player::onUpdate(){
        Character2D character(getScene(), getEntity());

        float direction = 0.0f;
        if (Input::isKeyPressed(D_KEY_LEFT)) direction -= 1.0f;
        if (Input::isKeyPressed(D_KEY_RIGHT)) direction += 1.0f;

        character.setMoveVelocity(Vector2(direction * 240.0f, 0.0f));

        if (character.isOnGround() && Input::isKeyPressed(D_KEY_SPACE)){
            character.jump(460.0f);
        }
    }
    ```

The physics system does the rest every fixed step. The character walks along the ground at the
same speed up and down ramps, and follows it down by **Step Down**. Walls, ceilings and ramps
steeper than **Max Slope** stop it, and it slides down the steep ones. A low edge rolls under its
rounded bottom, up to about 4.7 points for the default capsule, and anything higher is a wall to
jump over. It rides platforms that move or turn, and leaves one with the platform's velocity.
From the next step **Air Control** steers its speed across: the default of 1 moves it at its own
walking speed at once, and 0 keeps the platform's speed for the whole jump. A rising platform's
upward speed always carries into the jump. A jump asked for anywhere but on walkable ground is
dropped, so a double jump sets `linearVelocity` instead.

What the capsule meets works differently from a body:

- Static, kinematic and dynamic bodies all hold it up and block it, but it never pushes a
  dynamic body or weighs on it. A crate in the way stops it.
- A body that moves into it shoves it. A dynamic one never shoves it into the ground or a wall,
  and passes through it there.
- Sensors never block it and get no events from it, and rays, bodies and other characters pass
  through it. To know it reached a place, compare its position with that place.
- The [2D wind](#2d-wind) never moves it.

Ground detection is as in 3D, with three states instead of four: `ON_GROUND`,
`ON_STEEP_GROUND` and `IN_AIR`, with no `NOT_SUPPORTED`. Read them with `isOnGround()`,
`isSupported()` and `getGroundState()`, and use `getGroundNormal()`, `getGroundVelocity()` and
`getGroundEntity()` for what it stands on. To teleport, set `position` on the character or move the entity's transform.

The [2D Character tutorial](../tutorials/2d-character.md) builds a level with a moving
platform, a gap to jump and a rope bridge with crates in the wind. See
[Character2D](../reference/classes/character2d.md) for the whole API and how it differs from
Character3D.

## 2D wind

Box2D can blow air on 2D bodies. Turn on **Wind Enabled** in the **Physics** section of a 2D
scene's properties and set **Wind Velocity**, in points per second. Every fixed step, just
before the world steps, that air blows on each Body2D with **Affected by Wind** on, under
**Wind** in its properties. **Drag**, **Lift** and **Wake** show once it is on:

| Property | Default | What it does |
| --- | --- | --- |
| **Affected by Wind** | off | Whether the scene's wind blows on this body |
| **Drag** | `1` | How much the body's own motion counts: `1` pushes it until it moves with the air, `0` pushes it the same at any speed |
| **Lift** | `0` | Push across the air on faces tilted against it, like a kite. Circles get none |
| **Wake** | off | Wakes a sleeping body, so it answers a wind that changes |

Only dynamic bodies move. The push grows with the square of the speed of the air against the
body, and with the body's width across it. Light bodies, with a low shape density, blow away
first, and friction holds a body on the ground until the wind beats it. Each shape is blown on
its own, so overlapping shapes add up, and nothing shields what is behind it. A wind velocity of
zero is still air, which slows the bodies moving through it.

For a gust, change the scene's wind from a script. For air that only some bodies feel, like an
updraft, call `applyWind` on those bodies at every fixed step:

=== "Lua"

    ```lua
    function Balloon:onFixedUpdate()
        -- 300 points/s upwards, drag 1, no lift, wakes the body
        self.body:applyWind(Vector2(0, 300), 1, 0, true)
    end
    ```

=== "C++"

    ```cpp
    void Balloon::onFixedUpdate(){
        body.applyWind(Vector2(0.0f, 300.0f), 1.0f, 0.0f, true);
    }
    ```

It never moves [2D characters](#2d-characters), and it is not the
[wind that sways meshes](shader-files.md#wind). See
[applyWind](../reference/classes/body2d.md#applywind) for how Box2D computes the force, and
[wind2DEnabled / wind2DVelocity](../reference/classes/scene.md#wind2denabled-wind2dvelocity).

## 3D soft bodies

Cloth, flags, curtains and squishy balls are soft bodies: the entity's own mesh, with each
vertex simulated as a particle and the edges between them keeping their length. Doriax builds
them on Jolt Physics' soft bodies, as Godot's `SoftBody3D` does, and simulates the mesh in place
like Unity's `Cloth`: the soft body writes the moved vertices into the mesh every frame.

**Create entity → Physics → Cloth 3D** makes a 2 m sheet of 20 × 20 segments that hangs from
one edge. To make another mesh soft, right-click it in the Structure panel and choose
**Add 3D Soft Body**, or use **New component → 3D Soft Body**. The mesh needs enough vertices to
bend: a **Plane** made with **Create Shape** is one quad unless you give it **Segments**. A closed
mesh, such as a **Sphere**, starts as a ball instead of cloth — see
[Balls and cushions](#balls-and-cushions).

![A cloth with its pinned edge, painted with the Paint Pins brush, and the 3D Soft Body properties](../assets/screenshots/physics-softbody-pins.png)

| Property | Default | What it does |
| --- | --- | --- |
| **Mass** | `1` | kg, shared by the vertices that are not pinned |
| **Stiffness** | `1` | `1` keeps the edges at their length, lower stretches like rubber |
| **Bending** | `0` | How much it resists folding; `0` folds freely like thin cloth |
| **Pressure** | `0` | Pushes a closed mesh outwards, like the air in a ball |
| **Damping** / **Friction** / **Restitution** | `0.1` / `0.5` / `0` | Slows the vertices down; the contacts with other bodies |
| **Gravity Factor** | `1` | Scales the scene's 3D gravity |
| **Vertex Radius** | `0.01` | Gap the vertices keep from what they touch |
| **Iterations** | `5` | Solver passes per step: more is stiffer and costs more |
| **Tethers** | on | Keeps each vertex within its rest distance of the nearest pin |
| **Max Distance** / **Backstop** | `0` / `0` | How far vertices move from their pins or skin, and behind the skin (`0` is no limit / off) |
| **Factor** / **Velocity** / **Turbulence**, under **Wind** | `0` / `0, 0, 0` / `0.5` | How much of the scene wind it feels, a wind of its own, and the eddies in both — see [Cloth in the wind](#cloth-in-the-wind) |

### Pinning vertices

Pinned vertices are not simulated: they follow the entity, and the cloth hangs from them. To pin
them, select the soft body, press **Paint Pins** in its Properties and drag over the mesh in the
scene view, like Unity's cloth constraint painting or Godot's soft body pins. Every vertex shows
as a cross, pinned ones in orange; holding Shift unpins them. The brush skips the vertices
facing away from the camera unless **Backfaces** is on, and each stroke is one step of undo.

Since pins follow the entity, moving it drags the cloth after them: a flag is a child of its
pole, a curtain the child of a moving door. Without pins, moving the entity moves the whole soft
body.

### Capes and other skinned cloth

On the mesh of a skinned model, such as a cape node of a character, the pinned vertices follow
the skin instead, so the cape stays on the shoulders while the rest swings with the animation.
**Max Distance** keeps every vertex within that distance of where the skin would put it, and
**Backstop** keeps it from going behind the skinned surface, so the cape does not sink into the
back. These are the Max Distance and Backstop that Unity and Unreal paint per vertex, here one
value for the whole mesh. Add the soft body to the cape's own mesh entity, under the model.
With no pins and no **Max Distance** nothing holds the cloth to the skin: it falls off, and the
Output panel warns about it when the scene runs. **Backstop** alone does not hold it, as it only
pushes vertices out from behind the skin.

### Cloth in the wind

Set **Factor**, under **Wind**, to `1` and the soft body feels the scene wind: a flag streams,
laundry billows and a ball drifts away. This is the wind that
[sways the plants](rendering-pipeline.md#wind), with the same gusts: `Wind.velocity`, in meters
per second, which the scene properties show under **Shader Parameters** once a soft body or a
shader uses it. A lower **Factor** suits a place that the wind hardly reaches.

**Velocity** is a wind of its own, in meters per second and world axes, added to the scene's:
a fan in front of a curtain needs no script. **Turbulence** is the strength of the eddies in
both, which make the cloth flutter; `0` is a steady flow.

=== "Lua"

    ```lua
    self.scene:setShaderParameter("Wind", "velocity", Vector3(8, 0, 0))

    local flag = SoftBody3D(self.scene, self.entity)
    flag.windFactor = 1
    ```

=== "C++"

    ```cpp
    getScene()->setShaderParameter("Wind", "velocity", Vector3(8.0f, 0.0f, 0.0f));

    SoftBody3D flag(getScene(), getEntity());
    flag.setWindFactor(1.0f);
    ```

The air presses on each face by how fast it goes through it. So a cape with a **Factor** above
`0` trails behind a runner without any wind, and the same wind moves a light cloth more than a
heavy one: a square meter of cotton weighs about 0.2 kg, one of canvas 0.5 kg. In still air the
cloth comes to rest and costs nothing, and in the wind it never does: set the **Factor** of
cloth that is too far away to be seen to `0`.

### Balls and cushions

A closed mesh, such as a **Sphere** or a **Box**, keeps its shape with the air inside it, its
**Pressure**. Without pressure it is an empty bag: it folds up as soon as it moves, even before
it lands, and with no **Bending** either the Output panel warns about it when the scene runs. So
adding the soft body in the editor to a closed mesh makes a ball: pressure for its size and mass
(about `100` for a 1 kg sphere of radius 1), **Bending** `0.5` and `10` **Iterations**. One
added from a script, or to the mesh of a skinned model, starts as cloth, with no pressure.

That pressure grows with the mass and with the square of the radius, which inflates any ball by
about 1%. More makes it firmer and inflates it beyond its size; less lets it squash under its
own weight. The poles of a **Sphere**, where many thin triangles meet, crease a little; more
**Iterations** keep them smoother. A plane ignores pressure.

A script pushes a soft body with `applyImpulse`, on the whole body or on one vertex, and reads
the vertices with `getVertexPosition`:

=== "Lua"

    ```lua
    function Flag:onUpdate()
        if Input.isKeyPressed(Input.KEY_G) then
            -- a gust on the whole flag
            SoftBody3D(self.scene, self.entity):applyImpulse(Vector3(0, 0, -3))
        end
    end
    ```

=== "C++"

    ```cpp
    void Flag::onUpdate(){
        if (Input::isKeyPressed(D_KEY_G)){
            SoftBody3D(getScene(), getEntity()).applyImpulse(Vector3(0.0f, 0.0f, -3.0f));
        }
    }
    ```

Soft bodies collide with bodies and ragdolls, but only at their vertices, and not with other
soft bodies; they send no contact events. A character walks through cloth while its inner body
pushes it aside, except the cloth on its own model. In the editor they run only while playing,
and stopping gives the mesh its rest shape back. See [SoftBody3D](../reference/classes/softbody3d.md)
for the whole API.

What runs into a cloth needs a shape broad enough to span several of its vertices, or it passes
between them and shows through the cloth, above all with a coarse mesh. A round one, such as a
capsule that lies across the way, helps the cloth slide over it.

A light cloth does not hold a heavy body: a cloth of 1 kg lets a ragdoll of 70 kg fall through.
Up to about three times its weight the cloth holds with the default **Iterations**, and with `15`
about ten times. Beyond that, give the cloth more **Mass** or the body less.

Looking for collisions is most of what a small cloth costs, more so over a terrain or a large
mesh. For a flag or a curtain that touches nothing, clear its whole **Mask** under **Collision**.

## 3D vehicles

A 3D Vehicle drives a dynamic body on wheels: cars, trucks, karts, buggies, trikes. Jolt
Physics' vehicle constraint gives it the contact of each wheel with the ground, the suspension
and the friction. The engine adds the gears, the brakes, the steering, the way the tires lose
their grip, and a driver assist that makes it easy to drive with a keyboard.

**Create → Physics → Vehicle 3D** makes a car that already drives. For a model of your own,
right-click it in the Structure panel and choose **Add 3D Vehicle**, or use
**New component → 3D Vehicle**. It looks for the wheels under the entity, which are the ones with
*wheel*, *tire* or *tyre* in their name, each a mesh or a group with the parts of a wheel, sizes
them by their meshes, and adds a dynamic body around the rest of the model when the entity has
none. **Find Wheels** in Properties looks again. The front of the vehicle is `+Z`, where the arrow
of the scene view points, and the wheels stay where the model has them: that is where they rest on
flat ground.

![A 3D Vehicle in the scene view, with its wheels and its front, and its properties](../assets/screenshots/physics-vehicle.png)

A script is the driver. It sets the throttle, the steering and the brakes, and the vehicle does
the rest, wheels included:

=== "Lua"

    ```lua
    function Car:init()
        self.vehicle = Vehicle3D(self.scene, self.entity)
        RegisterEngineEvent(self, "onFixedUpdate")
    end

    local function pressed(key)
        return Input.isKeyPressed(key) and 1 or 0
    end

    function Car:onFixedUpdate()
        self.vehicle.throttle = pressed(Input.KEY_UP) - pressed(Input.KEY_DOWN)
        self.vehicle.steering = pressed(Input.KEY_RIGHT) - pressed(Input.KEY_LEFT)
        self.vehicle.handbrake = pressed(Input.KEY_SPACE)
    end
    ```

=== "C++"

    ```cpp
    Car::Car(Scene* scene, Entity entity): ScriptBase(scene, entity){
        REGISTER_ENGINE_EVENT(onFixedUpdate);
    }

    void Car::onFixedUpdate(){
        Vehicle3D vehicle(getScene(), getEntity());
        vehicle.setThrottle(Input::isKeyPressed(D_KEY_UP) - Input::isKeyPressed(D_KEY_DOWN));
        vehicle.setSteering(Input::isKeyPressed(D_KEY_RIGHT) - Input::isKeyPressed(D_KEY_LEFT));
        vehicle.setHandbrake(Input::isKeyPressed(D_KEY_SPACE));
    }
    ```

A throttle below `0` brakes while the vehicle goes forward and then reverses, so one axis is
enough to drive. The values are kept until they are changed: a rival's script sets the same ones.

### How it drives

| Property | What it changes |
| --- | --- |
| **Top Speed**, **Acceleration**, **Braking** | In m/s and m/s², whatever the vehicle weighs. The tires still have to hold them |
| **Gears** | Each one is faster and pulls less. `1` pulls the same at any speed, like an electric kart |
| **Grip** | The friction of the tires: `1.2` is a road car, `2` an arcade racer |
| **Steer Time** | How long the wheels take to turn all the way, which smooths a keyboard |
| **Body Roll** | `1` leans in the turns as a real vehicle, `0` stays level |
| **Assist** | `1` brakes, pulls and turns only as much as the tires hold, and doesn't tip over in a turn. `0` leaves it all to the driver |

With the assist at `1` the player can hold the throttle and the steering all the way and the
vehicle takes the turn as fast as its tires allow. The handbrake still makes it slide. For a
game about drifting, lower the assist to about `0.5` and give the back axle less **Grip**.

Each axle has one or two wheels and says whether it steers, is driven and is held by the handbrake.
Its suspension is set by how far the wheels travel up and down, by a **Frequency** (`1.2` Hz is
a soft car, `2.5` a sports car, `4` a kart) and by a **Damping**, and holds the vehicle at the same
height with any weight. A negative **Steer Angle** turns the back wheels the other way, as in a
forklift. A wheel that a script destroys, or moves out of the vehicle, is off its axle, and the vehicle goes on with
the others.

The weight comes from the [body](#3d-physics): the density of its shapes, or **Override Mass**. A
truck that leans too much needs a lower center of mass: turn on **Override Center** in the body.

### Ground

A wheel rolls over anything its body collides with, terrains, meshes and moving platforms
included, except a soft body. It finds its ground by itself, with the category, the mask and the
collision group of the body: `shouldCollide3D` is not asked, and a body that is a **Sensor** still stands
on its wheels. Ground lower than the middle of the wheel comes first: what is higher beside it is a wall,
which stops the body and does not lift the wheel.
A body with a **Friction** of `0.2`, the default, or more gives the tires all their grip and one with
less makes them slide: `0.02` is ice.

[getWheelGroundEntity](../reference/classes/vehicle3d.md#wheels) tells what is under each
wheel, and [getWheelSlip](../reference/classes/vehicle3d.md#wheels) how much its tire slides,
for the sound of the tires, the smoke, or the grass that holds the vehicle back:

```lua
local sliding, onGrass = 0, 0
for i = 0, self.vehicle:getNumWheels() - 1 do
    local ground = self.vehicle:getWheelGroundEntity(i)
    if ground == self.grass.entity then onGrass = onGrass + 1 end
    if self.vehicle:getWheelSlip(i) > 1.5 then sliding = sliding + 1 end
end
self.smoke.emitter = sliding > 0
self.engineSound.speed = 0.6 + self.vehicle:getRPM() / 6000

local body = Body3D(self.scene, self.entity)
body:applyForce(body.linearVelocity * (-0.1 * onGrass * body.mass))
```

A vehicle with a **Kinematic** body doesn't drive: it goes where its Transform or an animation
takes it, and its wheels roll and steer along, which suits distant traffic and cutscenes. See
[Vehicle3D](../reference/classes/vehicle3d.md) for the whole API.

## 3D ragdolls

A ragdoll puts a body on each main bone of a skinned model, joined to its parent's body by a
swing twist joint, so a character falls limp when it dies, is thrown by an explosion or keeps
its pose while hits push its limbs. Doriax builds it on Jolt Physics' ragdolls.

Right-click the model in the Structure panel and choose **Add 3D Ragdoll**, or use
**New component → 3D Ragdoll** on it. The ragdoll comes with its parts, and **Generate Parts**
in its Properties fits them again. Like the generation of Unreal's Physics Assets, this fits a
capsule around the vertices each bone moves the most; bones smaller than the size next to the
button, such as fingers and toes, join their parent's part. The scene view draws the parts, kinematic ones in amber.
Its **Mass** starts at `70` kg, a person, whatever the size of the model: lower it for a small doll.

![The capsules generated for a character's ragdoll, and the 3D Ragdoll properties](../assets/screenshots/physics-ragdoll-parts.png)

Each part can be adjusted afterwards: its bone, shape and size, and the limits of its joint. The
limits count from the pose the model shows without animation, 45 degrees each by default; tune
the knees and elbows, which bend one way only.

The **Mode** decides what the bodies do:

| Mode | The bodies | The bones |
| --- | --- | --- |
| **Kinematic** | follow the animation and push what they meet, like hit boxes | animated |
| **Dynamic** | fall limp | follow the bodies |
| **Powered** | fall, while their joints turn to the animated pose | follow the bodies |

As with Unity's kinematic rigidbodies, a character usually runs **Kinematic** and switches to
**Dynamic** when it dies, keeping the speed the animation gave its bodies:

=== "Lua"

    ```lua
    function Enemy:die(hitBone, direction)
        local ragdoll = Ragdoll3D(self.scene, self.entity)
        ragdoll.mode = Ragdoll3DMode.DYNAMIC
        ragdoll:applyImpulse(hitBone, direction * 30)
    end
    ```

=== "C++"

    ```cpp
    void Enemy::die(Entity hitBone, Vector3 direction){
        Ragdoll3D ragdoll(getScene(), getEntity());
        ragdoll.setMode(Ragdoll3DMode::DYNAMIC);
        ragdoll.applyImpulse(hitBone, direction * 30.0f);
    }
    ```

The ragdoll writes the bones after the animation, so a clip can keep playing: a **Powered**
ragdoll turns its joints to that clip's pose with motors, set by **Frequency**, **Damping** and
**Max Torque**. **Influence** blends the physics pose over the animation, like Unreal's physics
blend weight. A part marked **Kinematic** follows the animation in every mode: with the pelvis
kinematic, a powered ragdoll stays up and only its limbs react, as in Unreal's simulation of the
bodies below a bone.

A part's contacts arrive as a [Collider3D](../reference/classes/collider3d.md) on its bone, for
which `isRagdoll3D()` is true, and ray casts return the bone. A
[Character3D](../reference/classes/character3d.md) on the model, or on an entity above it,
walks through its own parts, and its inner body lets them fall. See
[Ragdoll3D](../reference/classes/ragdoll3d.md) for the whole API.

## 2D ragdolls

A **2D Ragdoll** puts a Box2D body on the bones of a 2D skeleton, joined by revolute joints
with limits, with the same **Kinematic**, **Dynamic** and **Powered** modes as the 3D one. See
[2D Skeletons](2d-skeletons.md#2d-ragdolls) and [Ragdoll2D](../reference/classes/ragdoll2d.md).

## Contacts and filtering

The physics system exposes contact subscriptions so you can react to collisions in game
logic. **2D bodies** use `beginContact2D`, `endContact2D`, hit, sensor, and `preSolve2D`
events — use begin/end for gameplay state, hit for impacts, and pre-solve when a contact
should be conditionally disabled. Shapes opt in to these: a pair reports begin/end, hit or
pre-solve events only when one of its shapes has **Contact Events**, **Enable Hit Events**
or **PreSolve Events** on, and all are off by default (see
[Body2D events](../reference/classes/body2d.md#setshapeenablehitevents-setshapecontactevents-setshapepresolveevents-setshapesensorevents)).
A 2D event whose body was destroyed or recreated before it was dispatched is dropped, so
an end event does not come for a body that no longer exists.
**3D bodies and characters** instead use `onContactAdded3D`,
`onContactPersisted3D`, and `onContactRemoved3D` (plus `onBodyActivated3D` /
`onBodyDeactivated3D` for bodies); each side is a
[Collider3D](../reference/classes/collider3d.md), a Body3D, a Character3D or a ragdoll part, and each
added/persisted callback receives a [Contact3D](../reference/classes/contact3d.md) carrying the
contact normal and points. In a [logic graph](../editor/logic-graphs.md#nodes), a contact event
can run for the script's own entity only.

Collision filters use category and mask bits: what something is and what it collides with.
Two collide only when each one's category shares a bit with the other's mask, so either side
can leave the other out. Put broad gameplay groups into category bits, such as player, enemy,
world, projectile, and trigger, and use masks to decide which groups interact. Everything starts
in category 1 with a full mask. In the editor, Body3D, 3D Character, 2D Character, Ragdoll2D,
Ragdoll3D and SoftBody3D have **Category** and **Mask** grids under **Collision**, and each Body2D shape has its
own pair at the end of its settings, one cell per bit, saved with the scene.
A change wakes the bodies around, so what rested on something that now leaves it out falls.
From code they are `setBitsFilter`, `categoryBitsFilter` and `maskBitsFilter` on
[Body3D](../reference/classes/body3d.md#categorybitsfilter-maskbitsfilter),
[Character3D](../reference/classes/character3d.md#categorybitsfilter-maskbitsfilter),
[Character2D](../reference/classes/character2d.md#categorybitsfilter-maskbitsfilter),
ragdolls, soft bodies and [2D shapes](../reference/classes/body2d.md#setbitsfilter). A 2D
character tests the same rule against each shape it meets, but no body tests it, since it is not
a body. Unlike
Godot's layers, where one mask taking the other's layer is enough, both masks must agree.

### What a 3D callback may do

3D contact events run *while Jolt is stepping*, unlike the 2D begin/end/sensor/hit events,
which Box2D queues and the engine dispatches once the step is over (`preSolve2D` and
`shouldCollide2D` are the 2D exceptions: they are filter hooks called mid-step).
They run on Jolt's worker threads, or on the main thread while few bodies are awake, but
only one callback runs at a time, so callbacks can share script state without locks.

Read bodies there — positions, velocities, contact points, ray casts — but do not change
them. Jolt's other threads are still working on the same bodies, so setting a velocity,
position or rotation, applying a force or impulse, or calling `activate()` or `deactivate()`
races with the step. The engine does not refuse these calls, so record what happened and
make the change in `onFixedUpdate`. Collision bits, a 3D character's `position` and joint
motors are the exceptions: set from a callback, they wait for the next step on their own.

The broad phase is locked for the duration too, so a body or joint cannot be **created**
from a callback: the call is refused and logged, and the next update retries it. Teardown
is queued instead of refused, so removing a `Body3DComponent` from a callback still
destroys its body, just after the step finishes.

`onContactRemoved3D` is stricter: Jolt holds both bodies there, so use its sides only to know
which entities parted. Reading a side's position or velocity trips a Jolt assertion in debug
builds.

A 3D character's own contacts are different: they arrive once the character has moved,
outside the step, so their callbacks may also create bodies and read every side. Only
`shouldCollide3D` runs while the character moves, and there it can read but not create.

`onBodyActivated3D` and `onBodyDeactivated3D` are queued instead. A body that wakes or falls
asleep in the step, or from a call outside it — `activate()`, a velocity or impulse on a
sleeping body, a joint motor, a 3D character pushing a body or standing on it, or a body
being loaded or moved — is reported once the step is over and the transforms are updated, or
once the scene has loaded, never from inside Jolt or the call. Nothing is held then, so these
callbacks can create, remove and wake bodies like any script, and an event whose body was
removed or rebuilt in between is dropped.

`preSolve2D` and `shouldCollide2D` run mid-step with the Box2D world locked, so a 2D body
can only be read there. Moving it, changing its settings, applying a force, casting a 2D
ray or reading its contacts is refused and logged. A new body or joint is retried on the
next update, shape settings apply after the step, and a removed body or joint goes when
the step finishes.

Keep callbacks to recording what happened — a flag, a score, an entity to act on — and do
the work from `onUpdate` or `onFixedUpdate`. `PhysicsSystem::isSteppingWorld2D()` and
`isSteppingWorld3D()` (`physics.steppingWorld2D` and `physics.steppingWorld3D` in Lua)
report the window for helpers called from both.

## Raycasts and ground checks

A common need for character controllers is knowing whether a body is **standing on the
ground**. A [2D Character](#2d-characters) and a [3D Character](#3d-characters) report it with
`isOnGround()`. For a body, such as a dynamic ball, you can build a reliable check two ways.

### Downward raycast (recommended)

Cast a short [Ray](../reference/classes/ray.md) straight down from the body's feet and
test it against the 3D physics world with `RayFilter::BODY_3D`. Checking `normal.y` lets
you reject steep walls so only near-horizontal surfaces count as ground.

```cpp
bool isGrounded(Body3D& body, Scene* scene, float feetOffset, float probe = 0.15f) {
    // feetOffset = distance from the center of mass down to the soles
    // (for a capsule: halfHeight + radius)
    Vector3 com = body.getCenterOfMassPosition();
    Vector3 origin = com - Vector3(0, feetOffset - 0.05f, 0); // start just above the soles
    Ray ray(origin, Vector3(0, -(probe + 0.05f), 0));         // direction also sets the length

    // Pass the body so the ray continues through it instead of stopping at a self-hit
    RayReturn result = ray.intersects(scene, RayFilter::BODY_3D, body.getEntity());

    return result.hit
        && result.normal.y > 0.7f;           // ~45 degree slope limit
}
```

Pass `onlyStatic` or category/mask bits to restrict what counts as ground, for example
`ray.intersects(scene, RayFilter::BODY_3D, true, groundCategory, groundMask, body.getEntity())`.
The same `Ray` API is available in Lua (`RayFilter.BODY_2D` or `RayFilter.BODY_3D`). The
returned [RayReturn](../reference/classes/rayreturn.md) also carries the hit `distance`,
which is handy for step snapping or coyote-time. In a
[logic graph](../editor/logic-graphs.md#nodes), the **Raycast** node casts it.

A game without a physics backend can still cast against mesh bounds with
`RayFilter::BOUNDS`. It tests each mesh's axis-aligned box rather than a collider, so it
suits picking and line-of-sight more than ground checks — see
[RayFilter](../reference/classes/ray.md#rayfilter).

### Contact normal (event-driven)

If you already subscribe to contact events, inspect the contact normal instead of
raycasting. Read [Contact3D](../reference/classes/contact3d.md)`::getWorldSpaceNormal()`
inside `onContactAdded3D` / `onContactPersisted3D`. Jolt's normal points **from body 1
toward body 2**, and Jolt — not your code — decides which body is which, so flip the sign
when your character is body 1:

```cpp
Vector3 n = contact.getWorldSpaceNormal();
Vector3 up = (colliderA.getEntity() == characterEntity) ? n * -1.0f : n;
bool grounded = up.y > 0.7f;
```

Track grounded state with a contact counter (increment on `onContactAdded3D`, decrement
on `onContactRemoved3D`) rather than a single bool, so multiple simultaneous contacts are
handled correctly.

## Joints

Doriax exposes 2D and 3D joint wrappers for constrained motion. 2D joint types are
distance, revolute, prismatic, mouse, wheel, weld, and motor joints. With **Rope**
enabled, a distance joint lets the bodies move closer but never farther apart than when
it was created. In 3D, use constraints and allowed degrees of freedom to lock or limit
movement.

A 3D **hinge** or **prismatic** joint can also drive its bodies with a motor: at a speed,
to a target angle or position, or both, with an optional force limit. Use it for doors,
lifts, cranks, and wheels. In the editor it is the **Motor** section of the joint; from code
see [Joint3D — Motors](../reference/classes/joint3d.md#motors).

A 2D **revolute**, **prismatic** or **wheel** joint has a motor too, and limits it stops at:
doors, pinball flippers, lifts, and vehicle wheels. In the editor they are the **Limits** and
**Motor** sections of the joint; from code see
[Joint2D — Limits and motor](../reference/classes/joint2d.md#limits-and-motor).

Both bodies of a joint must be in the joint's own scene.

## Physics across scenes

Every scene owns its own Box2D and Jolt worlds. Only the worker threads and temporary
memory are shared between them. When a [scene stack](scenes-and-entities.md#scene-stacks)
runs several scenes at once, for example a gameplay scene with a HUD or a world made of
chunk scenes, those worlds stay apart:

- A body in one scene never collides with a body in another scene, and never triggers
  its sensors.
- A ray cast against a `Scene*` tests only that scene's world. The returned
  `RayReturn::body` is an entity ID that only means something in that scene.
- Contact events report only the bodies of their own scene.
- A joint's `bodyA` and `bodyB` are looked up in the joint's scene. The editor accepts
  only same-scene entities in those fields.
- Only scenes on the engine are stepped. A scene removed with
  `SceneManager.removeChildScene` keeps its bodies, frozen, until it is added again.

There is no API that spans worlds. The approaches below go from simplest to most work.

### Keep interacting bodies in one scene

This is the recommended setup. Put everything that has to touch physically in one scene,
and use child scenes for the parts that don't take part in gameplay physics: HUD, menus,
lighting and sky. A gameplay scene with a UI overlay needs nothing more.

### Ray cast several scenes

Cast the same ray against each scene and keep the closest hit. Keep the scene next to
the hit, because the entity ID needs it. `distance` is a fraction of the ray's length,
so hits from different scenes compare directly.

=== "C++"

    ```cpp
    struct SceneHit {
        Scene* scene = nullptr;
        RayReturn hit = Ray::NO_HIT;
    };

    SceneHit raycastScenes(const Ray& ray, RayFilter filter) {
        SceneHit best;
        for (Scene* scene : Engine::getScenesSnapshot()) {
            RayReturn hit = ray.intersects(scene, filter);
            if (hit.hit && (!best.scene || hit.distance < best.hit.distance)) {
                best.scene = scene;
                best.hit = hit;
            }
        }
        return best;
    }
    ```

=== "Lua"

    ```lua
    -- Lua has no getScenesSnapshot: pass the IDs of the scenes to test
    local function raycastScenes(ray, filter, sceneIds)
        local bestScene, bestHit = nil, nil
        for _, id in ipairs(sceneIds) do
            local scene = SceneManager.getScenePtr(id)
            if scene then
                local hit = ray:intersects(scene, filter)
                if hit.hit and (bestHit == nil or hit.distance < bestHit.distance) then
                    bestScene, bestHit = scene, hit
                end
            end
        end
        return bestScene, bestHit
    end

    local ids = { SceneManager.getSceneId("Level"), SceneManager.getSceneId("Props") }
    local scene, hit = raycastScenes(ray, RayFilter.BODY_3D, ids)
    ```

This only works when the scenes share one coordinate space. An overlay drawn with its
own camera needs its own ray, built with that scene's `Camera::screenToRay`. To test a
single known body, `ray.intersects(body)` works for a body of any scene.

### Collide across scenes with a proxy body

To make a body in scene A push bodies in scene B, give scene B a **kinematic** stand-in
with the same shape, and move it to follow the real body.

Move the proxy from `onFixedUpdate`, which runs once per fixed step before any scene's
world steps. Set its velocity toward the target rather than its position. Setting the
position teleports it, so it won't push other bodies properly.

=== "C++"

    ```cpp
    // player: Body3D in scene A, proxy: kinematic Body3D in scene B
    Vector3 toTarget = player.getPosition() - proxy.getPosition();
    proxy.setLinearVelocity(toTarget * (1.0f / Engine::getUpdateTime()));
    ```

=== "Lua"

    ```lua
    local toTarget = self.player.position - self.proxy.position
    self.proxy.linearVelocity = toTarget * (1 / Engine.updateTime)
    ```

This works one way only: the proxy pushes bodies in B, but nothing in B pushes the real
body back. To get a response, handle the proxy's contacts in scene B
(`onContactAdded3D`) and apply impulses to the real body in scene A yourself. If you
need full two-way physics, put both bodies in the same scene.

### Move a body to another scene

Doriax has no transfer API. Recreate the entity in the target scene instead:

1. Read the position, rotation, `linearVelocity` and `angularVelocity` of the old body.
2. Create the entity in the target scene, or instance a bundle there, and set those
   values on its new body.
3. Destroy the old entity.

Don't do this inside a contact callback, while `isSteppingWorld3D()` is `true` (see
[What a 3D callback may do](#what-a-3d-callback-may-do)). Note what needs to move in the
callback, then move it in `onUpdate` or `onFixedUpdate`.

The new entity has a new ID, so update anything that refers to it. Contacts, sleep state
and joints don't carry over.

## Practical guidance

- Prefer primitive collision shapes for dynamic entities.
- Use a [2D Character](#2d-characters) or a [3D Character](#3d-characters), not a dynamic body, for walking players and NPCs.
- Give the [2D wind](#2d-wind) light bodies, and tune it with shape density before the wind speed.
- Keep visual meshes and collision meshes separate.
- Use sensors for triggers, pickups, and detection volumes.
- Use fixed update logic for physics-driven gameplay.
- Tune gravity and meter scale before authoring a large scene.

## Next steps

Bring everything together and ship your game in [Export Window](../editor/export.md).
