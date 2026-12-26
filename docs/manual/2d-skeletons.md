---
description: 2D skeletons in Doriax — bones, inverse kinematics, 2D ragdolls and polygons skinned to bones.
---

# 2D Skeletons

A 2D skeleton moves a character by its bones instead of by a frame of animation for every
pose. The same bones are animated by tracks, reach for a target with inverse kinematics, fall
as a ragdoll and bend a polygon drawn over them, as with Godot's `Skeleton2D` or Unity's 2D
Animation package.

![An arm of two bones with its ragdoll parts and a polygon skinned to it](../assets/screenshots/2d-skeleton-arm.png)

## Bones

A bone is any entity with a **2D Bone** component (`Bone2DComponent`), parented to another:
there is no skeleton asset, the hierarchy is the skeleton. A bone points along its local **+X**
for its **Length**, and the next bone of a chain usually starts at its end.

In the Structure panel's Add menu choose **2D → 2D Bone**. A bone created under another starts at that
one's end, so adding bones one under the other draws a chain, named **Bone**, **Bone 2** and so
on. Put the first bone under a plain entity, the root that ragdolls and skins refer to, and keep
every bone's name its own: parts and skins find bones by name. The editor numbers a new or
duplicated bone, the bones of a duplicated chain included, so no two bones of one rig share a
name, while two rigs can both have a **Bone**. A rig hung on a bone of another one, such as a
weapon with its own ragdoll or skin, or a bundle instance, keeps its own bone names when it is
duplicated. A bone renamed by hand to a taken name is kept as
typed; **Generate Parts** and **Bind Bones** warn about a name used twice and take only the first
bone with it.

