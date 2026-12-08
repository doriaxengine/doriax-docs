---
description: The editor part of a plugin - Lua the Doriax editor runs while the project is open, adding menu items and windows and changing scenes through the editor's undoable actions.
---

# Editor Extensions

The `editor` part of a [plugin](plugins.md) is Lua that the editor runs while the project
is open. It adds items to a **Plugins** menu and windows to the editor, and changes the
project through the same actions the [MCP server](../editor/mcp-server.md) and the AI chat
use, which go through the editor's undo history. Use it for tools of your own: placing
objects in bulk, checking scenes for mistakes, importing a level format, a panel of
shortcuts.

It needs no build tools, works the same on every system the editor runs on, and reloads
when its scripts are saved. It runs only in a project you trust; see
[Trusting a project](#trusting-a-project).

## The editor folder

```
plugins/LevelTools/
├── doriax-plugin.yaml
└── editor/
    ├── main.lua        ← runs when the project opens
    └── helpers.lua     ← modules main.lua loads with require (optional)
```

The descriptor needs only the name. The editor runs `editor/main.lua` of each plugin in a
Lua state of its own, with Lua's standard libraries, `require` finding the other scripts of
the folder, and two tables of the editor: `Editor` and `UI`. Editor parts never ship with
the project.

```lua
-- plugins/LevelTools/editor/main.lua
local spacing = 2.0
local count = 5

Editor.addMenuItem("Level Tools/Report Scene", function()
    local summary = Editor.call("get_project_summary")
    print("Selected scene: " .. tostring(summary.selected_scene_id))
end)

Editor.addWindow("Level Tools", function()
    count = UI.inputInt("Count", count)
    spacing = UI.inputFloat("Spacing", spacing)
    if UI.button("Place Boxes") then
        for i = 1, count do
            Editor.call("create_entity", {name = "Box", type = "box", position = {x = (i - 1) * spacing, y = 0, z = 0}})
        end
    end
end, true)
```

## Trusting a project

With Lua's standard libraries, editor scripts can read and write files and run programs,
as any program on the computer can. So the editor runs them only in a project you trust.
When a project with editor parts opens, it asks first, and keeps the answer for that
project folder in `trusted_projects.yaml` of your user's Doriax folder: `~/.config/doriax`
on Linux, `%APPDATA%\Doriax` on Windows and `~/Library/Application Support/Doriax` on
macOS. It is never read from the project or from the folder the editor starts in, so a
project you download can't turn its scripts on by itself.

Until you trust the project, its editor parts stay off, and **Run Editor Extensions...** at
the top of the **Plugins** menu asks again. **Project Settings → Plugins → Editor
Extensions** turns them on or off later.

Editor parts from your [plugin library](plugins.md#the-plugin-library) are yours, not the
project's, so they run without asking. A library plugin with only an `editor` part, an
editor tool, runs in every project you open.

## Menus and windows

| Function | What it does |
| --- | --- |
| `Editor.addMenuItem(path, callback)` | Adds an item to the **Plugins** menu. `/` in the path makes submenus, like `"Level Tools/Report Scene"`; each part of the path needs a name |
| `Editor.addWindow(title, draw, open)` | Adds a dockable window. `draw` runs every frame the window shows, with `UI` functions; `open` shows it from the start. The **Plugins** menu has an item to show or hide it |
| `Editor.openWindow(title)` / `Editor.closeWindow(title)` | Shows or hides one of the plugin's windows |

The **Plugins** menu appears while a plugin has an item or a window in it. A saved script
reloads its own plugin by itself, and **Project → Reload Plugins** runs every `main.lua`
again and finds plugins added since the project opened. Windows that were open stay open
across reloads.

### UI functions

They work inside a window's `draw` function. Widgets that edit a value take it and return
the new one, then whether it changed, so keep the value in a variable that outlives the
frame:

```lua
local name = "Player"
local speed = 5

Editor.addWindow("Settings", function()
    name = UI.inputText("Name", name)
    local changed
    speed, changed = UI.sliderFloat("Speed", speed, 0, 10)
    if changed then
        print("Speed is now " .. speed)
    end
end)
```

| Function | Returns |
| --- | --- |
| `UI.text(text)`, `UI.textWrapped(text)`, `UI.textDisabled(text)` | |
| `UI.separator()`, `UI.sameLine()`, `UI.spacing()` | |
| `UI.button(label)` | `true` when clicked |
| `UI.collapsingHeader(label, open)` | `true` while expanded; `open` expands it at first |
| `UI.checkbox(label, value)` | the value, and whether it changed |
| `UI.inputText(label, text)` | the text, and whether it changed |
| `UI.inputFloat(label, value)`, `UI.inputInt(label, value)` | the number, and whether it changed |
| `UI.sliderFloat(label, value, min, max)` | the number, and whether it changed |
| `UI.combo(label, index, items)` | the index in the list, from 1, and whether it changed |

Labels identify widgets within a window, so two with the same label need a hidden suffix:
`"Name##first"` and `"Name##second"` both show "Name".

## Changing the project

`Editor.call(action, arguments)` runs one of the editor's actions, the same tools that the
[MCP server](../editor/mcp-server.md) offers: listing and inspecting entities, creating,
moving and deleting them, adding components and setting their properties, managing
scenes, and more. Changes go through the editor's undo history, and the Output window
names what a plugin changed.

```lua
local result, message = Editor.call("create_entity", {name = "Spawn", type = "empty"})
if result then
    print("Created entity " .. result.entity_id)
else
    Editor.warn(message)
end
```

It returns the action's data as a table and its message, or nil and the reason it failed.
Arguments and results are tables of strings, numbers, booleans and lists. A table with the
keys 1 to n is a list and any other one has named values; an empty table is an empty list
where the action takes a list. While the editor saves, builds or starts Play, an action
that has to wait returns nil and asks to call again later.

`Editor.tools()` lists every action with its `name`, `description`, whether it `changes`
the project and its `parameters`, as a JSON schema.

## Other functions

| Function | What it does |
| --- | --- |
| `Editor.log(...)`, `print(...)` | Writes to the Output window, with the plugin's name |
| `Editor.warn(...)`, `Editor.error(...)` | The same, as a warning or an error |
| `Editor.pluginName()` | The plugin's name |
| `Editor.pluginPath()` | The plugin's folder |
| `Editor.projectPath()` | The project's folder |

## Errors

An error in `main.lua` or in a menu item goes to the Output window with its traceback. A
window whose `draw` fails shows the error in its place and stops drawing until the script
is fixed and saved.
