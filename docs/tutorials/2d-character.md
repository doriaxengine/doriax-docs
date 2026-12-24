---
description: Walk a 2D character over a gap, a moving platform and a rope bridge, with crates the wind blows, using the 2D Character component and Box2D wind.
---

# 2D Character

This tutorial builds a small platformer level with the **2D Character** component and the
scene's 2D wind. The character jumps over a gap, rides a moving platform across a wider one and
crosses a rope bridge of physics planks, where two crates are blown by the wind. It needs no
images: a sprite without a texture draws as a rectangle of its color.

## What you will build

By the end of this tutorial you will have:

- A 2D level of static blocks, a kinematic moving platform and a bridge of dynamic planks
- A character with a 2D Character component and a sprite that moves with it
- Two crates that the scene's wind pushes along the bridge
- Lua scripts for the player, the platform and the bridge, and a camera that follows

It assumes you have done [First 2D Scene](first-2d-scene.md).

## 1. Create the project

1. Choose **File → New Project**, then **Scene → New Scene → 2D Scene**.
2. Choose **File → Save All**. Save the project in an empty directory and name the scene
   `Level`.
3. In **Project → Project Settings → Canvas**, keep the canvas at `1280 × 720`.

The level is 3200 points long, and the 2D physics world works at 64 points per meter, so a
block 64 points high is one meter.

## 2. Build the level

Each block is a sprite with a static body:

1. Choose **+ → Create entity → 2D → Sprite** and rename it.
2. Set its **Position**, then its **Width** and **Height** under Sprite. Its **Pivot** stays
   on **Bottom Left**, so the position is the block's bottom-left corner. Pick a color with
   **Base Color**, in the **Material** of Submesh 0 under Mesh.
3. Click **New component → 2D Physics Body**, keep the shape type on **Polygon** and click
   **Add Shape**. The box takes the size the sprite has at that moment, so set the size first.
   The body stays **Static**.

| Name | Position | Width × Height |
| --- | --- | --- |
| Wall Left | `-40, 0` | `40 × 720` |
| Start | `0, 0` | `640 × 160` |
| Island | `840, 0` | `360 × 160` |
| Post A | `1880, 0` | `120 × 160` |
| Post B | `2480, 0` | `120 × 160` |
| Goal | `2600, 0` | `600 × 160` |
| Wall Right | `3200, 0` | `40 × 720` |

The ground is 160 points high everywhere. Between **Start** and **Island** is a gap of 200
points, a jump. Between **Island** and **Post A** is one of 680 points, which the platform
crosses. The bridge will hang between the two posts.

Then the moving platform, a **Platform** sprite at `1204, 128`, `192 × 32`, with its body's
**Body Type** set to **Kinematic**. Its top is level with the island.

Last, two crates: **Crate** at `2140, 200` and **Crate 2** at `2320, 200`, both `48 × 48`.
Give each a body with **Body Type** **Dynamic**, set the shape's **Density** to `2`, and turn
on **Affected by Wind** under **Wind**. They start above the bridge and fall on it.

## 3. Add the character

1. Choose **+ → Create entity → Physics → Character 2D**, rename it `Player` and put it at
   `120, 160`, on the start block.
2. The defaults suit this level: a capsule 64 points high with a radius of 16, drawn in green in
   the scene view, standing on the entity origin.
3. Right-click `Player` and choose **Create child → 2D → Sprite**. Name it `Body`, set its
   size to `32 × 64`, its **Pivot** to **Bottom Center** and its position to `0, 0`. It now
   covers the capsule and moves with it.

The character needs no 2D Physics Body, and cannot have one: the component moves the entity
and finds the ground itself. A sprite on a child entity can be flipped with a negative scale to
face the other way, which the character's own entity cannot be: the capsule needs the same
positive scale on X and Y. Turning the character's entity only turns what it draws, because the
capsule always stands up against gravity.

## 4. Add a camera

