---
description: Expose C++ and Lua script values to the Doriax Properties window with DPROPERTY and Lua properties.
---

# Script Properties

Script properties are designer-tunable values stored on each `ScriptEntry` and edited
in the Properties window. They serialize with the scene and sync into runtime script instances
on play and export. A property can also be a dropdown of fixed choices, and a script can add
buttons that call its functions while the scene plays.

## Overview

| Source | Declaration | Parsed by |
| --- | --- | --- |
| C++ subclass / ScriptBase | `DPROPERTY` macro before a member | `ScriptParser` (editor) |
| Lua script | `properties` table in returned module | `ProjectUtils::loadLuaScriptProperties` |

At runtime, direct field injection applies Properties values before `init()` runs in Lua. In
C++ `ScriptProperty::syncToMember()` applies them after the constructor, where members still
have the defaults of the header: read them from the first update on.

![DPROPERTY declarations in a C++ header and the fields they create in the Properties window](../assets/screenshots/editor-code-dproperty.png)

## C++ DPROPERTY macro

Defined in `engine/core/script/ScriptProperty.h`:

```cpp
#define DPROPERTY_1(DisplayName) public:
#define DPROPERTY_2(DisplayName, Type) public: /* @DPROPERTY_TYPE: Type */
#define DPROPERTY(...) GET_DPROPERTY_MACRO(__VA_ARGS__, DPROPERTY_2, DPROPERTY_1)(__VA_ARGS__)
```

The macro expands to `public:` plus an optional `/* @DPROPERTY_TYPE: ... */` comment
for the editor parser. **Place it immediately before the member variable** — no other
declarations between the macro and the member.

### Basic examples

```cpp
DPROPERTY("Speed")
float speed = 5.0f;

DPROPERTY("Target Position")
doriax::Vector3 targetPosition = doriax::Vector3(0, 0, 0);

DPROPERTY("Mesh Color", Color4)
doriax::Vector4 meshColor = doriax::Vector4(1, 1, 1, 1);

DPROPERTY("Follow Target")
doriax::Object* followTarget = nullptr;
```

### Syntax forms

| Form | Meaning |
| --- | --- |
| `DPROPERTY("Display Name")` | Infer editor type from the C++ member declaration |
| `DPROPERTY("Display Name", Color4)` | Force an explicit editor type hint |
| `DPROPERTY("Display Name") /* @DPROPERTY_TYPE: Color4 */` | Equivalent annotation form |

The editor regex expects this pattern:

```cpp
DPROPERTY("Label")
Type memberName = defaultValue;
```

### Type inference priority

1. Explicit second argument: `DPROPERTY("X", Color4)`
2. Comment annotation: `/* @DPROPERTY_TYPE: Color4 */`
3. C++ type inference (see table below)

## Supported C++ property types