The scene view draws each bone as a kite from its joint to its end while its skeleton is
selected, the entity the chain hangs from or anything under it, a polygon skinned to it or the
target of one of its IKs, or with **Show all bones** in the
[viewport settings](../editor/scene-view.md#viewport-settings), as a model's bones are, and a
click on a bone selects it, even with a sprite over it. Bones are posed like any entity, by
their rotation, and animated with [rotate tracks](animation.md) in the Animation window;
sprites parented to bones make a cutout character with nothing else.

### The rest pose

Every bone keeps a **rest pose**, the position, rotation and scale it has when the skeleton is
not posed. Skinned polygons bend by how far each bone is from it, and ragdoll joints measure
their limits from it. A bone without one takes the pose it has when the scene starts running,
before any animation moves it, and **Bind Bones** gives one to the bones it binds, so a skin
bends in the editor as soon as it is bound. The 2D Bone properties say when a bone has none
yet. After reshaping a skeleton, select its bones and press **Set Rest Pose**; **Reset to Rest
Pose** puts them back. Both act on the selected bones and the ones under them.

=== "Lua"

    ```lua
    local bone = Bone2D(self.scene, self.forearm)
    bone.length = 80
    bone:setRest()          -- the current pose becomes the rest pose
    local hand = bone:getWorldTip()
    ```

=== "C++"

    ```cpp
    Bone2D bone(getScene(), forearm);
    bone.setLength(80.0f);
    bone.setRest();
    Vector3 hand = bone.getWorldTip();
    ```

## Inverse kinematics

A **2D IK** component (`IK2DComponent`) on the **last** bone of a chain turns it and its
parents so the end of that bone reaches a **Target** entity. Move the target and the limb
follows: a foot stays planted on a slope, a hand reaches for a ledge, a fist lands where the
opponent's head is.

| Property | Use |
| --- | --- |
| **Target** | The entity the end of the bone reaches for |
| **Chain Length** | Bones turned, this one counted. `2`, an arm or a leg, is solved exactly |
| **Flip** | Bends the elbow or knee the other way (chains of two) |
| **Iterations** | Passes over a chain that is not two bones, solved by cyclic coordinate descent |
| **Weight** | `1` reaches the target, `0` gives the pose back to the animation |

IK runs while the scene runs, after the animation and
[onPostAnimation](animation.md#posing-bones-over-the-clips), where a script places targets from
the clip's pose, so a clip keeps playing underneath and **Weight** blends between the two. Each frame it starts from the pose under it, the animated one
or one a script set, so a weight below `1` holds where it is, **Weight** `0` gives that pose back
and so does removing the component. A stopped scene keeps the pose you gave the bones, as it
does with animations and ragdolls; selecting the target shows the skeleton it moves. The chain is
bones only, never the entity they hang from, so a longer **Chain Length** stops at the top bone.
A target out of reach straightens the chain towards it, and a character mirrored with a negative
scale keeps bending the same way.

=== "Lua"

    ```lua
    local ik = IK2D(self.scene, self.leftForearm)
    ik.target = self.fistTarget
    ik.weight = 1
    ```

=== "C++"

    ```cpp
    IK2D ik(getScene(), leftForearm);
    ik.setTarget(fistTarget);
    ik.setWeight(1.0f);
    ```

## 2D ragdolls

A **2D Ragdoll** (`Ragdoll2DComponent`) on the root entity puts a Box2D body on its bones,
each joined to the part of the nearest bone above it by a revolute joint with limits. It works
like the [3D ragdoll](physics.md#3d-ragdolls), with the same three modes:

| Mode | The bodies | The bones |
| --- | --- | --- |
| **Kinematic** | follow the animation and push what they meet | animated |
| **Dynamic** | fall limp | follow the bodies |
| **Powered** | fall, while their joints spring to the animated pose | follow the bodies |

Add it with **New component → 2D Ragdoll**: it comes with a capsule along every named bone
under the entity, and **Generate Parts** fits them again, leaving out bones shorter than the
size next to the button. Each part can then be changed: its bone, its shape (capsule, box or
circle, in the bone's frame) and the **Lower Angle** and **Upper Angle** its joint allows, in
degrees from the rest pose. Elbows and knees bend one way only, so give them a limit of `0` on
one side. The scene view draws the parts of a selected ragdoll, and of every ragdoll with
**Show all bodies**.

A character usually runs **Kinematic** and switches to **Dynamic** when it is knocked out,
keeping the speed the animation gave its bodies, with a push where it was hit:

=== "Lua"

    ```lua
    function Fighter:knockOut(hitBone, direction)
        local ragdoll = Ragdoll2D(self.scene, self.entity)
        ragdoll.mode = Ragdoll2DMode.DYNAMIC
        ragdoll:applyImpulse(hitBone, direction * 20)
    end
    ```

=== "C++"

    ```cpp
    void Fighter::knockOut(Entity hitBone, Vector2 direction){
        Ragdoll2D ragdoll(getScene(), getEntity());
        ragdoll.setMode(Ragdoll2DMode::DYNAMIC);
        ragdoll.applyImpulse(hitBone, direction * 20.0f);
    }
    ```

In **Powered** mode the joints spring to the pose the animation asks for, set by **Motor
Frequency** and **Motor Damping**, so a hit character staggers and recovers. The pose is the last
one the animation gave, also after a fall in **Dynamic**, and bones between two parts count in
it. A part marked **Kinematic** follows the animation in every mode: with the pelvis kinematic,
a powered ragdoll stays up and only its limbs react. Under a part that falls, a kinematic part
holds where the animation puts it, so a hand on a ledge stays and the body hangs from it.
A part switched to kinematic while the ragdoll falls holds where it is until the animation moves
it. The parts stay on their joints: one that a hard hit or a fast kinematic part leaves behind is
put back on its joint after the step, past anything in the way, so a character swung around by an
arm does not come apart. Two kinematic parts further apart than the bones between them reach
still leave a joint open. **Friction** under Joints is the torque the joints resist turning
with, which keeps a limp ragdoll from flopping.

The parts of one ragdoll never collide with each other, and collide with the rest of the world
by the **Category** and **Mask** of the component. They raise no contact or
sensor events. To find what a strike hit, cast a 2D ray with the 2D body filter, which returns
the bone of the part it meets, or put a kinematic [2D body](physics.md#2d-physics) with sensor
shapes on an entity under the bone: it follows the bone and reports its contacts.

Parts can be changed while the scene runs: the ragdoll is built again from them on the next
step, as it is when one of its bones is destroyed. A whole-ragdoll `applyImpulse` is the impulse given, shared by the parts by their mass, so
the body moves as one. Pushes given in **Kinematic** mode wait for a mode that simulates, the
latest 64 of them.

## Skinned polygons

A **2D Skin** (`Skin2DComponent`) on a [mesh polygon](2d-graphics.md#polygons) bends it with
the bones: every point of the polygon follows the bones by a weight, so the texture over an arm
folds at the elbow instead of breaking in two sprites.

1. Add a mesh polygon over the bones and give it its texture. Keep it **outside** the bones,
   under the root entity for example, not as a child of a bone.
2. Add **New component → 2D Skin** and set **Skeleton** to the root entity of the bones. The
   skeleton can also be the top bone of a chain: its own turn then bends the polygon too.
3. A new polygon is a single quad, with nothing to bend. Set the columns and rows and press
   **Make Grid** to replace its points with a grid over its bounds.
4. Press **Bind Bones**: each point is weighed by the bones nearest to it in their rest pose.
   Bones with no rest pose yet take the one they have.
5. Pose a bone to see the result, and correct it with **Paint Weights**: choose a bone, then
   drag over the points in the scene view to give it more of them, or hold **Shift** to take
   them away. The points are coloured from blue, not moved by the bone, to red.

A point follows up to four bones, and a skin can use up to 95 of them. The weights are bound to
the polygon's points, so after changing the points, as **Make Grid** does, bind the bones again.

## From the MCP server

`create_entity` makes bones with type `bone_2d`, `generate_ragdoll_parts` fits a 2D ragdoll on
an entity with bones under it, and `bind_skin_2d` binds a mesh polygon to its bones, with a
grid first when `grid_columns` and `grid_rows` are given. A bind is one undo step and changes
nothing when it fails. See [MCP Server](../editor/mcp-server.md).

## Next steps

- [Animation](animation.md) for the tracks that move bones
- [Physics](physics.md) for bodies, joints and the 3D ragdoll
- [Bone2D](../reference/classes/bone2d.md), [IK2D](../reference/classes/ik2d.md) and
  [Ragdoll2D](../reference/classes/ragdoll2d.md) for the whole API
