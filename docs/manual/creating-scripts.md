---
description: Create Lua and C++ scripts in Doriax, attach them to entities, and understand script lifecycle.
---

# Creating Scripts

Scripts attach behavior to entities through `ScriptComponent`. A script does not own
the entity. It receives the entity ID and scene pointer, then reads or changes the
components attached to that entity.

This page covers the full workflow from the Doriax editor through runtime initialization,
export, and cleanup.

## Mental model

```
Entity
  └── ScriptComponent
        └── scripts[]: ScriptEntry
              ├── type        (SUBCLASS | SCRIPT_CLASS | SCRIPT_LUA)
              ├── path        (.lua or .cpp)
              ├── headerPath  (.h for C++; empty for Lua)
              ├── className   (C++ class or Lua module name)
              ├── enabled
              ├── properties[] (inspector values)
              └── instance    (C++ pointer or Lua registry ref)
```

One `ScriptComponent` holds **multiple** script entries. Each entry is independent and
can be enabled or disabled separately.

## Create a script in the editor

There are two ways to attach a script to an entity. Use **New Script** when you want
the editor to generate the files for you; use **Add Script** when the files already
exist and you only need a new entry pointing at them.

### Flow A — New Script (generates the files)

1. Select an entity in the **Structure** panel.
2. Click **New Script** at the top of the **Properties** window (next to
   **New component**).
3. Choose **C++ Subclass**, **C++ Script Class**, **Lua Script** or **Logic Graph**.
4. Enter a class/module name and confirm.

The editor then does everything in one undoable step:

- writes template files into your project (header + source for C++, a single `.lua`
  module for Lua, a `.logic` [logic graph](../editor/logic-graphs.md) that opens in the
  graph window) with example properties and event registration already in place,
- adds a `ScriptComponent` to the entity if it does not have one,
- appends an enabled script entry linked to the new files.

![The Create Script dialog](../assets/screenshots/script-create-dialog.png)

The same dialog's **Attach existing** option links a script that already exists: browse
to the `.lua` file, the `.logic` graph (or the C++ header and source) and click
**Attach**. The files are not changed.

### Flow B — Add Script (links existing files)

1. Select the entity and add `ScriptComponent` through **New component** (skip if it
   already has one).