Choose **+ → Create entity → Camera**. The first camera becomes the scene's main camera, and
the player script slides it along with the player.

## 5. Write the scripts

### The player

1. Select `Player`, click **New Script**, choose **Lua Script** and name it `Player`.
2. Replace its contents with:

    ```lua
    local Player = {
        properties = {
            { name = "speed", displayName = "Speed", type = "float", default = 240.0 },
            { name = "jumpSpeed", displayName = "Jump Speed", type = "float", default = 460.0 },
            { name = "camera", displayName = "Camera", type = "Camera" }
        }
    }

    function Player:init()
        RegisterEngineEvent(self, "onUpdate")

        self.object = Object(self.scene, self.entity)
        self.character = Character2D(self.scene, self.entity)
        self.start = self.character.position
    end

    function Player:onUpdate()
        local direction = 0
        if Input.isKeyPressed(Input.KEY_LEFT) or Input.isKeyPressed(Input.KEY_A) then direction = direction - 1 end
        if Input.isKeyPressed(Input.KEY_RIGHT) or Input.isKeyPressed(Input.KEY_D) then direction = direction + 1 end

        -- walks along the ground; gravity, slopes and platforms are the component's job
        self.character.moveVelocity = Vector2(direction * self.speed, 0)

        if self.character:isOnGround() and Input.isKeyPressed(Input.KEY_SPACE) then
            self.character:jump(self.jumpSpeed)
        end

        -- fell into a gap
        if self.character.position.y < -400 then
            self.character.position = self.start
            self.character.linearVelocity = Vector2(0, 0)
        end

        -- the transform is drawn smoothly between physics steps, so the camera follows it
        if self.camera then
            local x = self.object:getWorldPosition().x - Engine.canvasWidth / 2
            self.camera.position = Vector3(x, 0, self.camera.position.z)
        end
    end

    return Player
    ```

3. Save it, then drag the camera from the Structure panel onto the script's **Camera** field.

`moveVelocity` is in points per second and kept until changed, so the script sets it every
frame from the keys. `isOnGround()` is only true on ground the character can walk on, and a
jump asked for anywhere else is dropped. A 2D camera's position is the bottom-left corner of
what it shows, so the script puts the player in the middle of the view.

### The platform

Give **Platform** a Lua script named `Platform`:

```lua
local Platform = {
    properties = {
        { name = "distance", displayName = "Distance", type = "float", default = 476.0 },
        { name = "speed", displayName = "Speed", type = "float", default = 120.0 }
    }
}

function Platform:init()
    RegisterEngineEvent(self, "onFixedUpdate")

    self.body = Body2D(self.scene, self.entity)
    self.startX = Object(self.scene, self.entity).position.x
    self.direction = 1
end

function Platform:onFixedUpdate()
    local x = self.body.position.x
    if x >= self.startX + self.distance then
        self.direction = -1
    elseif x <= self.startX then
        self.direction = 1
    end
    -- a kinematic body moves at its velocity, and carries what stands on it
    self.body.linearVelocity = Vector2(self.direction * self.speed, 0)
end

return Platform
```

It shuttles 476 points to the right and back, from the end of the island to a few points short
of **Post A**. A character standing on it is carried along.

### The bridge

The bridge is eight planks, each hanging from the one before it by a revolute joint, so a script
builds it. Create an **Empty object** (**+ → Create entity → Empty object**) named `Bridge` at
`2000, 160`, the top right corner of **Post A**, and give it a Lua script named `Bridge`:

