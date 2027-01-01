---
description: The Project Settings dialog — application identity, canvas, window, directories, build, and per-platform export settings in the Doriax editor.
---

# Project Settings

**Project → Project Settings** holds everything the project itself carries: how the game
is identified, how its canvas and window are set up, which folders it reads from, and
what each platform adds on top of that. Every value on this dialog is saved in
`project.yaml` and travels with the project in version control.

Machine-specific settings — the compiler, the CMake and Emscripten paths, the default
export folder — are **not** here. They live in [Editor Settings](editor-settings.md).

The dialog is a modal with eight tabs and an **OK** / **Cancel** footer: nothing is
written until you press OK. Settings that differ from their default show a small
restore arrow next to the label; click it to put the default back. Hover the **(?)**
marker at the end of a row for the setting's description.

## General

![The General tab of Project Settings](../assets/screenshots/project-settings-general.png)

### Project

| Setting | Effect |
| --- | --- |
| **Project Name** | The project's name. Also the default application name, window title, and the identifier the exported executable and CMake target are named after |
| **Start Scene** | Scene the exported game loads at launch. Only saved scenes can be chosen |
| **Version Control Files** | Enabled. Keeps `.gitignore` and `.gitattributes` written at the project root, so the editor's working directory, your machine's build settings and each developer's own layout stay out of the repository. In a Git repository, it also shows the branch in the footer and marks changed lines in the Code Editor |

The Export Window shows the same **Start Scene** and writes back to this setting, so the
two never disagree.