2. In the **ScriptComponent** section, click **Add Script** and choose **Lua Script** or
   **C++ Script**. This creates an *empty* script entry — no files are written.
   **Logic Graph** asks for a `.logic` file at once and adds an entry that runs it, as
   does a [plugin's script type](editor-extensions.md#script-types), such as
   **TypeScript Script (.ts)**, for its files.
3. Click the pencil button on the new entry to open **Edit Script Details** and set the
   class name, then pick the **Header File** and **Source File** (or the `.lua` file, a
   `.logic` graph or a plugin's script, for Lua scripts) from your project.

Use this flow to reuse one script across many entities, or to wire up files you wrote
outside the editor.

### Managing script entries

Each entry in the ScriptComponent section has its own controls:

| Control | Action |
| --- | --- |
| Checkbox | Enable or disable the entry without removing it |
| Pencil button | Open **Edit Script Details** (class name, header, source); the **×** buttons clear a linked file |
| File buttons | Open the header or source in the integrated Code Editor |
| Right-click the entry header | **Move Up**, **Move Down**, or **Remove** the entry |

Entries run in list order, so use Move Up/Down when one script must initialize before
another. All edits are undoable.

## Script types

| Type | Enum value | Generated base | Best use |
| --- | --- | --- | --- |
| Lua Script | `SCRIPT_LUA` | Lua table module | Fast iteration, UI glue, triggers, controllers |
| Logic Graph | `SCRIPT_LUA` | A [logic graph](../editor/logic-graphs.md), run as the Lua script or the C++ class the editor writes from it | Behavior built from nodes, without writing code |
| C++ Subclass | `SUBCLASS` | The wrapper class matching the entity (`Mesh`, `Camera`, `Terrain`, `Button`, …) | Behavior that calls wrapper methods like `getPosition()` |
| C++ Script Class | `SCRIPT_CLASS` | `ScriptBase` | Logic that accesses scene/entity explicitly without a wrapper |

### How the editor picks a C++ subclass base

The editor inspects the selected entity's components and picks the **most specific**
wrapper class for it — the same class it uses when you drag that entity into a header as
an [entity reference property](script-properties.md#insert-entity-references-by-drag-and-drop).
A few examples:

| Entity has | Default base class |
| --- | --- |
| `TerrainComponent` | `Terrain` |
| `ModelComponent` | `Model` |
| `WaterComponent` | `Water` |
| `MeshComponent` (and none of the above) | `Mesh` |
| `ButtonComponent` | `Button` |
| `CameraComponent` | `Camera` |
| `Body3DComponent` | `Body3D` |
| `Transform` (and no recognized component) | `Object` |
| None of the above | `EntityHandle` |

!!! note "Not every base has a transform"
    Wrappers such as `Body3D`, `Sound`, and the action classes derive from `EntityHandle`
    rather than `Object`, so they have no `getPosition()` / `setPosition()` and the
    generated skeleton leaves the movement example out.

### C++ Subclass vs. C++ Script Class

This is the most common source of confusion, so it's worth stating plainly. Both are C++
classes attached through a `ScriptComponent`. The **only** difference is what they inherit
from — and that changes how you reach the entity.

**C++ Subclass — the script *is* the object.**

The class inherits from the object wrapper that matches the entity (the table above shows
which one the editor picks). The script instance therefore *is* a `Camera`, `Mesh`,
`Object`, etc. for that entity, so you call wrapper methods directly on `this` — no wrapper
to construct:

```cpp
// Subclass generated on a Camera entity
class FreeLook : public doriax::Camera {
    void onUpdate() {
        setPosition(getPosition() + offset);   // Object method, called on this
        setView(target);                        // Camera-specific method, called on this
    }
};
```

Yes — exactly as you'd expect: a subclass created on a **Camera** entity inherits from
`Camera`, and you get the `Camera` API for free. The wrapper hierarchy is:

```
EntityHandle  →  Object  →  Camera
                         →  Light
                         →  Mesh   →  Shape   →  Mirror
                                   →  Terrain
                         →  Water
              →  Body3D
```

So a `Camera` subclass also has every `Object` method (`getPosition`, `setRotation`, …)
and every `EntityHandle` method (`getComponent`, `addComponent`, `getName`, …). An
`Object` subclass has Object + EntityHandle methods; a bare `EntityHandle` subclass (an
entity with no `Transform`) has only the component-access methods.

**C++ Script Class — the script *references* the object.**

The class inherits from `ScriptBase`, which holds nothing but `getScene()` and
`getEntity()`. It implies no object type at all. To touch the entity you construct a
wrapper yourself:

```cpp
class ScoreTracker : public doriax::ScriptBase {
    void onUpdate() {
        Object self(getScene(), getEntity());   // wrap the entity explicitly
        self.setPosition(...);
    }
};
```

| | C++ Subclass | C++ Script Class |
| --- | --- | --- |
| Base class | Closest wrapper (`Camera` / `Terrain` / `Mesh` / `Object` / `EntityHandle`) | `ScriptBase` |
| Reaching the entity | Call methods on `this` directly | Construct a wrapper from `getScene()` / `getEntity()` |
| Implies an object type | Yes — matches the entity | No |
| Best when | The script's job *is* this entity | The script coordinates other entities or holds non-entity logic |

Neither is more powerful: a Script Class can do everything a Subclass can by constructing
wrappers, and a Subclass can still reach other entities the same way. It is a design choice
about ergonomics and intent — pick the base that matches what the script is *about*.

### When to use each type

- **Lua** — Prototyping, gameplay that changes often, designers tuning values in the
  Properties, UI event handlers.
- **C++ Subclass** — Movement, animation control, or physics on the entity the script
  lives on. You get `setPosition()`, `getBody2D()`, camera/mesh/light methods, etc.
  directly on `this`.
- **C++ Script Class** — Managers, score trackers, spawners, or logic that touches many
  entities through `getScene()` and `getEntity()`.

!!! tip "Which should a player controller use?"
    A player controller almost always drives its **own** entity — reading input and moving
    its transform — so a **C++ Subclass** is the natural fit. The editor bases it on
    `Object` (or `Mesh` / `Camera` if the player entity has those components), so
    `getPosition()`/`setPosition()` and the physics wrappers are available on `this` with
    no boilerplate. Reach for a **C++ Script Class** only when the controller is really a
    coordinator that mostly manipulates *other* entities.

## Lua script format

A Lua script file **must return a table**. The table is the script prototype; Doriax
creates a per-entity instance at runtime.

### Minimal template

```lua
---@class PlayerController: LuaScript
local PlayerController = {
    properties = {
        { name = "speed", displayName = "Speed", type = "float", default = 5.0 }
    }
}

function PlayerController:init()
    RegisterEngineEvent(self, "onUpdate")
end

function PlayerController:onUpdate()
    local object = Object(self.scene, self.entity)
    if Input.isKeyPressed(Input.KEY_RIGHT) then
        object.position = object.position + Vector3(self.speed * Engine.deltatime, 0, 0)
    end
end

return PlayerController
```

### Required conventions

| Rule | Detail |
| --- | --- |
| Return a table | `return MyScript` at end of file |
| Properties table | Optional `properties = { ... }` for Properties fields |
| `init()` | Optional lifecycle hook called after properties are injected |
| Event methods | Name methods to match events (`onUpdate`, `onClick`, etc.) and register in `init()` |
| `self.scene` | Injected `Scene*` — use for systems and entity wrappers |
| `self.entity` | Injected entity ID |

The first line is an annotation for lua-language-server, which types `self` in an IDE; the
engine reads it as a comment. See [IDE Integration](../editor/ide-integration.md#lua-scripts).

### Module loading

`require("myscript")` resolves through the virtual filesystem:

1. `lua://lua/myscript.lua`
2. `lua://myscript.lua`

`ScriptComponent` entries store the path relative to the
[Lua directory](../editor/project-workflow.md#assets-and-lua-directories) and load it as
`lua://` + path. Both lookups go through `Data`, so they still work when a native export
packs Lua sources into `resources.pak`.

A module that no entity runs, such as a utility table, is created from the Resources
Browser with **New → Lua Script** — see
[Creating files and folders](../editor/resources.md#creating-files-and-folders).

## Referencing other entities

A script frequently needs to touch entities other than its own — a child model, a sibling
UI element, a target the designer picks. There are three ways to get a handle, and
choosing the right one (and the right constructor) avoids the most common scripting bug:
accidentally creating a new entity instead of referencing an existing one.

### 1. Your own entity

`self.entity` is the entity the script is attached to. Wrap it with the **two-argument**
constructor for the object type you need:

```lua
local object = Object(self.scene, self.entity)
```

### 2. An entity the designer picks (entity reference property)

Expose a typed property and drag the target entity onto it in the Properties window. The
engine resolves it to a ready-to-use handle (or the target's script instance) before
`init()` runs. This is the preferred way to wire up known relationships:

```lua
MyScript.properties = {
    { name = "target", type = "Object" },
}

function MyScript:init()
    if self.target then
        self.target.position = Vector3(0, 1, 0)
    end
end
```

See [Script Properties](script-properties.md) for the supported reference types.

!!! tip "Declare the property by drag and drop"
    You don't have to write the property declaration by hand: drag the entity from the
    **Structure panel** straight into the script open in the Code Editor — onto the
    `.lua` file or the C++ header. The editor inserts a typed property declaration *and*
    assigns the dropped entity as its value. See
    [Insert entity references by drag and drop](script-properties.md#insert-entity-references-by-drag-and-drop).

### 3. An entity found by name

When a reference isn't wired up, look it up with
[`Scene:findEntity`](../reference/classes/entityregistry.md#findentity). It returns the
first entity with that name, or `NULL_ENTITY` if none. The two-argument form scopes the
search to children of a parent:

```lua
function MyScript:init()
    local childEntity = self.scene:findEntity("model", self.entity)
    if childEntity ~= NULL_ENTITY then
        self.model = Model(self.scene, childEntity)
    end
end
```

### Another entity's script

To call into the script of another entity, such as the coin the player touched or the enemy a
ray hit, get it with [`findScript`](../reference/classes/entityregistry.md#findscript). C++
asks for the script class and Lua for the script name:

=== "C++"

    ```cpp
    if (Coin* coin = scene->findScript<Coin>(otherEntity)){
        coin->collect();
    }
    ```

=== "Lua"

    ```lua
    local coin = self.scene:findScript(otherEntity, "Coin")
    if coin then
        coin:collect()
    end
    ```

It returns `nullptr` (C++) or `nil` (Lua) when the entity has no such script. In C++, call it
from events rather than from the constructor, which runs before the scripts created after it.

### Wrap vs. create: the constructor that bites people

Every object handle has two constructors:

| Constructor | Effect | Owns the entity? |
| --- | --- | --- |
| `Type(scene, entity)` | **Wraps** an existing entity | No |
| `Type(scene)` | **Creates a brand-new** entity | Yes |

Use the two-argument form whenever the entity already exists (your own entity, a found
child, an editor-placed object). Reserve the one-argument form for genuinely spawning new
objects at runtime.

!!! warning "Pitfalls to avoid"
    - **`Type(scene)` does not find anything** — it always creates a new, empty entity.
      Using it to "get" a model placed in the editor silently produces a duplicate.
    - **Don't create or load assets in `onUpdate`.** Loading a model
      (`Model(scene)` + `loadGLTF`) every frame churns entities and floods the log with
      errors. Do it once in `init()`.
    - **Keep handles to created entities alive.** A one-argument handle *owns* its
      entity; if you store it only in a local variable, the entity can be destroyed when
      that handle is garbage-collected. Store runtime-spawned objects in `self`.
    - **Cache `findEntity` results.** The lookup is linear over the entity list, or over the
      parent's branch when you pass one — resolve once in `init()`, not every frame.

## Lua runtime lifecycle

When a scene loads, and again whenever a bundle is spawned into it,
`LuaBinding::initializeLuaScripts(scene)` runs three passes over the scripts that have not
started yet:

### Pass 1 — Create instances

For each enabled `SCRIPT_LUA` entry:

1. Load and execute the Lua module with `require`.
2. Verify the return value is a table.
3. Create an instance table with the module table as `__index`.
4. Set `__name` to the script class name.
5. Inject `scene` and `entity`.
6. Copy Properties property values onto the instance (`self.speed = 5.0`, etc.).
7. Store a Lua registry reference in `ScriptEntry.instance`.

### Pass 2 — Resolve entity references

Pointer/entity properties (`EntityReference`) are resolved:

- If the target entity has a matching enabled Lua script, the reference becomes that
  Lua script instance.
- Otherwise Doriax pushes a typed wrapper (`Object`, `Mesh`, `Camera`, `EntityHandle`,
  etc.) based on `ptrTypeName`.

### Pass 3 — Call `init()`

If the instance has an `init` function, Doriax calls `self:init()`.

Register events inside `init()` so `self` and resolved references are ready.

### Cleanup

`LuaBinding::cleanupLuaScripts(scene)` runs on scene unload, and
`cleanupLuaScripts(scene, entity)` for each entity destroyed:

1. Remove all `FunctionSubscribe` callbacks whose tag contains the script instance
   address (`Engine::removeSubscriptionsByTag` and `Scene::removeSubscriptionsByTag`).
2. `luaL_unref` the script instance.
3. Clear `ScriptEntry.instance`.

## C++ Subclass

A subclass script derives from the object wrapper that matches the entity and calls wrapper
methods directly on `this` — see
[C++ Subclass vs. C++ Script Class](#c-subclass-vs-c-script-class) for why.

### Header (`PlayerMover.h`)

```cpp
#pragma once

#include "Object.h"
#include "ScriptProperty.h"

class PlayerMover : public doriax::Object {
public:
    DPROPERTY("Speed")
    float speed = 5.0f;

    PlayerMover(doriax::Scene* scene, doriax::Entity entity);
    ~PlayerMover();

    void onUpdate();
};
```

### Implementation (`PlayerMover.cpp`)

```cpp
#include "PlayerMover.h"
#include "Input.h"

using namespace doriax;

PlayerMover::PlayerMover(Scene* scene, Entity entity) : Object(scene, entity) {
    REGISTER_ENGINE_EVENT(onUpdate);
}

PlayerMover::~PlayerMover() {
    UNREGISTER_ENGINE_EVENT(onUpdate);
}

void PlayerMover::onUpdate() {
    Vector3 position = getPosition();
    if (Input::isKeyPressed(D_KEY_RIGHT)) {
        setPosition(position + Vector3(speed * Engine::getDeltatime(), 0, 0));
    }
}
```

The editor's **Factory** generates instantiation code when you export or build the
project. Subclass scripts are compiled into the game binary.

## C++ Script Class (`ScriptBase`)

Use a Script Class when you want a behavior class without implying any object wrapper. It
derives from `ScriptBase` — which exposes only `getScene()` and `getEntity()` — so you
reach the entity by constructing a wrapper explicitly.

```cpp
#pragma once

#include "ScriptBase.h"
#include "ScriptProperty.h"

class ScoreTracker : public doriax::ScriptBase {
public:
    DPROPERTY("Score")
    int score = 0;

    ScoreTracker(doriax::Scene* scene, doriax::Entity entity);
    ~ScoreTracker();

    void onUpdate();
};
```

```cpp
#include "ScoreTracker.h"

using namespace doriax;

ScoreTracker::ScoreTracker(Scene* scene, Entity entity) : ScriptBase(scene, entity) {
    REGISTER_ENGINE_EVENT(onUpdate);
}

ScoreTracker::~ScoreTracker() {
    UNREGISTER_ENGINE_EVENT(onUpdate);
}

void ScoreTracker::onUpdate() {
    // getScene(), getEntity() available from ScriptBase
}
```

## C++ script lifetime

A C++ script is constructed when its scene starts or when
[`createBundle`](../reference/classes/bundlemanager.md#createbundle) spawns its bundle, unless
its entry is disabled, and deleted when the scene unloads or
[`destroyBundle`](../reference/classes/bundlemanager.md#destroybundle) removes the instance.
A script that destroys its own bundle is therefore deleted during that call: return right
after it without touching a member.

`destroyEntity` ends the events of the entity's scripts at once, as removing its
`ScriptComponent` does, but does not delete the object of a C++ script. Spawn what comes and
goes, such as bullets, from a bundle.

## Property sync at runtime

Properties values are stored in `ScriptEntry.properties`. At play/export:

- **C++** — `ScriptProperty::syncToMember()` writes values into the `memberPtr` captured
  during editor parsing.
- **Lua** — values are set as fields on the instance table before `init()`.

See [Script Properties](script-properties.md) for the full type mapping.

## Editor serialization and export

| Step | What happens |
| --- | --- |
| Scene save | `ScriptComponent` entries serialize to YAML with paths, types, and property values |
| Property parse | C++: `ScriptParser` reads `DPROPERTY` from headers. Lua: editor loads `properties` table |
| Play mode | Editor calls `initializeLuaScripts` on scene load and after each `createBundle` |
| Export | `Generator` emits C++ that registers scenes, creates C++ script instances, and calls `initializeLuaScripts`, for scenes and spawned bundles |

## Common patterns

### UI button handler (Lua)

```lua
local MenuButton = {}

function MenuButton:init()
    local button = Button(self.scene, self.entity)
    local ui = button:getUIComponent()
    RegisterEvent(self, ui.onClick, "onClick")
end

function MenuButton:onClick(x, y)
    print("clicked at", x, y)
end

return MenuButton
```

### Physics contact (C++)

```cpp
void Trap::onBeginContact(Body2D bodyA, unsigned long shapeA, Body2D bodyB, unsigned long shapeB) {
    // registered with REGISTER_EVENT(physics->beginContact2D, onBeginContact)
}
```

### Referencing another entity (Lua)

```lua
local Follower = {
    properties = {
        { name = "target", displayName = "Target", type = "Object" }
    }
}

function Follower:init()
    RegisterEngineEvent(self, "onUpdate")
end

function Follower:onUpdate()
    if self.target then
        local obj = Object(self.scene, self.entity)
        obj.position = self.target.position
    end
end

return Follower
```

## Troubleshooting

| Problem | Likely cause |
| --- | --- |
| `init()` never runs | Script entry disabled, wrong type, or Lua module does not return a table |
| Event handler not called | Forgot `RegisterEngineEvent` / `REGISTER_ENGINE_EVENT` in constructor or `init()` |
| Property not in Properties | `DPROPERTY` not immediately above member; unsupported type; header path wrong |
| Entity reference is nil | Target entity missing, wrong scene, or referenced script disabled |
| Duplicate event callbacks | Same tag registered twice; use `UNREGISTER_*` in destructor |
| `obj.position.y = v` does not move the object | Properties return a copy of the vector; assign the whole value, e.g. `obj.position = Vector3(x, v, z)` — see [Math & Utilities](math-and-utilities.md#changing-one-component-of-a-property) |
| C++ build or CMake errors | Missing toolchain, or a leftover deleted script still listed in generated sources — see [C++ Build Setup](cpp-build-setup.md) |

## Next steps

- [C++ Build Setup](cpp-build-setup.md) — compilers, CMake, and build troubleshooting
- [Events](events.md) — full event list, macros, and Lua registration
- [Script Properties](script-properties.md) — `DPROPERTY` and Lua `properties` tables
- [Engine](../reference/classes/engine.md) — runtime API
- [API Index](../reference/index.md) — all classes
