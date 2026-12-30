---
description: The editor part of a plugin - Lua or C++ the Doriax editor runs while the project is open, adding menu items, windows, toolbar buttons, context menu items and inspectors, asset types with their importers, keeping settings, changing scenes through the editor's undoable actions, drawing gizmos in the scene views, reacting to editor events and running programs.
---

# Editor Extensions

The `editor` part of a [plugin](plugins.md) is Lua that the editor runs while the project
is open. It adds items to a **Plugins** menu and windows to the editor, items to the
[context menus](#context-menus) of entities and files, [sections](#inspectors) to the
Properties window, draws
[gizmos](#gizmos) with handles in the scene views, changes the
project through the same actions the [MCP server](../editor/mcp-server.md) and the AI chat
use, whose scene changes go through the editor's undo history, can [react](#events) to files, scenes,
Play and exports, and can [run programs](#running-programs) without stopping the editor. Use
it for tools of your own: placing objects in bulk, checking scenes for mistakes, importing a
level format, a panel of shortcuts, files generated from your scripts.

It needs no build tools, works the same on every system the editor runs on, and reloads
when its scripts are saved. It runs only in a project you trust; see
[Trusting a project](#trusting-a-project). The same tools can be written in C++, which the
editor builds; see [C++ editor parts](#c-editor-parts).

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
the folder, and three tables of the editor: `Editor`, `UI` and `Gizmo`. Editor parts never ship with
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
as any program on the computer can, and so can a C++ editor part. So the editor runs them only in a project you trust.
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
| `Editor.addMenuItem(path, callback, options)` | Adds an item to the **Plugins** menu. `/` in the path makes submenus, like `"Level Tools/Report Scene"`; each part of the path needs a name. `options` is optional: `{shortcut = "Ctrl+Shift+B"}` gives the item a [shortcut](#shortcuts) |
| `Editor.addMenuSeparator(path)` | Adds a line after the items a menu has so far. `path` names the submenu, like `"Level Tools"`; without it the line goes in the **Plugins** menu itself. See [Separators](#separators) |
| `Editor.addWindow(title, draw, open)` | Adds a dockable window. `draw` runs every frame the window shows, with `UI` functions; `open` shows it from the start. The **Plugins** menu has an item to show or hide it |
| `Editor.openWindow(title)` / `Editor.closeWindow(title)` | Shows or hides one of the plugin's windows |

The **Plugins** menu appears while a plugin has an item or a window in it. When two plugins
use the same item path or window title, each one shows its plugin's name, like
**Report Scene (My Plugin)**. A saved script reloads its own plugin by itself, and
**Project → Reload Plugins** runs every `main.lua` again and finds plugins added since the
project opened. Windows that were open stay open across reloads.

### Separators

`Editor.addMenuSeparator` draws a line under the items a menu already has, so the order of
the calls decides where it goes:

```lua
Editor.addMenuItem("Level Tools/Report Scene", report)
Editor.addMenuItem("Level Tools/Align Lights", align)
Editor.addMenuSeparator("Level Tools")
Editor.addMenuItem("Level Tools/Settings", settings)
```

`"Level Tools/"` names the same submenu, and a call without a path puts the line in the
**Plugins** menu itself. A line shows only between two items: one at the start or the end
of a menu, or right after another line, is left out.

### Shortcuts

A menu item's shortcut runs it from anywhere in the editor, and the menu and
**Help → Keyboard Shortcuts** show it:

```lua
Editor.addMenuItem("TypeScript/Build", build, {shortcut = "Ctrl+Shift+B"})
```

A shortcut is `Ctrl`, `Alt` and `Shift`, in any order and case, and then one key: a letter,
a digit, or `F1` to `F12`. A letter or a digit needs `Ctrl` or `Alt`, so typing never runs it.
On macOS, `Ctrl` is the Command key, as in the editor's own shortcuts. The editor keeps its
own keys, with any other modifiers added, and a shortcut that takes one raises an error:
`F1`, `F2` and `F5` to `F11`, `Alt+F4`, and `Ctrl` with `A`, `C`, `D`, `F`, `H`, `O`, `Q`,
`S`, `V`, `X`, `Y`, `Z` or `0`, so `Ctrl+Shift+S` and `Ctrl+Alt+C` are taken too. When two
items ask for the same shortcut, the first one keeps it, and the other comes without, with
a warning in the Output window. While a scene that plays has the keyboard, its keys go to
the scene, not to shortcuts. A shortcut takes its key from the scene view: with one on
`Ctrl+1`, the back view is left to Ctrl and the numpad's 1.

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
| `UI.inputPath(label, path, folder)` | the path, and whether it changed. A text field with a **Browse** button, which picks a file, or a folder when `folder` is `true` |
| `UI.inputFloat(label, value)`, `UI.inputInt(label, value)` | the number, and whether it changed |
| `UI.sliderFloat(label, value, min, max)` | the number, and whether it changed |
| `UI.combo(label, index, items)` | the index in the list, from 1, and whether it changed |

Widgets that edit a value show their label on the left and the field on the right, as the
Properties window does, and the labels of a window line up in one column. A label too long
for it is cut, and shows whole under the mouse. A widget whose label is only a hidden id,
as `"##search"`, takes the whole width. `UI.sameLine()` puts the next button or text after
the one before while it fits, and below it when not, so a button after a field goes under
the field.

Labels identify widgets within a window, so two with the same label need a hidden suffix:
`"Name##first"` and `"Name##second"` both show "Name".

## Toolbar buttons

`Editor.addToolbarButton(label, callback, tooltip)` adds a button to the toolbar of the
scene views, after the editor's own. The function gets a `context` with the `sceneId` of
that view and the `entities` selected in it, and runs on the frame after the click. In a
view too narrow for every button, the ones that do not fit go to a row below.

```lua
Editor.addToolbarButton("Snap", function(context)
    print(#context.entities .. " entities to snap in scene " .. context.sceneId)
end, "Snap the selection to the grid")
```

## Context menus

`Editor.addContextItem(menu, path, callback)` adds an item to a menu that opens with the
right mouse button. `menu` is `"entity"`, for the entities of the Structure window, or
`"file"`, for the files and folders of the Resources window. As in the **Plugins** menu, `/`
in the path makes submenus and a path two plugins use shows the plugin's name. The items
come after the editor's own, under a separator.

```lua
Editor.addContextItem("entity", "Level Tools/Drop to Ground", function(context)
    for _, entity in ipairs(context.entities) do
        Editor.call("set_entity_transform", {scene_id = context.sceneId, entity_id = entity,
            position = {x = 0, y = 0, z = 0}})
    end
end)

Editor.addContextItem("file", "Level Tools/Print Path", function(context)
    print(table.concat(context.files, ", "))
end)
```

The function gets what the menu was opened for:

| Field | Value |
| --- | --- |
| `context.sceneId` | In the `"entity"` menu, the scene's id |
| `context.entities` | In the `"entity"` menu, the ids of the selected entities when the clicked one is among them, or else only the clicked one |
| `context.files` | In the `"file"` menu, the selected files and folders, relative to the project folder with `/` |

It runs on the frame after the item is picked, so it can change the scene freely.

## Inspectors

`Editor.addInspector(title, draw, options)` adds a section to the Properties window while
entities are selected, after the sections of their components. `draw` runs every frame the
section is open, with the [UI functions](#ui-functions), and gets a `context` with `sceneId`
and `entities`, as a context menu item does.

```lua
Editor.addInspector("Level Tools", function(context)
    UI.text(#context.entities .. " selected")
    if UI.button("Reset Position") then
        for _, entity in ipairs(context.entities) do
            Editor.call("set_entity_transform", {scene_id = context.sceneId, entity_id = entity,
                position = {x = 0, y = 0, z = 0}})
        end
    end
end, {components = {"transform"}})
```

`options.components` is a list of component names, as `list_scene_entities` gives them:
`"transform"`, `"mesh"`, `"light"`, `"script"` and so on. The section then shows only when
every selected entity has all of them; with no list it shows for any selection. A plugin
that adds an inspector of the same title again replaces it, and a section whose `draw`
fails shows the error in its place, as a window does.

## Asset types

`Editor.addAssetType(type)` teaches the editor a kind of file it does not know: how the
Resources window shows it, what a double click does, how the editor imports it into
something the engine loads, and what dropping one into a scene makes. This one is for
[Aseprite](https://www.aseprite.org) drawings:

```lua
Editor.addAssetType({
    name = "Aseprite Drawing",
    extensions = {".ase", ".aseprite"},
    icon = "icons/aseprite.png",
    version = 1,

    open = function(path)
        Editor.run({"aseprite", Editor.projectPath() .. "/" .. path}, function() end)
    end,

    import = function(path, output)
        local source = Editor.projectPath() .. "/" .. path
        if not os.execute('aseprite -b "' .. source .. '" --save-as "' .. output .. '.png"') then
            return "Aseprite could not export it"
        end
        Editor.setThumbnail(path, output .. ".png")
    end,

    drop = function(path, drop)
        local sprite = Editor.call("create_entity", {scene_id = drop.sceneId, name = "Sprite",
            type = "sprite", position = drop.position})
        if sprite then
            Editor.call("set_component_property", {scene_id = drop.sceneId, entity_id = sprite.entity_id,
                component = "MeshComponent", property = "submeshes[0].material.baseColorTexture",
                texture_path = path .. ".png"})
        end
    end,
})
```

| Field | What it is |
| --- | --- |
| `name` | The kind's name, which the Resources window shows with the file's name |
| `extensions` | One extension or a list, each with its dot; upper and lower case are the same. The kinds the editor has, such as images, scenes, models and scripts, stay its own |
| `icon` | An image in the plugin folder, which the Resources window shows for these files |
| `version` | A number or a text: when it changes, every file of the kind is imported again |
| `shipSource` | `true` when the game reads the file itself: exports then take it with what its import made. Left out, exports take only what the import made |
| `open` | A function the editor calls with the file's path when it is double clicked in the Resources window. Without it the file opens as text |
| `import` | A function that makes the files the engine loads from it; see [Importing](#importing) |
| `drop` | A function the editor calls when the file is dropped into a scene view; see [Dropping into a scene](#dropping-into-a-scene) |

Every field but `name` and `extensions` can be left out, and paths are relative to the
project folder. When two plugins have the same extension, the first that loads keeps it.
Imports, thumbnails and drops are for files in the assets folder, which the engine loads
from: a file of the kind outside it shows the kind's icon and opens with `open`, and that
is all.

### Importing

`import(path, output, asset)` turns a file of the kind into files the engine loads, as the
editor turns an FBX model into a GLB. The editor runs it when the project opens, when a
file of the kind is added, changed, renamed or moved, within a second or two, when the
plugin's `version` changes, before every export, and in the
[`ide` command](../editor/command-line.md#ide-write-the-ide-files). It keeps what it imported in
`.doriax/plugin-imports.json`, so a file that did not change is not imported again, unless
the files its import made are gone when the project opens or an export starts. An export or `ide`
also reads the file's bytes, so a change that kept its time is imported again too.

The import writes its files as `output` and an extension more, such as `output .. ".png"`.
`output` is in a folder of its own, and once the import works the editor moves the files
into the import folder, `.doriax/imported`, which mirrors the assets folder, in place of
the ones of the import before. Files named any other way are not the import's. A failed
import, or one whose files can't be put there, leaves the last files that worked, so Play
keeps showing them, and the editor removes them when the file is removed. An export
stops when a file an import made is missing.

The engine finds those files as if they were beside the file, in the editor's Play and in
exports, which ship them there in place of the file, as a GLB ships for its FBX: the
import of `assets/hero.ase` above makes `assets/hero.ase.png`, and the game gets only that.
A file whose import made nothing ships as it is, and so does one of a kind with
`shipSource`. The editor's actions name it `path .. ".png"`, and scenes and
scripts, which name files from the assets folder, `asset .. ".png"`. When the file is
renamed or moved in the editor, what names those files follows it, and when it is
deleted, they are taken out; undoing the deletion sets the textures of scenes and bundles
again, unless they changed since. Exports leave out what a plugin that is turned off or gone
imported. Exports from the [command line](../editor/command-line.md) import too, when they
run the project's plugins; see [Plugins in an export](../editor/command-line.md#plugins-in-an-export).

A kind that needs no other program, as a table of values typed as text that the game
reads as JSON:

```lua
-- a JSON text, with what JSON can't hold as it is written as \u escapes
local function quoted(text)
    return '"' .. text:gsub('[%c"\\]', function(c)
        return string.format("\\u%04x", c:byte())
    end) .. '"'
end

Editor.addAssetType({
    name = "Value Table",
    extensions = ".tsv",
    version = 1,

    -- name<TAB>value lines become one JSON object
    import = function(path, output)
        local source = io.open(Editor.projectPath() .. "/" .. path)
        if not source then
            return "can't read it"
        end
        local values = {}
        for line in source:lines() do
            local name, value = line:gsub("\r$", ""):match("^([^\t]+)\t(.*)$")
            if name then
                values[#values + 1] = quoted(name) .. ": " .. quoted(value)
            end
        end
        source:close()
        local json = io.open(output .. ".json", "w")
        json:write("{" .. table.concat(values, ", ") .. "}\n")
        json:close()
    end,
})
```

`assets/stats.tsv` ships as `assets/stats.tsv.json`, and a script reads it from that path.

An assets folder that is a link, even to a folder of the project, the editor does not
follow: it imports nothing from it, and the Output window says so.

An import that returns a text, or `false`, or raises an error, fails: the Output window
shows why, and the file is imported again when it or the plugin's code changes. An export
stops while an import fails, and while a plugin's C++ part is still building, as its kinds
are not known yet. The editor waits for the import, so it writes its files before it
returns; Lua's `os.execute` runs a program that way.

### Thumbnails

`Editor.setThumbnail(path, image)` gives a file of the plugin's kinds the image the Resources
window shows in place of the kind's icon, usually from its import, as above. `image` is
a file of the project, relative to its folder or absolute, and `nil` removes it.

### Dropping into a scene

A kind with a `drop` function can be dragged from the Resources window into a scene view.
The function makes what the file stands for there, with `Editor.call`, and gets the file's
path and where it was dropped:

| Field | Value |
| --- | --- |
| `drop.sceneId` | The scene's id |
| `drop.sceneType` | `"3d"`, `"2d"` or `"ui"` |
| `drop.position` | The point under the mouse, as `{x, y, z}`: on what is there or on the ground in a 3D scene, at `z` 0 in the others |
| `drop.entity` | The entity under the mouse, or `nil` |
| `drop.asset` | The file's path from the assets folder, as scenes name it |

Several files dropped together each get a call, at the same point.

## Code editor languages

The code editor colors Lua, C++, shaders and CMake files. `Editor.addLanguage(language)`
teaches it the words of another language, for the files a plugin brings, such as those it
compiles into scripts:

```lua
Editor.addLanguage({
    name = "TypeScript",
    extensions = {".ts"},
    keywords = {"import", "from", "export", "class", "const", "let", "new", "return",
        "if", "else", "for", "while", "this", "true", "false", "null"},
    types = {"number", "string", "boolean", "void"},
    lineComment = "//",
    blockComment = {"/*", "*/"},
    longStrings = {"`"},
})
```

| Field | What it is |
| --- | --- |
| `name` | The language's name, which the code editor shows |
| `extensions` | One extension or a list, each with its dot; upper and lower case are the same. One the editor colors itself is an error |
| `keywords`, `types` | Lists of words, in two colors |
| `lineComment` | What starts a comment to the end of the line, as `"//"` or `"#"` |
| `blockComment` | What starts and ends a comment across lines, as `{"/*", "*/"}` |
| `quotes` | The marks of strings on one line, in a text; `"\"'"` when left out |
| `longStrings` | Marks of strings across lines, which the same mark ends, as `` {"`"} `` or `{'"""'}`. A backslash before a mark keeps it in the string |

Every field but `name` and `extensions` can be left out. It colors the files and suggests
its words; completion of the engine's classes stays with Lua and C++. Its files take
breakpoints, which stop where a source map ties them to Lua: see
[Languages made into Lua or C++](../editor/ide-integration.md#languages-made-into-lua-or-c).
When two plugins have the same extension, the first that loads keeps it, and a file open in
the code editor takes a language as its plugin loads or reloads.

### Scripts made from other files

A plugin that compiles a language into Lua or C++ scripts of the project says which file
each script comes from, so the editor sends people to that one:

```lua
Editor.setScriptSource("scripts/*.lua", "ts/*.ts")
```

`Editor.setScriptSource(script, source)` takes a script and the file it is made from, as
paths from the project folder; the header and the source of a C++ script take a call each.
Both paths can have one `*`, or neither has: it stands for the same part of both, of one
character or more, folders included. While the source exists, the ScriptComponent shows the
script with the source's language, as **Box [TypeScript]**, or its extension, as
**Box [ts]**, when no plugin added that language; its button opens the source, and the code
editor opens the script read only, with a button to the source, as a change there would be
lost at the next build. A script open with unsaved changes stays editable until it is saved.
The code editor follows a source that comes or goes within a second.

A script that matches a path and a pattern takes the path, and of two patterns the longer
one. Calling it again with the same script replaces its source, and with no source the script
is its own again. When the plugin stops, so are all its scripts. To build the
scripts before the scene runs them, use [`beforePlay`](#before-play). A source map beside
each Lua script, as TypeScriptToLua writes with `"sourceMap": true`, lets breakpoints go in
the sources: see
[Languages made into Lua or C++](../editor/ide-integration.md#languages-made-into-lua-or-c).

### Script types

A plugin can also make the files of its language scripts of their own, with their Lua or
C++ hidden: they are attached to entities as they are, as logic graphs are, created from
**New Script** and from the **New** menu of the Resources panel, and picked from
**+ Add Script** of the ScriptComponent.

```lua
Editor.addScriptType({
    name = "TypeScript",
    extensions = {".ts"},
    template = "export const properties = []\n\nexport function init(this: any) {\n}\n",
})
Editor.excludeFromExport({"*.ts", "tsconfig.json", "node_modules"})

-- os.execute runs where the editor started, so it goes to the project first
local windows = package.config:sub(1, 1) == "\\"
local build = (windows and 'cd /d "' or 'cd "') .. Editor.projectPath() .. '" && ' ..
    'npx tstl -p tsconfig.json --outDir "' .. Editor.scriptOutputPath() .. '"'

Editor.on("beforePlay", function()
    Editor.run(build, function(output, code)
        if code ~= 0 then
            Editor.error(output)
            Editor.stopPlay("TypeScript did not build")
        end
    end)
end)

Editor.on("beforeExport", function()
    -- an export waits for this function only
    if not os.execute(build) then
        return "TypeScript did not build"
    end
end)
```

`Editor.addScriptType(type)` takes a table:

| Field | What it is |
| --- | --- |
| `name` | The language, shown in the menus and on the ScriptComponent, as **Box [TypeScript]** |
| `extensions` | Its extension, as `".ts"`, or a list of them. Those of the editor's own files, as `.lua`, `.logic` or C++, and those of another script type raise an error, of this plugin or another |
| `template` | Optional: the text of a new script, where `$NAME` is its name |
| `target` | Optional: what the plugin makes of a script, `"lua"` when left out, or `"cpp"`: see [Scripts made into C++](#scripts-made-into-c) |

The engine runs what a script returns, as it does with a Lua script: a table with its
`init` and `properties`. TypeScriptToLua makes `export default` a field named `default` of
that table, where the engine does not look, so a script exports its functions and
properties instead, as the template above does. A declaration file, as `types.d.ts`, is no
script.

The editor runs no compiler: the plugin writes the Lua of each script to
`Editor.scriptOutputPath()`, a folder for each plugin in the project's `.doriax/scripts`, at
the path the script has in the Lua folder, with `.lua`: in a plugin named `TypeScript`,
`ts/Box.ts` runs `.doriax/scripts/TypeScript/ts/Box.lua`. With TypeScriptToLua that is
`rootDir` at the Lua folder and `outDir` at the plugin's folder. While the plugin runs, Play,
Debug and exports read its folder as part of the Lua folder, so `require("ts.util")` finds
its `ts/util.lua`, and so does a library the compiler writes there, such as
`lualib_bundle.lua`. The ScriptComponent takes a script's properties from its Lua, once
it is built: a script attached before, or while its plugin does not run, keeps the ones it
has until then. While no scene plays, the editor looks for new Lua every second, so a
plugin that also builds on `fileCreated` and `fileChanged`, or a compiler watching the
files, fills them in as you work. Scripts have to be in the Lua folder.

In v0.9 all plugins wrote to `.doriax/scripts` itself. A compiler whose settings name that
folder, and not `Editor.scriptOutputPath()`, needs the plugin's folder there now.

An export ships each script as its Lua, under the script's path with `.lua`, even when the
plugin leaves its sources out, and of the other Lua files of the plugin's folder, those the
exported Lua requires by name, as `require("lualib_bundle")`, and those they require in
turn. A file an older build left there ships only when one requires it, and a Lua file of
the project's own of the same name comes first. Two scripts that would be the same Lua, as
`Box.ts` beside `Box.lua` or `Box.logic`, stop the export. A folder the plugin leaves out, as `node_modules`, goes with its
scripts. Renaming or deleting a script in the editor deletes its Lua, which the next build
writes again. A script with no Lua yet, or whose plugin does not run, as in a project not
trusted on this computer, stops Debug, exports and the
[`ide` command](../editor/command-line.md#ide-write-the-ide-files); Play says so in the Output
window and runs the scene without it.

A plugin uses either this or [`setScriptSource`](#scripts-made-from-other-files) for a
language: a script type attaches the sources, and `setScriptSource` keeps the Lua or C++ in
the project, where entities have it.

#### Scripts made into C++

A type with `target = "cpp"` is for a language compiled into C++, as Haxe with Reflaxe/C++.
Its files are attached as C++ scripts, from any folder of the project:

```lua
Editor.addScriptType({
    name = "Haxe",
    extensions = {".hx"},
    target = "cpp",
})
```

The plugin writes a header for each script, and a source beside it unless the header has all
the code, to the same `Editor.scriptOutputPath()`, at the path the script has in the project
folder: in a plugin named `Haxe`, `src/Enemy.hx` runs `.doriax/scripts/Haxe/src/Enemy.h` and
`.doriax/scripts/Haxe/src/Enemy.cpp`.
The header has a class as that of any
[C++ script](creating-scripts.md#c-script-class-scriptbase), outside any namespace, with its
`(doriax::Scene*, doriax::Entity)` constructor and the
[`DPROPERTY`](script-properties.md) lines the ScriptComponent shows, each right before its
member.

The class has the name of the file, so two scripts of a project cannot share one, even in
different folders. What a C++ name cannot have becomes a `_`, one for several together and
none at the ends: `Big - Enemy.hx` has the class `Big_Enemy`. A name that starts with a digit
gets a `_` before it, and a C++ keyword one after it.

While the plugin runs, the output folder is one more
[script directory](cpp-build-setup.md#script-directories) of the project. Play, Debug and
exports, the Xcode ones too, compile every `.cpp` in it, such as a runtime the scripts share,
but for folders named `build` or with a dot first, and find its headers by their path there,
as `#include "hxrt/Runtime.h"`. So a build should make no `main` function, delete the files of
sources that are gone, and write only the ones that changed: a file written again compiles
again.

The rest is as with Lua: `beforePlay` and `beforeExport` run the build, the properties come
from the header once it is there, and a script with no C++ yet stops Debug and exports.
Exports ship the C++, and not the scripts.

## Leaving files out of exports

Exports take every file of the assets and Lua folders. `Editor.excludeFromExport(pattern)`
leaves out the ones a plugin needs only in the editor, such as sources it compiles and its
tools' settings:

```lua
Editor.excludeFromExport({"*.ts", "tsconfig.json", "node_modules"})
```

A pattern without `/` is a name, which leaves out the files and folders of that name in any
folder; one with `/`, as `"tools/data"`, is a path from the project folder, and `"./"` before a
name, as `"./config.json"`, keeps it to the project folder only. A folder takes what is in it,
`*` stands for any part of a name and `?` for one character. It takes one pattern or a list,
all or none: when one of them is wrong, none is added. The patterns hold while the plugin
runs, in the editor and in an export from the
[command line](../editor/command-line.md#plugins-in-an-export). What a plugin imports from a
file left out is left out with it.

## Settings

`Editor.setSetting(name, value, scope)` keeps a value between sessions, and
`Editor.getSetting(name, default, scope)` reads it, or gives the default when the plugin
never set it. A value is a number, a text, a boolean or a table of them, and `nil` removes
it. Each plugin has its own names.

```lua
local spacing = Editor.getSetting("spacing", 2.0)
Editor.setSetting("spacing", spacing + 1)

-- only for this user and computer
Editor.setSetting("lastTool", "brush", "user")
```

| Scope | Kept in | For |
| --- | --- | --- |
| `"project"`, when left out | `plugin-settings.json` in the project folder | Everyone who works on the project: commit it with the project |
| `"user"` | `.doriax/user/plugin-settings.json` | This user on this computer; `.doriax` stays out of version control |

Both are JSON files with the values by plugin, written when a value changes and read again
when another program changes them. One that is not valid JSON, as after a merge with
conflicts, holds the values of every plugin, so the editor never writes over it:
`Editor.setSetting` raises an error until the file is fixed, and the value stays as it was.
They are the editor's, so exports leave them out.

## Gizmos

`Editor.addGizmo(draw)` adds a function that draws over the scene views: lines, texts and
handles the user drags with the mouse. It runs every frame for each view of a scene that
is being edited, not in Play, and uses the `Gizmo` functions:

```lua
local target = {x = 2, y = 0, z = 0}

Editor.addGizmo(function(view)
    if view.type ~= "3d" then
        return
    end
    target = Gizmo.point("target", target, {plane = "xz"})
    Gizmo.line({0, 0, 0}, target)
    Gizmo.text(target, "Target")
end)
```

`view` tells which scene the function draws in:

| Field | Value |
| --- | --- |
| `view.sceneId` | The scene's id, as the editor's actions take it in `scene_id` |
| `view.path` | The scene's file, relative to the project folder; empty if it was never saved |
| `view.type` | `"3d"`, `"2d"` or `"ui"` |
| `view.selected` | A list with the ids of the entities selected in the scene |

| Function | What it does |
| --- | --- |
| `Gizmo.line(from, to, color, width)` | Draws a line between two positions. `width` is in pixels, 1.5 when left out |
| `Gizmo.text(position, text, color)` | Writes a text at a position |
| `Gizmo.point(id, position, options)` | Draws a handle and lets the user drag it. Returns the position, `true` if it moved in this frame and `true` in the frame its drag ended |

A position is in the scene's own space, as a table with `x`, `y` and `z`, or with the three
numbers in order; `z` is 0 when left out. In a UI scene that is pixels, with `y` going down.
A color is a table with `r`, `g`, `b` and `a` from 0 to 1, by name or in order, and `a` is 1
when left out. Gizmos draw over the scene, so an object in front does not hide them.

`Gizmo.point` works like the widgets of a window: it takes the position and returns the new
one, so keep it in a variable that outlives the frame. The `id` tells a plugin's handles
apart, and `options` is a table with any of:

| Option | Value |
| --- | --- |
| `color` | The handle's color |
| `size` | Its radius in pixels, 5 when left out |
| `plane` | Where it moves: `"view"`, the plane that faces the camera, when left out; `"xy"`, `"xz"` or `"yz"` keep the other coordinate as it is |

A handle keeps the mouse to itself, so a click on it selects nothing in the scene, and a
window over the view covers it.

### Dragging with undo

While a handle is dragged, all that the plugin changes in that scene with
[`Editor.call`](#changing-the-project) is one step of the undo history. So a plugin can
apply each movement as it happens, and one undo puts everything back where the drag
started. The Output window names each action once for the drag.

```lua
-- A handle on the entity selected in a 3D view, when it has no parent: the
-- point is in the scene's space, and an entity's position is its parent's.
-- The position comes from the scene each frame, so an undo, or an edit in
-- the Properties window, moves the handle too. Entity ids are the scene's:
-- another scene can have an entity with the same id
Editor.addGizmo(function(view)
    if view.type ~= "3d" or #view.selected ~= 1 then
        return
    end
    local id = view.selected[1]
    local entity = Editor.call("inspect_entity", {scene_id = view.sceneId, entity_id = id})
    if not entity or not entity.transform or entity.transform.parent ~= 0 then
        return
    end
    local position, moved = Gizmo.point("entity" .. id, entity.transform.position, {plane = "xz"})
    if moved then
        Editor.call("set_entity_transform", {scene_id = view.sceneId, entity_id = id, position = position})
    end
end)
```

A gizmo function draws inside the scene views, so one that adds, closes or remakes a scene,
with `create_scene` for instance, ends the gizmos of that frame. Do that from a menu item,
a toolbar button or a context menu item, which run between frames.

## Changing the project

`Editor.call(action, arguments)` runs one of the editor's actions, the same tools that the
[MCP server](../editor/mcp-server.md) offers: listing and inspecting entities, creating,
moving and deleting them, adding components and setting their properties, managing
scenes, and more. The Output window names what a plugin changed. Each change to a scene is
a step of that scene's undo history, so a tool that makes several with one click makes
several steps, except while a [handle is dragged](#dragging-with-undo). Changes to files
go to the history of the project, and its settings, such as the start scene, are written
at once, without an undo.

```lua
local result, message = Editor.call("create_entity", {name = "Spawn", type = "object"})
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

`export_project` runs a whole export, so it can't be called from a draw function, a gizmo,
an import or a `beforeExport` function, where it would run inside itself: call it from a
menu item, a toolbar button or a context menu item.

`Editor.tools()` lists every action with its `name`, `description`, whether it `changes`
the project, its `parameters`, as a JSON schema, and `undo`: `"scene"` for a step of the
scene's undo history, `"project"` for one of the project's, where file changes go, and
`"none"` for what is written at once or changes nothing.

### Many entities at once

A tool for a thousand entities should not call the editor a thousand times, nor leave a
thousand steps to undo. `query_entities` reads them in one call: the ids of the scene's
entities that have every component asked for, and each field as a list with one value per
entity, in the same order. `set_entities_properties` takes such lists back and changes
all of it as one step of the undo history, after checking every entity, field and value:
when one is wrong, nothing changes.

```lua
-- Every selected light at the height of the first one, as one undo step.
-- A position is in its parent's space, so this is for lights with no
-- parent, or with the same one
Editor.addMenuItem("Level Tools/Align Lights", function()
    local lights = Editor.call("query_entities", {
        selected = true,
        components = {"light"},
        fields = {"transform.position"},
    })
    if not lights or lights.count < 2 then
        return
    end
    local positions = lights.fields["transform.position"].values
    for i = 2, #positions do
        positions[i].y = positions[1].y
    end
    local done, message = Editor.call("set_entities_properties", {
        scene_id = lights.scene_id,
        revision = lights.revision,
        entity_ids = lights.entity_ids,
        properties = {{field = "transform.position", values = positions}},
    })
    if not done then
        Editor.warn(message)
    end
end)
```

A field is a component and one of its properties, as `"transform.position"`, with the
names `inspect_component` shows; its component is required of the entities too. Each
entry of `properties` has `values`, one per entity, or `value`, the same for all.
A query fails when an entity lacks one of the properties, so the lists never have gaps,
and it only lists entities the scene was made with, not those a playing scene creates.

`revision` is a text that changes with every command of the editor, in any scene or on
the project's files, with each undo and redo, and when scenes open, close or load again.
Passing the one a query returned refuses the change when anything of that happened in
between, as a renamed image would make the values read before name a file that is gone;
leave it out to change the entities anyway. The change returns the new one.

Values go back as they came: numbers, texts, booleans, and tables with every coordinate
of a vector (`x`, `y`, `z`, and `w` for four) as a number. A vector missing one, or an id
that is not an entity of the scene, cancels the whole change. Lists, such as a mesh's
submeshes, fonts, materials, and shader textures an entity has not set yet are set one entity at a
time, with `set_component_property`.

## Events

`Editor.on(event, callback)` calls the function each time the event happens, while the
plugin runs. A plugin can give one event several functions, and an event name the editor
does not have raises an error.

```lua
Editor.on("fileChanged", function(path)
    if path:match("%.lua$") then
        print("Script changed: " .. path)
    end
end)
```

| Event | Arguments | When |
| --- | --- | --- |
| `fileCreated` | path | A file appears in the project folder |
| `fileChanged` | path | A file's contents change |
| `fileDeleted` | path | A file goes away |
| `fileRenamed` | old path, new path | A file is renamed or moved within the project |
| `sceneOpened` | path | A scene opens in the editor |
| `sceneSaved` | path | A scene's file is written |
| `sceneClosed` | path | A scene closes |
| `beforePlay` | scene path, mode | **Play** or **Debug** is about to start, once the code editors saved, and waits for the function and the programs it starts; it can [stop it](#before-play) |
| `playStarted` | scene path | A scene starts playing in the editor |
| `playStopped` | scene path | That scene stops |
| `beforeExport` | folder, kind | An export is about to start, and waits for the function, which can [stop it](#stopping-an-export) |
| `afterExport` | folder, kind | An export finished without errors |
| `projectClosed` | | The project closes, or the editor quits |

File and scene paths are relative to the project folder and use `/`. A scene that was never
saved has no path: it raises no `sceneOpened` or `sceneClosed`, and the Play events give it
an empty one. For the export events, `folder` is the destination as it was chosen for the
export, with `/`, and `kind` is `source`, `desktop` or `web`. For `beforePlay`, `mode` is
`play` or `debug`.

The file events cover every file of the project folder, whatever changed it: the Code Editor,
the Resources panel, another program or Git. Hidden files and folders, such as `.doriax` and
`.git`, are left out. While a plugin waits for file events, the editor compares the project
folder with how it was a second before, on a thread of its own. So the changes of that second
arrive together, by path rather than in the order they were made, and only their result
counts: a file changed twice raises one `fileChanged`, and one created and deleted again
raises nothing. A file counts as renamed when it keeps its modification time and either its
name or its folder, and no other file of that second fits the same way; otherwise it arrives
as deleted and created. A folder the editor can't read, for a moment or for good, keeps the
files it had until it can be read again, so losing access raises nothing. A file the plugin writes
raises events too, so a plugin that writes files when files change should leave its own out.

Events run on the editor's main thread between frames. One raised while a function runs, such
as a scene the plugin saves with `Editor.call`, waits for the next frame, and those still
waiting when the project closes run before `projectClosed`. `beforeExport` runs at once
instead, before the export imports the files of [asset types](#importing), so a plugin can
write files the export then imports and takes. The export waits for the function only: a
program it starts with `Editor.run` runs beside the export, so make what the export needs
with a program the function waits for, such as Lua's `os.execute`. Exports from the
[command line](../editor/command-line.md) run them too when they run the project's plugins:
`beforeExport`, and once the export ends `sceneSaved` for the scenes it saved, `afterExport`
when it worked, and `projectClosed`; see [Plugins in an export](../editor/command-line.md#plugins-in-an-export).

### Stopping an export

A `beforeExport` function that returns a text, or `false`, or raises an error, stops the
export before it writes anything. The text is the error the Export window and the Output
window show, after the plugin's name:

```lua
Editor.on("beforeExport", function(folder, kind)
    local credits = io.open(Editor.projectPath() .. "/assets/credits.txt")
    if not credits then
        return "assets/credits.txt is missing"
    end
    credits:close()
end)
```

A plugin whose editor part did not start stops exports too, as its imports and checks
would be missing: an error in `main.lua`, C++ that did not build, or an exception while it
started. Fix it, or turn the plugin off in **Project Settings → Plugins**.

### Before Play

`beforePlay` runs when **Play** or **Debug** starts, after the code editors save and before
the scene loads its scripts. It is where a plugin builds what the scene runs, such as Lua made
from another language. Unlike exports, Play waits for the programs the function starts with
[`Editor.run`](#running-programs), and for the ones their functions start, while the footer
names the program. The scene starts once they all ended:

```lua
Editor.on("beforePlay", function(scene, mode)
    Editor.run("npx tstl -p tsconfig.json", function(output, code)
        if code ~= 0 then
            Editor.error(output)
            Editor.stopPlay("TypeScript did not build")
        end
    end)
end)
```

A function that returns a text, or `false`, or raises an error, stops Play before it starts,
as for [exports](#stopping-an-export). So does a plugin whose C++ editor part is still
building, as when the project just opened: its `beforePlay` would be missed. One whose
editor part did not start is said in the Output window, and Play goes on without it. A program's function can't return one, as the function
that started it has ended: it calls `Editor.stopPlay(reason)`, which stops Play, with the
reason in the Output window, and the programs it still waits for. **Stop** while Play waits
stops them too, and their functions are not called. `Editor.stopPlay` also stops a scene that
plays, or runs with the debugger, and returns `false` when none does.

The [`ide` command](../editor/command-line.md#ide-write-the-ide-files), which an IDE runs
before it builds the project, calls `beforePlay` too, with the start scene and `play`, and no
`playStarted` after it.

`main.lua` runs when the project opens, so there is no event for that, and what happened
before it ran raises none: `Editor.call("get_project_summary")` lists the scenes already open.

## Running programs

`Editor.run(command, callback, options)` starts a program and returns at once, so the editor
keeps working while the program runs. When it ends, the function gets what the program wrote
and its exit code. Use it for tools that take time, written in any language: a code
generator, an asset converter, a build script.

```lua
Editor.on("fileChanged", function(path)
    if not path:match("^data/.*%.json$") then
        return
    end
    Editor.run({"python3", "tools/make_tables.py", path}, function(output, code)
        if code ~= 0 then
            Editor.error("make_tables failed:\n" .. output)
        end
    end)
end)
```

The command is a list with the program and then its arguments, each one given to the
program as it is: a path with spaces or quotes needs no care. Prefer it whenever a part of
the command comes from a file name or from what the user typed. On Windows the program of
a list runs as it is, so it names an `.exe`: a script such as `npm`, which is `npm.cmd`,
runs as a string. A string is a command for the system's shell, `/bin/sh` on Linux and
macOS and `cmd.exe` on Windows, with its pipes and redirections:

```lua
Editor.run("git log --oneline | head -5", function(output)
    print(output)
end)
```

Both run in the project folder. `output` is the text the program wrote, with its errors in
the same text, and `code` is its exit code, `0` for a program that worked by convention. A
program the system does not find has a code too, the one a shell gives: `127` on Linux and macOS,
`9009` for a command on Windows. `code` is `-1` when no program started at all, as for a
list whose program Windows does not find, and when it did not end by itself.

`options` is a table, and both of its values are optional:

| Option | What it does |
| --- | --- |
| `folder` | The folder the command runs in, relative to the project folder or absolute. It has to exist |
| `onLine` | A function called with each line as the program writes it, to show progress |

```lua
local progress = ""

local build = Editor.run({"cmake", "--build", "build"}, function(output, code)
    progress = code == 0 and "Done" or "Failed"
end, {folder = "tools/packer", onLine = function(line)
    progress = line
end})
```

`Editor.run` returns a number for the program, and `Editor.cancel(number)` stops it, with
the programs it started. It returns `true` when the program was still running, and its
function is not called then. A program still running when its plugin reloads or the project
closes is stopped the same way. Play waits for the programs [`beforePlay`](#before-play)
starts, and an export from the command line for the programs its events start; see
[Plugins in an export](../editor/command-line.md#plugins-in-an-export).
For a program that runs for long, `output` keeps the last 8 MB it wrote; `onLine` gets
every line.

Like events, these functions run on the editor's main thread between frames. Lua's own
`io.popen` and `os.execute` run programs too, but the editor waits for them, so keep them
for commands that end at once.

## C++ editor parts

!!! warning "Experimental"
    The C++ interface can change between editor versions, and a plugin may need changes
    to build with a later one.

The `editor` folder can hold C++ sources beside `main.lua` or in its place. The editor
builds them into a library with the project's C++ build tools, the ones Play uses for C++
scripts, and loads it. Everything above exists in C++ with the same names:

```
plugins/LevelTools/
├── doriax-plugin.yaml
└── editor/
    ├── main.cpp
    └── plugin.cmake    ← more for the build (optional)
```

```cpp
// plugins/LevelTools/editor/main.cpp
#include "DoriaxEditor.h"

using namespace doriax_editor;

static int count = 5;
static float spacing = 2.0f;

DORIAX_EDITOR_PLUGIN() {
    Editor::addMenuItem("Level Tools/Report Scene", [] {
        Editor::Result summary = Editor::call("get_project_summary");
        Editor::log("Selected scene: " + std::to_string(summary.data["selected_scene_id"].asInt()));
    });

    Editor::addWindow("Level Tools", [] {
        UI::inputInt("Count", count);
        UI::inputFloat("Spacing", spacing);
        if (UI::button("Place Boxes")) {
            for (int i = 0; i < count; i++) {
                Value box;
                box["name"] = "Box";
                box["type"] = "box";
                box["position"]["x"] = i * spacing;
                Editor::call("create_entity", box);
            }
        }
    }, true);
}
```

The code after `DORIAX_EDITOR_PLUGIN()` runs when the plugin loads, as `main.lua` does. The
build takes every `.c`, `.cc`, `.cpp` and `.cxx` file of the folder and its subfolders, the
`.c` ones as C and the others as C++17, starts when the project opens and again when a source or a header is saved, and
writes its progress and errors to the Output window. The Lua parts and the rest of the
editor work meanwhile. An `editor/plugin.cmake` is included in that build, with the library's
target in `DORIAX_EDITOR_TARGET`, to add include folders or link libraries of the computer.

`DoriaxEditor.h` and the C header it wraps, `doriax_editor.h`, are written to
`.doriax/editor-api` of the project when it has a C++ editor part: point your IDE there, and
read them for every function. What differs from Lua:

| In Lua | In C++ |
| --- | --- |
| A function raises an error | It throws an exception. One that leaves a function of the plugin, or the code after `DORIAX_EDITOR_PLUGIN()`, goes to the Output window, as a Lua error does |
| `UI` and `Gizmo` functions raise an error outside a window's or a gizmo's draw | They do nothing there |
| Widgets return the new value | They take the value by reference and return `true` when it changed |
| `UI.combo` counts from 1 | `UI::combo` counts from 0 |
| Tables for arguments and results | `Value`: `value["name"]`, `value[0]`, `asString()`, `asInt()`, `asNumber()`, `asBool()`, `size()`, `push()` |
| `Editor.call` returns the data and a message, and raises an error for wrong arguments or with no project open | It returns a `Result` with `ok`, `busy`, `data` and `message`, and never throws: wrong arguments give `ok` false and the reason in `message` |
| Positions and colors are tables | `Gizmo::Vec3{x, y, z}` and `Gizmo::Color{r, g, b, a}`, where `a` is 1 when left out |
| `context` is a table | `Editor::Context`, with `sceneId`, `entities` and `files` |
| `Editor.addAssetType({...})` | `Editor::addAssetType(type)` with an `Editor::AssetType`, whose `importFile` is `import` and throws to fail |
| `Editor.addLanguage({...})` | `Editor::addLanguage(language)` with an `Editor::Language`, whose `blockComment` is `blockCommentStart` and `blockCommentEnd` |
| `Editor.addInspector(title, draw, {components = ...})` | `Editor::addInspector(title, draw, {"transform"})` |
| `Editor.getSetting(name, default, "user")` | `Editor::getSetting(name, fallback, true)` returns a `Value` |
| `Gizmo.point` returns the position and two booleans | `Gizmo::point(id, position, options)` moves `position` and returns a `Gizmo::Drag` with `changed` and `released` |
| `Editor.setThumbnail(path)` removes the image | `Editor::setThumbnail(path)` does too |
| A `beforeExport` function returns a text | `Editor::onBeforeExport` takes a function that returns the text, empty to go on |
| A `beforePlay` function returns a text | `Editor::onBeforePlay` takes a function of the scene and the mode that returns the text, empty to go on |
| `Editor.addMenuItem(path, callback, {shortcut = "Ctrl+Shift+B"})` | `Editor::addMenuItem(path, callback, "Ctrl+Shift+B")` |
| `Editor.addScriptType({...})` | `Editor::addScriptType(type)` with an `Editor::ScriptType`, whose `template` is `templateText` |

The editor's own classes and the engine's headers are not part of it: a C++ editor part
reaches the project only through `Editor::call`, as Lua does, so its changes are undone as
[those of Lua](#changing-the-project): a scene's by the scene's history, files by the
project's, and settings not at all.
It can use any C++ library, and a plugin with both languages shares its menu.

A C++ editor part is native code inside the editor, so a fault in it closes the editor, with
unsaved work. Save before trying new code. The editor's log file then names the plugin that
was running, and a plugin whose library closed the editor while it started stays off the
next time the project opens, until one of its sources is saved or **Project → Reload
Plugins** runs.

## Other functions

| Function | What it does |
| --- | --- |
| `Editor.log(...)`, `print(...)` | Writes to the Output window, with the plugin's name |
| `Editor.warn(...)`, `Editor.error(...)` | The same, as a warning or an error |
| `Editor.pluginName()` | The plugin's name |
| `Editor.pluginPath()` | The plugin's folder |
| `Editor.projectPath()` | The project's folder |
| `Editor.isHeadless()` | `true` on the command line, which has no windows: in an [export](../editor/command-line.md#plugins-in-an-export), in [`debug`](../editor/command-line.md#debug-debug-from-an-ide) and in [`ide`](../editor/command-line.md#ide-write-the-ide-files) |
| `Editor.scriptOutputPath()` | Where the plugin writes the Lua or C++ of its [script types](#script-types) |

## Errors

An error in `main.lua` or in a menu item goes to the Output window with its traceback.
What `main.lua` added before the error stays, and its windows that were open and that it did
not add again show the error in their place. A window whose `draw` fails shows the error in
its place too, and stops drawing until the script is fixed and saved.