**Version Control Files** refreshes both files whenever the project is saved, and never
replaces one the editor did not generate — see [Version Control](version-control.md). It
also turns on the [Git status](version-control.md#git-in-the-editor) the editor shows.

### Splash Screen

Turn on **Enabled** to show a logo while the first scene loads. Press **OK**, then
**Play** to preview it. The splash works without a separate UI scene. If you also
choose a [Loading Scene](#loading), the splash handles startup and the loading scene
handles later transitions.

| Setting | Default | Effect |
| --- | --- | --- |
| **Enabled** | Off | Shows the splash in Play and exported games |
| **Logo** | `< Default >` | Uses the Doriax logo. Choose **Browse** to select a custom image or **Clear** to restore the default. The editor embeds a copy with the longest side limited to 1024 pixels |
| **Background** | `#101010` | Solid color behind the logo, including any bars around the game |
| **Minimum Duration** | `1.5 s` | Earliest time the fade-out can begin, measured from the start of the splash |
| **Fade In** | `0.3 s` | Time for the logo to appear over the background, included in the minimum duration |
| **Fade Out** | `0.4 s` | Time to reveal the game after the first scene is ready and the minimum duration has elapsed |

With the defaults, a scene that loads in half a second becomes fully visible after
about 1.9 seconds. A slower load keeps the splash up longer. On the
[Web](../building/html5.md#page-customization), the initial download counts toward
the minimum duration.

Turn **Enabled** off to keep your choices for later. The export omits the embedded
logo and splash settings and compiles out the splash code with `DORIAX_NO_SPLASH`.
An image you placed in the project's assets directory still follows the usual
[export rules](export.md).

### Loading

These settings control how `SceneManager::loadScene` switches scenes. The loading
scene can also cover startup when the [Splash Screen](#splash-screen) is off.

| Setting | Default | Effect |
| --- | --- | --- |
| **Loading Scene** | None | UI scene shown during a transition until the new scene has loaded. Only saved scenes can be chosen |
| **Loading Delay** | `0 s` | How long the loading scene covers the old scene before it is replaced: time for a fade in and for a click sound to finish |
| **Loading Timeout** | `5 s` | How long a load waits without progress before it gives up |
| **Async Loading** | On | Exported games load textures, sounds and the models of scenes and bundles on worker threads, so the game keeps running and the loading scene keeps animating. The editor always loads this way. Web builds without thread support load a few files per frame on the main thread instead. Turned off, the game stops while each file loads. Projects from v0.8.5 keep it off until you turn it on |

With **Async Loading** on and no loading scene or splash screen, the new scene is on screen
while it loads, and its objects appear as they become ready.

See [Loading screens](../manual/threading-and-async-loading.md#loading-screens) for how a
transition runs and how the loading scene can animate its progress and fade out.

### Application

One identity, shared by every platform. Each platform section can override any of these
four values; leaving an override empty inherits from here.

| Setting | Default | Used for |
| --- | --- | --- |
| **Name** | The project name | The name every platform shows to the player |
| **Identifier** | `com.yourcompany.project` | Reverse-DNS id behind the Apple bundle identifiers, the Android package name, and the [web saves](../reference/classes/system.md#persistent-keyvalue-storage). Also names the [folder of the desktop saves](../reference/classes/system.md#getuserdatapath). A change after publishing leaves the players' saves behind |
| **Version** | `1.0` | The version shown to the player |
| **Build** | `1` | Apple build number and Android version code. Increase it for every release |

Because each platform has its own rules for these fields, the editor validates as you
type and reshapes the value at export:

| Field | Accepted here | Reshaped to |
| --- | --- | --- |
| **Identifier** | Letters and digits between dots, e.g. `com.company.game` | Apple `CFBundleIdentifier`, Android `applicationId` |
| **Version** | Up to three numbers from 0 to 65535, e.g. `1.0` | Apple takes at most three parts; Windows pads to four (`1.0` → `1.0.0.0`) |
| **Build** | A whole number | Apple `CFBundleVersion`, Android `versionCode` |

!!! note "The executable name comes from the project name"
    **Name** is the display name. The exported binary, the CMake target, and the
    Windows `InternalName`/`OriginalFilename` are derived from the **project name**
    instead, so renaming the application does not rename the executable.

## Canvas

| Setting | Effect |
| --- | --- |
| **Canvas Width / Height** | The design resolution the scene is authored against |
| **Scaling Mode** | How that canvas maps to the real screen. A live preview under the dropdown shows the result |
| **Texture Strategy** | Whether non-power-of-two textures are scaled to a power of two (Resize) or kept as they are (None, the default). Only very old GPUs need Resize. A project saved with the former Fit opens with Resize. The editor applies a change when the project is reopened |
| **Vulkan Upload Budget (MiB)** | Uploads per in-flight frame, from 16 to 256 MiB, new textures and meshes included. The default of 32 reserves 64 MiB total. Restart the editor with this project to apply a change. Exports use the saved value at startup. See [Vulkan upload memory](../manual/compute-shaders.md#vulkan-upload-memory). |
| **Anisotropic Filtering** | Samples taken by textures with the **Linear Mipmap Anisotropic** filter, which terrain maps use by default: Off, 2x, 4x (the default), 8x or 16x. More keeps the ground sharp at low angles and costs GPU time. The editor applies a change when the project is reopened |

See [Multiple Resolutions](../manual/multiple-resolutions.md) for what each scaling mode
does at runtime.

## Window

Controls the OS window desktop builds create at startup.

![The Window tab of Project Settings](../assets/screenshots/project-settings-window.png)

| Setting | Default | Effect |
| --- | --- | --- |
| **Window Mode** | Windowed | Initial window state: `Windowed`, `Maximized`, or `Fullscreen` |
| **Window Width / Height** | Canvas size | Initial window size in pixels, and the size restored when leaving fullscreen |
| **Window Resizable** | Enabled | Whether the player can resize the window |
| **Window Title** | Project name | Title-bar text; leave empty to use the project name |
| **Icon** | None | Application icon for Windows and Linux builds. Square PNG, 256×256 or larger recommended |
| **VSync** | Enabled | Synchronize Play mode and supported desktop builds to the display refresh rate |

The **Icon** is the desktop icon on Windows and Linux: it is embedded into the Windows
executable and used as the window and taskbar icon on both. Apple *bundle* icons, also
the one of the macOS dock, and Android launcher icons are separate settings on the
[Platforms](#platforms) tab. A file inside the project is stored as a project-relative
path, so the setting survives moving the project folder.

See [Project Workflow — VSync](project-workflow.md#vsync) and
[Window](project-workflow.md#window) for the per-backend behavior tables, and
[Editor Settings](editor-settings.md#general) for the editor window's own VSync.

## Text Styles

Looks that the [rich texts](../manual/rich-text.md#named-styles) of the whole project share. Each
row has a **Name** and the **Tags** it stands for: a style `item` with `[b][color=gold]` makes
`[style=item]Old Sword[/style]` bold and golden in every text. **Add Style** adds a row and the
trash button removes one. Open scenes follow the change as soon as you press **OK**.

## Input

![The Input tab of Project Settings, with the actions Jump and MoveX](../assets/screenshots/project-settings-input.png)

The [input actions](../manual/input.md#input-actions) of the project: names such as `Jump` that
scripts and [logic graphs](logic-graphs.md) ask for, whatever the device. **Add Action** adds one,
and **Add Input** gives it a key, a mouse button, or a button or axis of a gamepad, from a list
with a search. **Opposite** makes an input count the other way, as the key that goes left does in
`MoveX`. Play and exported projects start with these inputs, which a script can change while the
project runs.

## Directories

![The Directories tab of Project Settings](../assets/screenshots/project-settings-directories.png)

| Setting | Effect |
| --- | --- |
| **Native Resource Pack** | Experimental. Packs exported assets and Lua files into one `resources.pak` for Desktop exports and Android builds made from Source Code exports |
| **Compress Images** | Exports the PNG, BMP, TGA and PSD images as WebP, for a smaller download. See [Compressed images](export.md#compressed-images) |
| **Image Quality** | 100, the default, keeps every pixel of the compressed images; lower is smaller |
| **Assets Directory** | Root for textures, models, sounds and fonts — what `asset://` and every plain relative path resolve against |
| **Lua Directory** | Root for Lua script entries and the data files they read — what `lua://` resolves against |
| **Terrain Maps Directory** | Folder inside the assets directory where the [Terrain Editor](terrain-editor.md#maps) writes the maps it paints, `terrain_maps` by default. Changing it moves the editor's maps to the new folder, rewrites their references and clears the undo history of the scenes |
| **Script Directories** | Extra C++ include *and* compile roots for the build |

The assets and Lua directories are the project folder or a folder in it: one outside it, a
hidden one, or one a link leads out of, is refused, here and in `project.yaml`, where it
keeps the project from opening. Asset and
Lua references are stored relative to those two roots, so changing one migrates the whole
project in a single step — see
[Assets and Lua directories](project-workflow.md#assets-and-lua-directories). Script
directories are about the C++ build rather than what the running game reads; see
[C++ Build Setup → Script directories](../manual/cpp-build-setup.md#script-directories).

The native resource pack has runtime restrictions — packed entries are read through
`Data`, not `File` — described in
[Export Window → Native resource pack](export.md#native-resource-pack).

## Build

![The Build tab of Project Settings](../assets/screenshots/project-settings-build.png)

The tab has two sections: **General**, open by default, holds the settings below, and
**Capacities** is described [further down](#capacities).

| Setting | Default | Effect |
| --- | --- | --- |
| **2D Physics** | On | Builds Box2D into exported games |
| **3D Physics** | On | Builds Jolt into exported games |
| **Lua** | On | Builds [Lua](#lua) into exported games |
| **C++ Standard** | `C++17` | Language standard the project's C++ scripts are compiled with, in Play and in exported games |
| **Logic Graphs** | `Lua` | What [logic graphs](logic-graphs.md#lua-or-c) are written as: Lua, or C++ compiled with the C++ scripts. A graph can set its own in its window |

The standard belongs to the project rather than to your machine — a script using
`consteval` needs C++20 wherever it is built — so it is saved in `project.yaml` and
travels with the project. Play and export both compile scripts with it, and an export
compiles the engine with it too.

Which compilers can *satisfy* it is machine-specific: pick one under
[Editor Settings → Desktop](editor-settings.md#desktop). C++17 works anywhere the editor
runs; C++20 and C++23 need a recent MSVC, GCC or Clang.

!!! note "The generated `CMakeLists.txt` follows this setting"
    `CMAKE_CXX_STANDARD` in the generated project comes from here, so there is nothing to
    change by hand — and any edit is overwritten on the next Play or Save. See [C++ Build
    Setup → Customizing the build](../manual/cpp-build-setup.md#customizing-the-build).

### Physics backends

Turn off a backend the game never uses and the export leaves it out — its library, its
bodies and joints, and their C++ and Lua API — for a smaller build that compiles faster,
which matters most on Web and mobile. Desktop, Web and Source Code exports all honor it,
including the generated Xcode and Android Studio projects.

Play is not affected: the editor always runs with both backends, so a scene can still
hold a body the export will drop. The export warns when it does, naming the scenes, and
the exported game runs without those bodies and joints. A C++ script that includes
`Body2D.h` or `Body3D.h` stops the export build with an error naming this setting; code
that must build either way can test `DORIAX_PHYSICS_2D` and `DORIAX_PHYSICS_3D`, which are
only defined for an enabled backend. For picking and line-of-sight without any physics, cast against mesh
bounds with [`RayFilter::BOUNDS`](../reference/classes/ray.md#rayfilter).

### Lua

Turn it off in a project whose scripts are all C++, and the export leaves out Lua, its API
and every Lua file, those of plugins included. The Web build of a nearly empty project goes
from 11.6 MB to 6.6 MB, or from 3.0 MB to 2.2 MB compressed.

Play always runs Lua. The export warns when a scene uses a Lua script, or a logic graph
written as Lua, and the exported game runs without them; set **Logic Graphs** to C++ to
keep the graphs. A C++ script that includes `LuaBinding.h` stops the export build with an
error naming this setting; code that must build either way can test `DORIAX_LUA`.

### Capacities

![The Capacities section of the Build tab](../assets/screenshots/project-settings-capacities.png)

Components keep some of their data in fixed arrays in exported games: the shapes of a body,
the submeshes of a mesh, the frames of a sprite, the bones of a skin. Play grows them as
needed, but the export sizes them from what the scenes and bundles hold, at least the
engine defaults. Content a script makes at runtime is not in any scene, so a body a script
gives six shapes works in Play and loses two of them in the exported game, which logs that
it cannot add more than 4 shapes.

This section, closed by default, sets the least each array gets in an export. Each row
starts at the engine default; raise the one your scripts need, and the export takes the
larger of it and what it measured. The (?) beside each row names the macro it sets, listed
under [Engine capacity macros](../reference/build-options.md#engine-capacity-macros).

| Setting | Engine default | Macro |
| --- | --- | --- |
| **Submeshes per Mesh** | 4 | `MAX_SUBMESHES` |
| **Tilemap Rects** | 64 | `MAX_TILEMAP_TILESRECT` |
| **Tiles per Tilemap** | 512 | `MAX_TILEMAP_TILES` |
| **Tilemap Frames** | 64 | `MAX_TILEMAP_FRAMES` |
| **Container Boxes** | 30 | `MAX_CONTAINER_BOXES` |
| **Sprite Frames** | 32 | `MAX_SPRITE_FRAMES` |
| **External Buffers** | 20 | `MAX_EXTERNAL_BUFFERS` |
| **Bones per Skin** | 96 | `MAX_BONES` |
| **Shapes per 2D Body** | 4 | `MAX_SHAPES_2D` |
| **Points per 2D Shape** | 8 | `MAX_SHAPE_POINTS_2D` |
| **Shapes per 3D Body** | 4 | `MAX_SHAPES_3D` |
| **Vertices per 3D Shape** | 64 | `MAX_SHAPE_VERTICES_3D` |
| **Indices per 3D Shape** | 192 | `MAX_SHAPE_INDICES_3D` |

A larger array costs memory in every component that has one, used or not, so raise only
what a script needs. Play tells which: when a script makes more than an export would
hold, the Output shows a warning with the row to raise, once in that Play, as
`Shapes per 3D Body: Play made 6 and an export holds 4`. It looks once a second, so it can
miss an object that lives for less than that.

## Platforms

Each platform gets its own collapsible section, closed by default. A section holds only
what that platform *adds* on top of the shared [Application](#application) block: any
name, identifier, version or build field left empty inherits, and the field's
placeholder shows the value it would inherit as you type.

These settings are written into the exported project. Web, Linux and Windows settings
apply to every export mode that reaches those platforms; **macOS, iOS and Android
settings are applied to Source Code exports**, which is where the Xcode and Android
Studio workspaces are generated.

### Web

![The Web section of the Platforms tab](../assets/screenshots/project-settings-web.png)

| Setting | Default | Effect |
| --- | --- | --- |
| **App Name** | Shared name | Title of the exported web page |
| **Favicon** | Empty | Browser tab icon. If empty, the export includes the Doriax icon only when [Splash Screen](#splash-screen) is enabled. A custom icon works with either setting, and the export converts JPG, WebP and the like to PNG |
| **Custom HTML Shell** | None | HTML wrapper for the generated page. The file **must** contain a `{{DORIAX_DEFAULT_HTML}}` marker |
| **Head Include** | Empty | HTML inserted into the page's `<head>` |
| **Resize Canvas To Window** | Enabled | Resizes the rendering surface to the browser window. Aspect ratio and stretching still follow the canvas **Scaling Mode** |
| **Hide Emscripten UI** | Disabled | Hides the default logo, status line, controls and output console. The nodes are kept alive, so the SDK's status callbacks keep working |
| **Max Pixel Ratio** | 2 | Most pixels drawn for each CSS pixel on phones and HiDPI screens. Higher is sharper and costs more GPU time, and 1 draws at the CSS size on every screen. See [Screen density](../building/html5.md#screen-density) |
| **Game Portal** | None | The web game portal whose SDK the export builds in, for the [`WebPortal`](../reference/classes/webportal.md) class: CrazyGames, Poki, GameDistribution, Yandex Games or YouTube Playables |
| **Portal Game ID** | Empty | GameDistribution only: the game's ID from the GameDistribution dashboard. Without it the SDK is not loaded |

A custom shell replaces `{{DORIAX_DEFAULT_HTML}}` with the page Emscripten generated;
the build fails with a clear CMake error when the marker is missing. Two more optional
markers give you control over placement: `{{DORIAX_TITLE}}` is replaced with the app
name, and `{{DORIAX_HEAD_INCLUDE}}` receives the head include, the styles the two
checkboxes add, and any favicon link and splash screen markup. Without that second
marker the block is inserted before `</head>`. The check for a
[`viewport` tag](../building/html5.md#screen-density) always goes there.

A game sent to several portals needs one export per portal, since each build includes one
SDK. Choosing YouTube Playables also adds YouTube's SDK `<script>` to the page head, which
YouTube requires to load before the game. See
[Monetization → Web portals](../manual/monetization.md#web-portals).

### Linux

| Setting | Default | Effect |
| --- | --- | --- |
| **App Name** | Shared name | `Name` in the generated `.desktop` launcher |
| **Comment** | Empty | `Comment` — a short description |
| **Categories** | `Game;` | `Categories`, following the Desktop Entry spec. Example: `Game;ArcadeGame;` |

The launcher entry is written beside the executable at build time, together with
`app_icon.png` when the [Window](#window) icon is set. Installing it is what gives the
game an icon in menus and docks — and on Wayland, in the window itself.

### Windows

Writes the executable's version resource. The desktop icon comes from the
[Window](#window) tab and is reused here.

| Setting | Default | Written to |
| --- | --- | --- |
| **Product Name** | Shared name | `ProductName` and `FileDescription` |
| **Company Name** | Empty | `CompanyName` (omitted when empty) |
| **File Version** | Shared version, padded to four parts | `FILEVERSION` and the `FileVersion` string |
| **Product Version** | Shared version, padded to four parts | `PRODUCTVERSION` and the `ProductVersion` string |

Both version fields take up to four numbers from 0 to 65535. Type a shorter one and the
dialog shows the padded result underneath — *Exports as 1.0.0.0* — so there is no
guessing about what lands in the resource.

### macOS

| Setting | Default | Written to |
| --- | --- | --- |
| **App Name** | Shared name | Bundle display name |
| **Bundle Identifier** | Shared identifier | `CFBundleIdentifier` |
| **Version Name** | Shared version | `CFBundleShortVersionString` |
| **Build Number** | Shared build | `CFBundleVersion` |
| **Icon** | None | Source image for the generated `AppIcon` asset set |
| **High DPI** | Enabled | Allows high-DPI rendering |

!!! note "Bundle settings need a Source Code export"
    They apply to the Apple projects generated by a Source Code export. **Desktop**
    mode produces a standalone executable rather than an `.app` bundle, so it uses the
    [Window](#window) icon and ignores the bundle fields.

### iOS

| Setting | Default | Written to |
| --- | --- | --- |
| **App Name** | Shared name | Bundle display name |
| **Bundle Identifier** | Shared identifier | `CFBundleIdentifier` |
| **Version Name** | Shared version | `CFBundleShortVersionString` |
| **Build Number** | Shared build | `CFBundleVersion` |
| **Icon** | None | Source image for the generated `AppIcon` asset set |
| **Orientation** | Any | `UISupportedInterfaceOrientations`: Any, Portrait or Landscape, the last two either way up. From iPadOS 26, an iPad can still show the app in a window of another shape |
| **Hide Status Bar** | Enabled | Hides the status bar while the app runs |
| **Hide Home Indicator** | Enabled | Requests hiding the home indicator |
| **High Refresh Rate** | Enabled | Allows 120 Hz displays where supported |
| **Google AdMob** | Disabled | Links Google Mobile Ads into the app, for the [`AdMob`](../reference/classes/admob.md) class. Without it, `AdMob` calls report errors |
| **AdMob App ID** | Google's sample app | `GADApplicationIdentifier`: the app ID from the AdMob console. Left empty, the export uses Google's sample app, which only shows test ads |
| **Tracking Description** | Empty | `NSUserTrackingUsageDescription`, the text of iOS's tracking permission prompt. Needed when the consent message asks for tracking permission |
| **App Store Purchases** | Disabled | Compiles in StoreKit 2, for the [`InAppPurchase`](../reference/classes/inapppurchase.md) class. Building it needs Xcode 16.3 or later |

Apple bundle identifiers accept letters, digits and hyphens (`com.company.my-game`), and
Apple versions accept at most three numbers — the dialog warns inline when a value does
not fit.

**AdMob App ID** and **Tracking Description** apply only with **Google AdMob** on;
otherwise the export removes both keys from `Info.plist`. The App ID has the form
`ca-app-pub-…~…`, and the dialog warns when it gets an ad unit ID (with `/`) instead.
Without **App Store Purchases**, the export leaves the StoreKit adapter out of the app.
See [Monetization](../manual/monetization.md) for using both services.

### Android

| Setting | Default | Written to |
| --- | --- | --- |
| **App Name** | Shared name | The launcher label in `strings.xml` |
| **Package Name** | Shared identifier | `applicationId` in `build.gradle`. Must be a valid Java package name |
| **Version Code** | Shared build | `versionCode`. A whole number from 1 to 2100000000 |
| **Version Name** | Shared version | `versionName`, the visible version string |
| **Launcher Icon** | None | Fallback launcher icon. The export converts icons in other formats, like JPG and WebP, to PNG |
| **Adaptive Foreground / Background** | None | Adaptive icon layers. Set **both** to get an adaptive icon; otherwise the launcher icon is used |
| **Min SDK** | `21` | `minSdkVersion` |
| **Target SDK** | `36` | `targetSdkVersion`. Never below Min SDK |
| **Orientation** | Unspecified | The activity's requested orientation: Portrait, Landscape, Sensor Portrait, Sensor Landscape, or Full Sensor |
| **Architectures** | All four | The ABIs in the APK: `armeabi-v7a`, `arm64-v8a`, `x86`, `x86_64` |
| **Permissions** | None | `<uses-permission>` entries in `AndroidManifest.xml` |
| **Allow Backup** | Enabled | `android:allowBackup` |
| **Keep Screen On** | Disabled | Adds `FLAG_KEEP_SCREEN_ON` to the activity |
| **Fullscreen** | Enabled | Uses the fullscreen theme and hides the system bars |
| **Google AdMob** | Disabled | Compiles in Google Mobile Ads and Google's consent SDK, for the [`AdMob`](../reference/classes/admob.md) class |
| **AdMob App ID** | Google's sample app | The `com.google.android.gms.ads.APPLICATION_ID` entry of `AndroidManifest.xml`: the app ID from the AdMob console. Left empty, the export uses Google's sample app, which only shows test ads |
| **Google Play Billing** | Disabled | Compiles in Google Play Billing, for the [`InAppPurchase`](../reference/classes/inapppurchase.md) class |

The permission list covers the common Android permissions by manifest name. Two
shortcuts sit above it: **None** clears the list, and **Game Defaults** selects
`INTERNET`, `ACCESS_NETWORK_STATE` and `VIBRATE`. Declaring a permission in the manifest
is not the same as being granted it — runtime-permission prompts are still your own
code's job.

!!! warning "At least one architecture"
    Clearing every ABI leaves nothing to build, so **OK** is disabled until one is
    ticked. A Source Code export made with no architecture selected fails with the same
    message.

Google's SDKs go into the export only when their service is enabled, so a game without
ads or purchases ships without them. Both need newer Android versions than the default
Min SDK: the export raises it to 24 for AdMob and 23 for Play Billing, with a warning,
and compiles against SDK 35 or newer. When **Min SDK** is lower, the dialog says so under
the checkboxes. As on iOS, it also warns when **AdMob App ID** holds an ad unit ID.

With AdMob on, also declare in the Play Console that the app contains ads and uses the
advertising ID. See [Monetization](../manual/monetization.md) for using both services.

A [plugin](../manual/plugins-android.md) can also raise Min SDK, which the dialog reports
with the services.

## Plugins

Under **Project Plugins**, the **Plugins** tab lists every folder of the project with a
`doriax-plugin.yaml`, showing its version, its folder and the parts it has: Android, iOS,
macOS, Web, C++, Lua and Editor. **Refresh**, at the top of the tab, scans the project and
the plugin library again while the dialog is open, and on **OK** the editor parts of
plugins it found start, as with **Project → Reload Plugins**. Untick a plugin to keep its folder in the project but leave
it out of every build and of the editor. A plugin whose descriptor has a mistake shows it
under its parts; exports refuse it until it is fixed or unticked.

The unticked plugins are saved as `disabledPlugins` in `project.yaml`. See
[Plugins](../manual/plugins.md).

**Plugin Library** lists the plugins of this computer's
[plugin library](../manual/plugins.md#the-plugin-library), from the folders in
[Editor Settings → Plugins](editor-settings.md#plugins):

- **Use** makes the project use a plugin. `libraryPlugins` in `project.yaml` keeps its name
  and version.
- When the library has another version than the project recorded, the row says so, and
  **Use** with the version records the one installed.
- **Copy to Project** copies the plugin into the project's `plugins` folder on **OK**,
  where it becomes one of the project's own, for a team or a build server. Until then,
  **Don't Copy** takes it back.
- Editor tools, plugins with only an `editor` part, run in every project. They have a box
  only while `project.yaml` names them, to take them out of it.
- A plugin the project uses but the library lacks is listed with **Stop Using**. Names
  count letter for letter, so the row also names a library plugin that differs only in
  case.

When a project plugin has an `editor` part, or you trusted the project before, a separate
**Editor Extensions** section appears below. Ticking **Allow editor extensions to run**, on
its **Project Trust** row, lets the
[Lua and C++ of editor parts](../manual/editor-extensions.md#trusting-a-project) run in the
editor, with full access to the computer, and **Status** lists which editor plugins are active or
blocked. Tick it only for a project you trust; it is saved in your user's Doriax folder for
this project folder, not in the project. Library plugins need no trust: they are yours.

## Where the values are stored

Everything on this dialog except **Editor Extensions** is written to `project.yaml`, and
only values that differ from their default are written — a project that never opens the
Platforms tab keeps a clean file.

| Block | Holds |
| --- | --- |
| Top level | `name`, `canvasWidth`, `scalingMode`, `vsync`, `windowMode`, `windowTitle`, `windowIcon`, `assetsDir`, `luaDir`, `scriptDirs`, `cxxStandard`, `physics2D`, `physics3D`, `lua`, `packNativeResources`, `compressImages`, `imageQuality`, `disabledPlugins`, `libraryPlugins`, `textStyles`, … |
| `application` | `name`, `identifier`, `version`, `build` |
| `capacities` | The [Capacities](#capacities) raised above the engine defaults, as `maxShapes3D: 6` |
| `web`, `linux`, `windows`, `macos`, `ios`, `android` | That platform's overrides only |
| `export` | Shader overrides and the graphic backends picked in the [Export Window](export.md) |

Two things that used to live in `project.yaml` no longer do: the compiler kit
(`cmakeCCompiler`, `cmakeCxxCompiler`, `cmakeGenerator`) and the parallel job count
(`cmakeBuildJobs`). They are machine-specific, so they moved to the project's
`.doriax/user/build.yaml`, which is not committed. Opening an older project
migrates those four values automatically, once, and never over settings the current
machine already has.

## See also

- [Editor Settings](editor-settings.md) — the machine-level counterpart
- [Project Workflow](project-workflow.md) — project anatomy, scenes, bundles, save strategy
- [Version Control](version-control.md) — what to commit, and where per-user state is kept
- [Export Window](export.md) — where these settings are applied
