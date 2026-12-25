---
description: EntityRegistry API reference — ECS entity and component API (C++ and Lua).
---

# EntityRegistry

Base of [Scene](scene.md). Entity/component CRUD and hierarchy.

## Methods

| Name | Description |
| --- | --- |
| `createEntity` / `createUserEntity` / `createSystemEntity` | Allocate ids |
| `destroyEntity` | Remove entity and components. The events of its scripts end and its children move up to its parent |
| [`destroyEntities`](#destroyentities) | Remove several entities in one pass |
| `addEntityChild` | Parent/child link |
| `setEntityName` / `getEntityName` | Debug/editor names |
| `findEntity` | Look up an existing entity by name |
| `findScript` | The script of an entity, by class or Lua name |
| `findComponent` / `addComponent` / `removeComponent` | ECS data access |
| `getEntityList` | All entity ids |

User entities start at id 1001; system entities use 1–1000, then ids from 0xFF000000 when those are taken.

## Method details

### destroyEntities

* void **destroyEntities**(std::vector&lt;Entity&gt; entities)

Destroys the listed entities in order, with the same result as calling `destroyEntity` on
each: an entity is gone, components and all, before the removal callbacks of the next one
run. Component storage is compacted once at the end instead of once per entity, which is
much faster when many entities go at the same time (a wave of enemies, a whole branch).

Entities that no longer exist and repeated ids are skipped, and so is any entity created
during the call: when a callback destroys a listed entity and a new one gets its id, the new
entity stays. The list is copied first, so a callback may change or free the vector that was
passed.

In Lua it takes a sequence: other keys of the table, such as the `n` of `table.pack`, are
ignored, and an item that is not an entity id raises an error before anything is destroyed.

=== "Lua"
    ```lua
    self.scene:destroyEntities({bullet, spark, trail})
    ```

=== "C++"
    ```cpp
    scene->destroyEntities({bullet, spark, trail});
    ```

[`BundleManager.destroyBundle`](bundlemanager.md#destroybundle) already removes a bundle
instance this way.

### findEntity

* Entity **findEntity**(const std::string& name) const
* Entity **findEntity**(const std::string& name, Entity parent) const

Returns the first entity whose name (as shown in the editor Structure panel) matches
`name`, or `NULL_ENTITY` when there is no match. The two-argument form restricts the
search to descendants of `parent`, so you can resolve a named child without relying on
globally unique names.

Use it to reference an entity that already exists in the scene — for example a child
model you want to animate — and then wrap it with the matching object handle:

```lua
local modelEntity = self.scene:findEntity("model", self.entity)
if modelEntity ~= NULL_ENTITY then
    local model = Model(self.scene, modelEntity)   -- wraps; does not create
    model:getAnimation(0):start()
end
```

!!! tip "Wrap, don't recreate"
    Pass the found entity to the **two-argument** handle constructor
    (`Model(scene, entity)`). The one-argument form (`Model(scene)`) creates a brand-new
    entity instead of referencing the existing one. See
    [Referencing other entities](../../manual/creating-scripts.md#referencing-other-entities).

Without a parent the name lookup is linear over the entity list; with one it reads only that
parent's branch. Cache the result in `init()` rather than calling it every frame.

---

### findScript

* T\* **findScript**&lt;T&gt;(Entity entity) const
* *Lua:* `scene:findScript(entity, name)`

Returns the script attached to `entity`: in C++ the instance of the script class `T`, in Lua
the table of the Lua script `name` (its file name without `.lua`). It returns `nullptr` in C++
and `nil` in Lua when the entity has no such script.

Use it for entities you only learn about at runtime, such as the other side of a contact, a
ray hit, a spawned bundle or a [findEntity](#findentity) result. For a link known in the
editor, an [entity reference property](../../manual/script-properties.md) does the same
without a lookup.

=== "C++"

    ```cpp
    void Player::onContactAdded(Collider3D colliderA, Collider3D colliderB, Contact3D contact){
        if (colliderA.getEntity() != entity && colliderB.getEntity() != entity) return;
        Collider3D other = (colliderA.getEntity() == entity) ? colliderB : colliderA;
        if (Coin* coin = scene->findScript<Coin>(other.getEntity())){
            coin->collect();
        }
    }
    ```

=== "Lua"

    ```lua
    function Player:onContactAdded(colliderA, colliderB, contact)
        if colliderA.entity ~= self.entity and colliderB.entity ~= self.entity then return end
        local other = colliderA.entity == self.entity and colliderB or colliderA
        local coin = self.scene:findScript(other.entity, "Coin")
        if coin then
            coin:collect()
        end
    end
    ```

The C++ form finds C++ scripts of exactly class `T`, not of a class derived from it. The Lua
form finds Lua scripts only. A [logic graph](../../editor/logic-graphs.md#lua-or-c) built as C++ is a
C++ script: `findScript<ClassName>` finds it, the Lua form does not.

C++ scripts are created one after another, so a constructor only finds the scripts created
before it: call `findScript` from an event such as `onSceneLoaded` or `onUpdate`. Lua scripts
all exist before any `init()` runs, so `init()` can use it.