| C++ declaration | Editor type | Properties widget |
| --- | --- | --- |
| `bool` | Bool | Checkbox |
| `int`, `unsigned`, `short`, `long`, `int8_t` to `int64_t`, `uint8_t` to `uint64_t` | Int | Integer field |
| An `enum` or `enum class` declared in the same header | Int | [Dropdown](#dropdowns-from-enums) |
| `float`, `double` | Float | Float field |
| `std::string`, `string` | String | Text field |
| `Vector2`, `doriax::Vector2` | Vector2 | X/Y fields |
| `Vector3`, `doriax::Vector3` | Vector3 | X/Y/Z fields |
| `Vector4`, `doriax::Vector4` | Vector4 | X/Y/Z/W fields |
| `Vector3` + `Color`/`Color3` hint | Color3 | RGB color picker |
| `Vector4` + `Color`/`Color4` hint | Color4 | RGBA color picker |
| Pointer (`Object*`, `Mesh*`, `Camera*`, etc.) | EntityReference | Entity picker |

Each value is written as the member's own C++ type, so a `double`, a `short` or an enum
with a small underlying type takes the value without touching the members around it. An
`int8_t`, `uint8_t`, `int16_t`, `short` or `uint16_t` field keeps to what its type holds, 0
to 255 for a `uint8_t`, so the field, the saved scene and the running script agree. A
default outside it is converted as C++ converts it, so `uint8_t mask = -1` starts at 255.

### Dropdowns from enums

A member whose type is an enum declared in the same header shows a dropdown of the
enum's values, named as in the code:

```cpp
enum class Mode { Idle, Patrol, Chase = 5 };

DPROPERTY("Mode")
Mode mode = Mode::Patrol;
```

The enum can sit inside the class or outside it, but its name must be the only enum of that
name in the header, as the editor does not tell scopes apart. The editor reads values written
as decimal, hexadecimal, octal or binary numbers, as `D_` constants, or as an earlier value of
the same enum; an enum with any other value shows a number field instead, with a warning in
the Output window. The scene stores the number, so renumbering the enum changes what a saved
scene holds, and a saved number the enum no longer has goes back to the default.

### Buttons

`DBUTTON` before a method without arguments adds a button among the properties:

```cpp
DBUTTON("Respawn")
void respawn();
```

While the scene plays, the button calls the method on the script of each selected entity,
which helps to test a script from the editor. While the scene is stopped the button is off.
A button holds no value and is left out of exports. `DBUTTON` before a method that takes
arguments adds no button and logs a warning. A method that `#if` leaves out on the platform
the editor runs on still shows its button, which then does nothing.

### Entity reference pointers

Pointer properties store an `EntityReference` `{ entity, sceneId }` in serialized data,
**not** a raw C++ pointer. At runtime:

- **C++** — resolved when the script instance is created, to the target's script of that
  class or a wrapper of that type (`Object`, `Mesh`, etc.). A script class the target does
  not run, such as a disabled one, leaves the pointer `nullptr`.
- **Lua** — Pass 2 of `initializeLuaScripts` resolves to a Lua script instance (if the
  target has a matching enabled script) or a typed wrapper (`Object`, `Mesh`, etc.).

`sceneId` is `0` when the target is in the script's own scene. When you pick an entity
from a child scene shown inline in the Structure panel, `sceneId` holds that child
scene's ID instead, and the target is looked up through
[`SceneManager::getScenePtr`](../reference/classes/scenemanager.md#setsceneptr-getsceneptr-removesceneptr).
That scene must already be built when the script starts, or the property stays
`nil`/`nullptr`. The editor's component fields, such as joint bodies, take same-scene
entities only (see [Entity references](../editor/properties.md#entity-references)).

Supported pointer types for entity references include all gameplay wrappers listed in
`LuaBinding::pushEntityHandleByType` (Object, Mesh, Camera, Light, Sprite, Body2D,
Action, etc.).

![Entity-reference properties of a Lua script, set by dragging entities from the Structure panel](../assets/screenshots/properties-script.png)

### Supported default values

```cpp
DPROPERTY("Enabled")
bool enabled = true;

DPROPERTY("Lives")
int lives = 3;

DPROPERTY("Speed")
float speed = 5.0f;

DPROPERTY("Name")
std::string name = "Player";

DPROPERTY("Offset")
doriax::Vector2 offset = doriax::Vector2(1, 2);

DPROPERTY("Target")
doriax::Vector3 target = doriax::Vector3(0, 3, 0);

DPROPERTY("Tint", Color4)
doriax::Vector4 tint = doriax::Vector4(1, 1, 1, 1);
```

Non-null pointer defaults are not supported. Use `nullptr` and assign the target in the
Properties.

A `nullptr` or `NULL` default on a member that is not a pointer is ignored: the property
starts at the type's default and the editor logs a warning.

## Lua script properties

Declare properties in the table returned by your Lua module:

```lua
local Door = {
    properties = {
        { name = "openSpeed", displayName = "Open Speed", type = "float", default = 2.5 },
        { name = "startsOpen", displayName = "Starts Open", type = "bool", default = false },
        { name = "linkedDoor", displayName = "Linked Door", type = "Object" }
    }
}

function Door:init()
    print(self.openSpeed, self.startsOpen)
end

return Door
```

### Lua property fields

| Field | Required | Purpose |
| --- | --- | --- |
| `name` | Yes | Field name on `self` (e.g. `self.openSpeed`) |
| `displayName` | Yes | Label shown in Properties |
| `type` | Yes | Type string (see table below) |
| `default` | Recommended | Default value when first added |
| `options` | No | List of names, which makes an `int` or `string` property a [dropdown](#lua-dropdowns-and-buttons) |
| `button` | No | `true` makes it a [button](#lua-dropdowns-and-buttons) that calls the function `name`; it needs no `type` |

The default of a vector or a color is `Vector3(0, 1, 0)`, or just its numbers: `{ 0, 1, 0 }`.

### Supported Lua type strings

| Lua `type` value | Stored `ScriptPropertyType` |
| --- | --- |
| `bool`, `boolean` | Bool |
| `int`, `integer` | Int |
| `float`, `number` | Float |
| `string` | String |
| `vector2`, `vec2` | Vector2 |
| `vector3`, `vec3` | Vector3 |
| `vector4`, `vec4` | Vector4 |
| `color3` | Color3 |
| `color4` | Color4 |
| `entity`, `entitypointer`, `pointer` | EntityReference |
| Any other string | EntityReference with that string as desired wrapper/script type |

For entity references, the code editor picks the property type from the referenced
entity: it prefers an enabled Lua script class name when present, otherwise the wrapper
type detected from components (`Object`, `Mesh`, `Camera`, etc.).

### Lua dropdowns and buttons

```lua
local Enemy = {
    properties = {
        { name = "state", displayName = "State", type = "string", options = { "Idle", "Walk", "Chase" }, default = "Walk" },
        { name = "quality", displayName = "Quality", type = "int", options = { "Low", "Medium", "High" }, default = 2 },
        { name = "respawn", displayName = "Respawn", button = true }
    }
}

function Enemy:respawn()
    print("respawn in state " .. self.state)
end

return Enemy
```

`options` turns a `string` property into a dropdown that holds the chosen name, and an
`int` property into one that holds its position in the list, from 1. A default that is not
in the list becomes the first option, and a saved value taken out of the list goes back to
the default.

A property with `button = true` calls the script function of the same name, here
`self:respawn()`, while the scene plays, on the script of each selected entity. While the
scene is stopped the button is off. It holds no value, so `self.respawn` stays the function.
`type = "Button"` is something else: a reference to an entity with a UI button.

## Insert entity references by drag and drop

The fastest way to declare an entity reference property is to drag the entity from the
**Structure panel** into the script file open in the **Code Editor**. This works for
both Lua files and C++ headers, and does three things at once:

1. **Inserts the declaration** at the right place — a new entry in the Lua `properties`
   table, or a `DPROPERTY` line plus pointer member after the last existing `DPROPERTY`
   in the C++ header.
2. **Picks the type from the dropped entity** — the entity's script class name if it has
   an enabled script of the matching language, otherwise the most specific wrapper type
   detected from its components (`Mesh`, `Camera`, `Terrain`, `Button`, etc.). In C++ the
   editor also adds the missing `#include`, whether the type is a script class or an
   engine one.
3. **Assigns the value** — every entity already using this script gets the dropped
   entity linked as the property value, so it shows up wired in the Properties window
   immediately.

The property name is derived from the entity name (camelCase), with a numeric suffix if
the name is already taken.

=== "Lua (inserted)"

    ```lua
    {
        name = "mainCamera",
        displayName = "Main Camera",
        type = "Camera",
        default = nil
    }
    ```

=== "C++ header (inserted)"

    ```cpp
    DPROPERTY("Main Camera")
    doriax::Camera* mainCamera = nullptr;
    ```

!!! note "Drop on the header, not the source"
    For C++ scripts the declaration belongs in the header. Dropping an entity onto a
    `.cpp` file shows a reminder instead of inserting code.

## Runtime sync

`ScriptProperty` (`engine/core/script/ScriptProperty.cpp`):

| Method | Direction |
| --- | --- |
| `syncToMember()` | Stored Properties value → C++ member or Lua instance field |
| `syncFromMember()` | C++ member or Lua field → stored value (editor refresh) |

For C++ scripts, the code the editor generates gives each property its member with
`setMember()`, which writes the value as the member's type. Lua scripts store `luaRef` to the
instance table field.

## Properties behavior

1. Editor parses script headers / Lua modules when a `ScriptEntry` is added or the file
   changes, and again for every scene and bundle when Play starts or the project exports.
   A header the editor can't read leaves the values the scene holds as they are.
2. New properties are appended; existing properties with the same name and type keep
   their edited values, unless a dropdown no longer lists the value or the member can't
   hold it.
3. Property edits go through undoable `PropertyCmd` commands. The editor's actions, used
   by the MCP server, the AI chat and editor extensions, refuse a value the dropdown or the
   member's type doesn't allow.
4. Values serialize into scene YAML with the entity's `ScriptComponent`.

The integrated code editor can insert `DPROPERTY` blocks (C++) or `properties` entries
(Lua) from templates.

## ScriptPropertyType enum

```cpp
enum class ScriptPropertyType {
    Bool, Int, Float, String,
    Vector2, Vector3, Vector4,
    Color3, Color4,
    EntityReference,
    Button
};
```

Values are stored in a `std::variant` (`ScriptPropertyValue`).

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Code between `DPROPERTY` and member | Put the macro directly above the member |
| Function call as default | Use literals only (`5.0f`, `"text"`, `Vector3(...)`) |
| `nullptr` default on a non-pointer member | Ignored with a warning, use a literal of the member's type |
| Missing `doriax::` prefix | Add namespace or `using namespace doriax` in header |
| Expecting serialized C++ pointer | Entity references store `{entity, sceneId}` |
| Lua property name mismatch | `name` must match `self.<name>` used in code |
| Changed property type | Properties may reset value; rename if you need a fresh field |

## Editor tooling reference

| File | Role |
| --- | --- |
| `editor/util/ScriptParser.cpp` | Parses `DPROPERTY` from C++ headers |
| `editor/util/ProjectUtils.cpp` | Loads Lua `properties` tables |
| `editor/window/CodeEditor.cpp` | Inserts property templates |
| `editor/window/dialog/ScriptCreateDialog.cpp` | New script wizard with examples |
| `editor/Catalog.cpp` | Maps `ScriptPropertyType` to Properties widgets |

## Next steps

- [Creating Scripts](creating-scripts.md) — attach scripts and understand lifecycle
- [Events](events.md) — react to input and gameplay with event handlers
- [ScriptBase](../reference/classes/scriptbase.md) — C++ script base class
