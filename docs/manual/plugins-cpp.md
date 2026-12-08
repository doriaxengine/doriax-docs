---
description: The cpp part of a plugin - C++ that every build compiles in, from the editor's Play to Desktop, Web, Android and Apple exports, called from Lua and C++ through NativePlugin.
---

# C++ Plugins

The `cpp` part of a [plugin](plugins.md) is C++ that every build compiles in: the editor's
Play, Desktop and Web exports, and the Android and Apple builds of Source Code exports. Its
plugin class is called through [`NativePlugin`](../reference/classes/nativeplugin.md) like
any other part, so Lua scripts reach C++ code without a C++ script of their own.

Use it for desktop SDKs, like Steamworks or Discord, a C or C++ library the game needs,
or code you want to share between projects as one folder.

## The cpp folder

```
plugins/Steam/
├── doriax-plugin.yaml
└── cpp/
    ├── SteamPlugin.h
    ├── SteamPlugin.cpp
    ├── plugin.cmake          ← links libraries, sets definitions (optional)
    ├── sdk/                  ← headers of a library (optional)
    └── bin/
        ├── windows/          ← steam_api64.dll
        ├── linux/            ← libsteam_api.so
        └── macos/            ← libsteam_api.dylib
```

Every `.cpp`, `.cc`, `.cxx` and `.c` file under `cpp`, in any folder, is compiled, and on
Apple platforms every `.m` and `.mm` file too. Headers stay where they are: the plugin's
files include each other by their paths relative to one another, and the engine's
headers as C++ scripts do.

## The cpp section

```yaml
name: Steam
cpp:
  class: SteamPlugin
  platforms: [windows, linux, macos]
```

| Key | Required | Meaning |
| --- | --- | --- |
| `cpp.class` | No | The `doriax::Plugin` subclass, with its namespace if it has one. Leave it out for a part that only compiles code |
| `cpp.header` | No | Its header, relative to the `cpp` folder. Defaults to the class name with `.h` |
| `cpp.platforms` | No | Where the part builds: `windows`, `linux`, `macos`, `ios`, `android` and `web`. Everywhere when left out |

On a platform the part doesn't build for, neither its sources nor its class are in the
build. Where a plugin has its own part for a platform, like an `android` part, that part
answers and the C++ class isn't created; see [One name on every platform](plugins.md#one-name-on-every-platform).

## The plugin class

The class extends `doriax::Plugin` and adds the methods scripts can call with
`addMethod`, usually in its constructor:

```cpp
// plugins/Steam/cpp/SteamPlugin.h
#pragma once

#include "NativePlugin.h"
#include <string>

class SteamPlugin : public doriax::Plugin {
public:
    SteamPlugin();

    void onCreate() override;
    void onUpdate() override;
    void onDestroy() override;

private:
    bool unlock(const std::string& achievement);
    std::string playerName() const;
};
```

```cpp
// plugins/Steam/cpp/SteamPlugin.cpp
#include "SteamPlugin.h"
#include "sdk/steam_api.h"

SteamPlugin::SteamPlugin() {
    addMethod("unlock", &SteamPlugin::unlock);
    addMethod("playerName", &SteamPlugin::playerName);
    addMethod("isRunning", []() { return SteamAPI_IsSteamRunning(); });
}

void SteamPlugin::onCreate() {
    if (!SteamAPI_Init()) emit("failed", "Steam is not running");
}

void SteamPlugin::onUpdate() {
    SteamAPI_RunCallbacks();
}

void SteamPlugin::onDestroy() {
    SteamAPI_Shutdown();
}

bool SteamPlugin::unlock(const std::string& achievement) {
    return SteamUserStats()->SetAchievement(achievement.c_str()) && SteamUserStats()->StoreStats();
}

std::string SteamPlugin::playerName() const {
    return SteamFriends()->GetPersonaName();
}
```

`addMethod` takes a member function of the class, const or not, a lambda or a function:

- **Parameters** are `bool`, integer types, `float`, `double`, `std::string` (by value or
  `const` reference) and `PluginValue`. A single `const std::vector<PluginValue>&` takes any
  number of values.
