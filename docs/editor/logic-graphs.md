---
description: Build Doriax scripts from nodes in the logic graph editor — events, execution links, variables shown in Properties, a node for every method and property of the Lua API — written as a Lua script or as a C++ class, and from AI agents through the graph MCP tools.
---

# Logic Graphs

A **logic graph** (`.logic`) builds a [script](../manual/creating-scripts.md) from nodes.
Events start it, white links carry the order things run in, and the other links carry
values. The editor turns the graph into a script, in Lua or in C++, and keeps that script
for itself, under the project's `.doriax` folder: you see and attach only the `.logic`,
while the engine, Play and an export run the script, exactly as if it had been written
by hand.

![The graph window with a logic graph: two events, the nodes they run and the values those read](../assets/screenshots/editor-logic-graph.png)

## Making one

- On an entity, **New Script** in [Properties](properties.md) with the **Logic Graph**
  template writes a graph, attaches it and opens it.
- In [Resources](resources.md), **New** → **Logic Graph** writes one in the current
  folder. It starts with **On Start** and **On Update**.
- An agent creates one with `edit_graph` and `create`, see [From agents](#from-agents).

A graph lives inside the project's Lua directory. Its file name is the script's name, so
it starts with a letter, has only letters, digits and `_`, and is not a word of Lua such
as `end` or `local`. A graph named as an engine
class, `Camera.logic`, is fine: its script's table is then `CameraScript`.

## Giving it to an entity

A graph goes where a Lua script does:

- **New Script** → **Attach existing** → **Browse Script...** takes a `.logic`.
- In a **Script** component, **+ Add Script** → **Logic Graph** asks for the file, and the
  **Source File** of a Lua script row takes a `.logic` too.

The row's source button opens the graph, and its variables show below it as the script's
properties. Renaming or moving a graph in Resources carries the entities that use it.

## Lua or C++

A graph is written as Lua unless you ask for C++:

- **Project Settings** → [Build](project-settings.md#build) → **Logic Graphs** sets what
  the project's graphs are written as.
- The list at the right of a graph's toolbar sets it for that graph: **Default** takes
  the project's setting, which it names, **Lua** and **C++** keep the graph to one whatever
  the project says.

The graph, its variables and the way it is attached stay the same in both, and changing
the language keeps the values set in Properties. An export with
[Lua](project-settings.md#lua) off only has the graphs written as C++.

| | Lua | C++ |
| --- | --- | --- |
| Play | Starts at once | Compiles with the project's [C++ scripts](../manual/cpp-build-setup.md) first, so it needs the build tools |
| Export | Ships as a `.lua` file | Compiles into the game |
| The script | A Lua table, **On Start** is `init` | A class of `ScriptBase` with a header and a source; **On Start** runs at the first update or fixed update, once the values of Properties are in, and the other events wait for it |
| Numbers | Lua numbers | `float`, and `int` for an integer variable |
| **Code Expression**, **Code** | Hold Lua | Hold C++ |

A few nodes have no C++ form: the event properties of components, and the methods the
Lua API adds on its own. A graph written as C++ reports them as errors
on their nodes. An input of an engine node left unlinked and unset is a default-made
value in C++, so link the objects a method needs.

A whole number prints as `5` in C++, where Lua prints `5.0` for one it worked out as a
fraction, such as a division.

An **Entity** variable is a pointer in C++, set from Properties only: **Set Variable**
does not take it, a **Private** one is an error, and **Is Nil** tells whether it has an
entity. A C++ graph cannot share its name with a `.lua` file beside it, nor its class
with another C++ script.

## How a graph runs

| Kind of node | Pins | What it becomes |
| --- | --- | --- |
| Event | A white arrow out, and the event's values | A method of the script, registered when the script starts. **On Start** is `init` |
| A node that runs | A white arrow in and out | A statement, in the order the arrows are linked |
| A value | Colored circles only | An expression, read where it is used, each time it is used |

- An execution output leads to one node; linking it again moves the link. An execution
  input takes links from any number of outputs; to remove one, click the link and press
  Delete.
- What a node that runs returns is kept for the nodes after it in the same event. A node
  inside a **Branch** side or a loop's body may not have run, so only that side or body
  reads its value, as only a loop's body reads its **Index**. A value node is worked out
  again for each node that runs and reads it, and once for that node: **Random** linked
  to two inputs of one node gives them the same number.
- Where two paths lead into the same node, what follows is written once for each path.
  Keep the shared part short, or put it in a **Code** node.
- An event that asks a question, as **Should Collide**, answers yes unless a **Return**
  node gives another **Result**. After an [On Call](#calls-between-scripts), **Return** gives
  what the method returns.
- An unlinked **Object** input of an engine class is the script's own entity, so
  **Set Position** alone moves the entity the script is on. Other entities come from an
  **Entity** variable or from the nodes that find them.
- An **Entity** variable links straight into an input of any engine class: into **Play** of
  a `Sound`, or **Set Color** of a `Light2D`. The entity must have that component.
- An event's values, as the key of **On Key Down**, are read only by what that event runs.

## Nodes

| Category | Holds |
| --- | --- |
| Events | **On Start**, **On Call** for [other scripts](#calls-between-scripts), then every event scripts can register: the engine's frame and application events, input, UI, actions, sound, physics and the platform services |
| Flow | **Branch**, **Sequence**, **For Loop**, **For Each**, **While Loop**, **Do Once**, **Flip Flop**, **Return** |
| Variables | **Get Variable** and **Set Variable** |
| Values | Number, boolean, text, vectors and their parts, a rotation, a ray |
| Math, Logic, Text | Arithmetic, which also works on vectors, comparisons, and, or, not, select, join, format |
| Self | The script's entity, its scene, and the entity as an engine class such as `Mesh` |
| Input | **Key**, the keyboard keys by name |
| Physics | **Raycast** |
| Utility | **Print**, **Code Expression**, **Code**, **Call Method** |
| Engine | A category for each class of the [Lua API](../reference/index.md): a node for each method and constant, a **Get** for each property and a **Set** for the ones scripts can write. Methods that only read, such as **Get World Position** or **Is Key Pressed**, are values; the others run |
| Enums | One node for each enum, with its value as a setting |

Right click the canvas, or press **+ Node**, and type: the search matches every word in
the names, categories and ids, so `object position` finds **Set Position** of `Object`.

**Code Expression** is a value written in the graph's language, and **Code** a few lines
that run. Both read their inputs as `a`, `b`, `c` and `d` and the script as `self`, or
`this` in C++, and **Code** gives its value with `return`. What Lua does not accept is
reported on the node; what C++ does not accept shows when Play builds the scripts.

A contact event runs for every contact the engine reports. With **Bodies** set to
**This Entity** it runs only for those of the script's own entity, whichever body the engine
names first: **Own Body** is always the script's and **Other Body** is what it touches. The
sensor events have **This Sensor** and **This Visitor** instead. The setting only leaves
contacts out: a 2D shape still needs its **Contact Events**, **Enable Hit Events** or
**Sensor Events** on, and all are [off by default](../manual/physics.md#contacts-and-filtering).

**Hit Contact2D**, **On Contact Added3D** and **On Contact Persisted3D** give a **Normal**,
which points from the first body to the second: with **This Entity**, from its own to the
other. The 3D **Contact** keeps the engine's order. Its shape 1 and its points on A are the
own body's, or the other's when **Swapped** is true, and then its own normal points the
other way as well.

The events that ask a question, as **Should Collide**, have no **Bodies**: the engine asks
only the first script that registers one, so that script answers for every pair.

**On Action Down** and **On Action Up** run when an
[input action](../manual/input.md#input-actions) is pressed and released. Choose it in
**Action**, from the list of the project's or typed, and add a node for each action. With no
**Action** chosen, the event runs for all of them and its **Action** output tells which.
**Get Action Value** of `Input` gives what moves a character, from -1 to 1.

**Raycast** gives what a [ray](../reference/classes/ray.md) meets first in the scene.
**Finds** picks 3D bodies, 2D bodies or the bounds of meshes, and the ray passes through
the script's own entity, or through the one linked to **Ignore** instead. Link **Ray** to
one of these; the ray ends where its direction does, so a longer direction reaches farther:

- **Get Ray** of `Object`, which starts at the entity.
- **Ray**, from a point and a direction.
- **Screen To Ray** of `Camera`, for what is under the cursor. It is a node that runs, so
  the white link goes through it before **Raycast**.

**Only Static** finds static bodies only. **Category** and **Mask** are the ray's
[collision bits](../manual/physics.md#contacts-and-filtering), set on the same grid as a
body's: a **Mask** with only the ground's category finds the ground and nothing else. Of a
number linked to them, only the whole part and its lowest 16 bits count. The bounds of
meshes ignore the three.

Put a **Branch** on **Hit** before using the other outputs. When **Hit** is true,
**Fraction** tells where along the ray the intersection occurred, from 0 to 1.

![On Update runs Raycast, whose ray is Get Ray with the direction 0, 0, -10; Hit is the condition of a Branch, and its True side prints the entity](../assets/screenshots/logic-graph-raycast.png)

## Variables

The side panel lists the graph's variables, each under a header that folds, so several
can be open and set side by side; the trash can on a header removes its variable.
**+ Variable** adds one of a type: number, integer, boolean, text, vector, color or
entity.

- A variable shows on the script in [Properties](properties.md), where each entity gets
  its own value, as [script properties](../manual/script-properties.md) do.
- **Private** keeps one out of Properties: the script sets it to its default when it
  starts.
- Drag a variable onto the canvas for a **Get Variable**; **Set Variable** is in the node
  search.

## Calls between scripts

**On Call** makes a method that other scripts call, and **Call Method** calls one. Both name
it in **Method**, written the same way, and the text gives them their pins:

| Method | On Call gives | Call Method has |
| --- | --- | --- |
| `reset()` | Nothing | Nothing |
| `addScore(float points)` | **Points** | **Points** |
| `bool held(string what)` | **What** | **What**, and the **Result** |
| `reset`, the name alone | Nothing | **A**, **B** and the **Result** |

The types are those of a variable: `float`, `int`, `bool`, `string`, `vector2`, `vector3`,
`vector4`, `color3`, `color4` and `entity`. Renaming an input in the text keeps what is linked
to it. When it changes to a type the link does not fit, the node shows an error.

![In Score.logic, On Call with addScore(float points) sets a variable; in Coin.logic, Find Script with the name Score is the Target of a Call Method](../assets/screenshots/logic-graph-call.png)

A coin that gives points to a `Score.logic` on another entity takes three nodes:

1. In `Score.logic`, **On Call** with `addScore(float points)` runs what adds them.
2. In the coin's graph, **Find Script** of `EntityRegistry` gives that script: its **Name** is
   `Score`, and its **Entity** the one with the script, from an **Entity** variable or
   **Find Entity**. It looks in the coin's own scene unless another is linked.
3. **Call Method** takes it as **Target**, with the same `addScore(float points)`. With no
   **Target**, it calls an **On Call** of its own graph, with the same types.

- The method can be of a hand-written script too. By the name alone, **A** and **B** are for
  up to two values, and the ones not given are left out.
- A script finds only those of its own language: a graph written as Lua calls Lua scripts,
  and one written as C++ calls C++ scripts. In C++ the name is typed in **Find Script**, not
  linked, and some entity of the project has that script.
- A **Return** after **On Call** gives the **Result**. A method that ends without one gives 0,
  false, an empty text or no entity.
- **On Start** always comes first: a call that arrives before it runs it.
- When the entity has no such script, Output shows the error with a link to the node, and the
  event ends there.

Hand-written code calls a graph's methods as any other script's, through
[`findScript`](../manual/creating-scripts.md#another-entitys-script). In C++,
`#include ".doriax/scene_scripts.h"` brings the classes of the graphs.

## The window

The canvas, undo and the toolbar work as in [Shader Graphs](shader-graphs.md#the-canvas).
**Code** shows the script the graph makes, Lua or the C++ header and source, and the
status reads **Lua script** or **C++ script**, or the number of errors. Errors are listed in the side panel and outlined on their nodes; while a graph
has errors, saving keeps the script it had, and an export stops on it. An error in
Play has a [link in Output](ide-integration.md#links-in-output) that opens the graph at
its node. Ctrl+S, or **File** → **Save**, saves the graph, and so does **Play**, which saves every open graph and script before it starts.

## From agents

The [MCP server](mcp-server.md) and the AI Chat use the graph tools of shader graphs:

| Tool | Does |
| --- | --- |
| `list_graph_node_types` | With `graph_type` `script`, lists the graph's own nodes and the engine classes; `search` or a class as `category` returns their nodes in full |
| `read_graph` | Reads a `.logic`: variables, nodes, links, whether it compiles, its `language` and, with `include_code`, the Lua, or the C++ source and header |
| `edit_graph` | Changes it in one step, or creates it with `create`. Nodes added without a position are laid out, one row for each event. The path of a new graph is inside the project's Lua directory. `language` sets what the graph is written as: `lua`, `cpp`, or `project`. The result gives the path and class name `attach_script` takes, with type `lua` in both languages: the graph itself |
| `set_project_logic_language` | Sets what the project's graphs are written as, `lua` or `cpp`; `get_project_summary` reports it as `logic_language` |

## Command line

`doriax-editor logic <file.logic>` prints a graph's script, and `--out <file>` writes
it to a file of your choice. `--language cpp` writes the C++ class instead, with its
header beside the file; without it the graph's own language is used, else Lua.
`doriax-editor logic-nodes` prints the node types as JSON.