```lua
local Bridge = {
    properties = {
        { name = "left", displayName = "Left Post", type = "Object" },
        { name = "right", displayName = "Right Post", type = "Object" },
        { name = "planks", displayName = "Planks", type = "int", default = 8 },
        { name = "length", displayName = "Length", type = "float", default = 480.0 }
    }
}

function Bridge:init()
    local origin = Object(self.scene, self.entity).position
    local width = self.length / self.planks
    local previous = self.left.entity

    -- what a script makes lasts as long as its handle, so the bridge keeps them
    self.parts = {}

    for i = 0, self.planks - 1 do
        local x = origin.x + i * width

        local plank = Sprite(self.scene)
        plank:setSize(width - 4, 16)
        plank.color = Vector4(0.6, 0.4, 0.22, 1)
        plank.position = Vector3(x + 2, origin.y - 16, 0)

        local body = plank:getBody2D()
        body:createBoxShape(width - 4, 16)
        body:setShapeDensity(0, 4)
        body.type = BodyType.DYNAMIC
        body.affectedByWind = true
        body:load()

        -- each plank hangs from the one before it, the first one from the left post
        local joint = Joint2D(self.scene)
        joint:setRevoluteJoint(previous, plank.entity, Vector2(x, origin.y - 8))

        table.insert(self.parts, plank)
        table.insert(self.parts, joint)
        previous = plank.entity
    end

    local joint = Joint2D(self.scene)
    joint:setRevoluteJoint(previous, self.right.entity, Vector2(origin.x + self.length, origin.y - 8))
    table.insert(self.parts, joint)
end

return Bridge
```

Save it, then drag **Post A** onto **Left Post** and **Post B** onto **Right Post**.

The planks span the 480 points between the posts, with a gap of 4 points between them, and
sag under their own weight once the game starts. A `Sprite(self.scene)` made by a script lives
as long as its handle, which is why the script keeps the planks and joints in `self.parts`.

## 6. Turn on the wind

Select the scene in the Properties window, with no entity selected. In its **Physics** section,
turn on **Wind Enabled** and set **Wind Velocity** to `256, 0`: air blowing to the right at
256 points per second, 4 m/s.

The wind blows on the crates, which have **Affected by Wind**, and on the planks, which the
bridge script marks the same way. It never moves the character. A crate starts to slide once the
wind beats its friction on the planks, which is why the crates are light. At a density of `2`,
a crate of 48 points weighs 1.1 kg, and 4 m/s of wind pushes it with 7.35 N while friction holds
it with about 6.6 N.

## 7. Play

Press **Play**, click the scene view, and walk with the arrow keys or **A** and **D**, jumping
with **Space**:

- Jump over the first gap. A jump speed of `460` rises about 165 points.
- Walk onto the platform at the end of the island and stand still: it carries the character
  across. Jump while it moves and you hold no key: the character goes straight up and the
  platform moves on under it, because the default **Air Control** of 1 steers only by your input
  in the air. With **Air Control** `0`, in the table below, the jump keeps the platform's speed.
- Walk onto the bridge. The planks hang in a curve under their own weight, and the character's
  steps do not push them down, because a 2D character does not weigh on bodies.
- Walk into a crate: it stops the character, which cannot push it. Jump onto it, or over it.
- Fall into a gap, and the character starts again on the first block.

Then stop and try other values:

| Change | What happens |
| --- | --- |
| **Air Control** `0` on Player | A jump keeps the direction and speed it started with, a moving platform's included |
| **Gravity Factor** `0.5` on Player | Jumps go twice as high and fall slower |
| **Wind Velocity** `-256, 0` | The crates blow to the left, back toward **Post A** |
| **Density** `10` on a crate's shape | Friction holds it, and the wind no longer slides it |
| **Wind Enabled** off | The crates stay where they land |

Press **Stop** when done.

## 8. Next steps

- Blow gusts by changing `scene.wind2DVelocity` from a script, or an updraft that only some
  bodies feel with `applyWind` — see [Physics — 2D wind](../manual/physics.md#2d-wind).
- Crouch with `setShape`, which refuses to stand up under a low ceiling — see
  [Character2D](../reference/classes/character2d.md#setshape).
- Let a ghost walk through the crates with collision bits — see
  [categoryBitsFilter / maskBitsFilter](../reference/classes/character2d.md#categorybitsfilter-maskbitsfilter).
- Read [Physics — 2D characters](../manual/physics.md#2d-characters) for more.