- **Results** are `void`, `bool`, numbers, `std::string`, `const char*` and `PluginValue`.
- **Several methods with one name** are overloads: the one whose parameters fit the values
  best runs, as described in [Values](plugins.md#values), and one with a fixed list of
  parameters before one that takes any number.

```cpp
addMethod("describe", [](long long value) { return "integer " + std::to_string(value); });
addMethod("describe", [](const std::string& value) { return "string " + value; });
addMethod("count", [](const std::vector<doriax::PluginValue>& values) { return static_cast<int>(values.size()); });
```

`emit(event, values...)` sends an [event](plugins.md#events), from any thread. Methods
run on the engine thread, and `NativePlugin.call` must come from it too.

A plugin can also carry [multiplayer](multiplayer.md#transports) over its SDK, like the
relays of Steam.

An exception a method throws is caught and logged, and the call returns nil, except on
the web: Emscripten builds have no C++ exception support, so a `throw` there ends the
program.

### Lifecycle

| Method | When |
| --- | --- |
| `onCreate()` | The class was registered: in Play when it starts, in exports before `main.lua` and `init()` run. `getName()` works from here on |
| `onUpdate()` | Every frame, before the scripts update, for SDKs that need a regular call. It goes on while the app is paused, as long as frames run; the editor stops them soon after Play pauses |
| `onPause()` / `onResume()` | The app was paused or resumed, as `Engine::onPause` and `onResume`; in the editor, Play was paused or resumed |
| `onDestroy()` | Play stopped, or the app is closing |

In the editor, an exception or a crash in one of them is logged and stops Play. An exported
app ends there, as with any C++ code.

## Building

### In the editor

Play builds the `cpp` parts of plugins that build for the editor's platform into the
project's script library, so it needs the same [build tools](cpp-build-setup.md) as C++
scripts, also in a project with Lua scripts only. Errors appear in the Output window like
those of scripts. The generated `CMakeLists.txt` names no folder of this computer: a
library plugin's comes from `.doriax/LocalPaths.cmake`, as `DORIAX_PLUGIN_<Name>_DIR`.

### plugin.cmake

A `plugin.cmake` in the `cpp` folder is included by the CMake builds once the target
exists, like a project's [`ProjectBuild.cmake`](cpp-build-setup.md#customizing-the-build).
`DORIAX_TARGET` is the target and `DORIAX_PLUGIN_DIR` the `cpp` folder:

```cmake
# plugins/Steam/cpp/plugin.cmake
target_include_directories(${DORIAX_TARGET} PRIVATE "${DORIAX_PLUGIN_DIR}/sdk")
if(WIN32)
    target_link_libraries(${DORIAX_TARGET} PRIVATE "${DORIAX_PLUGIN_DIR}/sdk/lib/steam_api64.lib")
elseif(APPLE)
    target_link_libraries(${DORIAX_TARGET} PRIVATE "${DORIAX_PLUGIN_DIR}/bin/macos/libsteam_api.dylib")
else()
    target_link_libraries(${DORIAX_TARGET} PRIVATE "${DORIAX_PLUGIN_DIR}/bin/linux/libsteam_api.so")
endif()
```

It runs only on the platforms the part builds for. The Xcode workspace of Source Code
exports is no CMake build, so `plugin.cmake` doesn't apply there and the export warns; an
[`ios` or `macos` part](plugins-apple.md) adds frameworks and libraries to Xcode.

### Libraries the game loads

Shared libraries in `cpp/bin/windows`, `cpp/bin/linux` and `cpp/bin/macos` go next to
the executable of that platform:

- **Play** copies them next to the script library it loads, which looks for them there.
- **Debug Scene** copies them next to the program it builds.
- **Desktop exports** copy them next to the executable.
- **CMake builds of Source Code exports** copy them next to the executable after it
  links, and on Linux and macOS add the executable's folder to its library search path.
  In the macOS app that CMake's Xcode generator builds, `-p macos-xcode`, each `.dylib`
  is then signed with the identity Xcode signs the app with, as Xcode refuses an app with
  unsigned code in it.

A Linux library needs its soname, as SDKs ship them, so the executable asks for it by name
rather than by the path it was linked from.

## In C++ scripts

C++ scripts call plugins through `NativePlugin::call` like Lua does, or take the object
itself to call it directly:

```cpp
#include "NativePlugin.h"
#include "plugins/Steam/cpp/SteamPlugin.h"

if (auto* steam = dynamic_cast<SteamPlugin*>(NativePlugin::getPlugin("Steam"))) {
    // a plain C++ call
}
```

That include path is the plugin's place in the project. A plugin of the
[plugin library](plugins.md#the-plugin-library) has none, since every computer keeps it
elsewhere, so C++ scripts reach it through `NativePlugin::call`.

`NativePlugin::addPlugin<MyPlugin>(name)` adds a plugin class from code at any time; the
generated code of a build adds those of the plugin folders this way. Where a platform part
answers by that name, the class isn't even constructed, so its constructor can open an SDK.
