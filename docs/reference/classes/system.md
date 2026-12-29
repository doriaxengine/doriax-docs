---
description: System API reference — screen dimensions, device language, paths, virtual keyboard, fullscreen, window control, and user preferences.
---

# System

## Description

`System` is a virtual platform-abstraction layer. It provides screen dimensions, file-system paths, virtual keyboard control, fullscreen management, and persistent key-value storage. You access it via `System::instance()` in C++ or the global `System` table in Lua.

Ads, in-app purchases and web portal SDKs have their own classes: [AdMob](admob.md), [InAppPurchase](inapppurchase.md) and [WebPortal](webportal.md). See [Monetization](../../manual/monetization.md#migrating) for the `System` methods they replaced.

Each target platform provides its own concrete `System` subclass; the engine injects the correct implementation at startup.

=== "C++"

    ```cpp
    #include "Doriax.h"
    using namespace doriax;

    int screenW = System::instance().getScreenWidth();
    int screenH = System::instance().getScreenHeight();
    Log::print("Screen: %dx%d", screenW, screenH);
    ```

=== "Lua"

    ```lua
    local w = System.getScreenWidth()
    local h = System.getScreenHeight()
    Log.print("Screen: " .. w .. "x" .. h)
    ```

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| int | [getScreenWidth](#getscreenwidth-getscreenheight) | C++ \| Lua |
| int | [getScreenHeight](#getscreenwidth-getscreenheight) | C++ \| Lua |
| Vector4 | [getSafeInsets](#getsafeinsets) | C++ |
| int | [getSampleCount](#getsamplecount) | C++ |
| bool | [isTouchDevice](#istouchdevice) | C++ \| Lua |
| std::string | [getSystemLanguage](#getsystemlanguage) | C++ \| Lua |
| void | [showVirtualKeyboard](#showvirtualkeyboard) | C++ \| Lua |
| void | [hideVirtualKeyboard](#hidevirtualkeyboard) | C++ \| Lua |
| void | [setClipboardText](#setclipboardtext-getclipboardtext) | C++ \| Lua |
| std::string | [getClipboardText](#setclipboardtext-getclipboardtext) | C++ \| Lua |
| bool | [isFullscreen](#isfullscreen-requestfullscreen-exitfullscreen) | C++ \| Lua |
| void | [requestFullscreen](#isfullscreen-requestfullscreen-exitfullscreen) | C++ \| Lua |
| void | [exitFullscreen](#isfullscreen-requestfullscreen-exitfullscreen) | C++ \| Lua |
| bool | [isWindowMaximized](#window-control) | C++ \| Lua |
| void | [maximizeWindow](#window-control) | C++ \| Lua |
| void | [restoreWindow](#window-control) | C++ \| Lua |
| void | [setWindowSize](#window-control) | C++ \| Lua |
| bool | [isWindowResizable](#window-control) | C++ \| Lua |
| void | [setWindowResizable](#window-control) | C++ \| Lua |
| void | [setWindowTitle](#window-control) | C++ \| Lua |
| void | [quit](#quit) | C++ \| Lua |
| char | [getDirSeparator](#getdirseparator) | C++ \| Lua |
| std::string | [getAssetPath](#getassetpath) | C++ \| Lua |
| std::string | [getUserDataPath](#getuserdatapath) | C++ \| Lua |
| std::string | [getLuaPath](#getluapath) | C++ \| Lua |
| std::string | [getShaderPath](#getshaderpath) | C++ \| Lua |
| std::string | [getImportPath](#getimportpath) | C++ |
| bool | [getBoolForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| int | [getIntegerForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| long | [getLongForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| float | [getFloatForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| double | [getDoubleForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| std::string | [getStringForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| void | [setBoolForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| void | [setIntegerForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| void | [setLongForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| void | [setFloatForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| void | [setDoubleForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| void | [setStringForKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| void | [removeKey](#persistent-keyvalue-storage) | C++ \| Lua ([UserSettings](usersettings.md)) |
| AdMobBackend* | [getAdMobBackend](#service-backends) | C++ |
| InAppPurchaseBackend* | [getInAppPurchaseBackend](#service-backends) | C++ |
| WebPortalBackend* | [getWebPortalBackend](#service-backends) | C++ |

## Method details

### getScreenWidth / getScreenHeight {#getscreenwidth-getscreenheight}

* `virtual int getScreenWidth() = 0`
* `virtual int getScreenHeight() = 0`

Physical screen (window) dimensions in pixels. These may differ from [Engine::canvasWidth / canvasHeight](engine.md#canvaswidth-canvasheight) when a scaling mode other than `NATIVE` is active.

=== "C++"

    ```cpp
    int w = System::instance().getScreenWidth();
    int h = System::instance().getScreenHeight();
    ```

=== "Lua"

    ```lua
    local w = System.getScreenWidth()
    local h = System.getScreenHeight()
    ```

---

### getSafeInsets

* `virtual Vector4 getSafeInsets()`

Returns the pixels of the screen that a notch or a system bar covers at the left (`x`), top (`y`), right (`z`) and bottom (`w`). Zero on desktop. [Engine::getSafeArea](engine.md#safearea) gives the rest of the screen in canvas units.

---

### getSampleCount

* `virtual int getSampleCount()`

Returns the MSAA sample count configured for the current graphics backend (e.g. 1, 2, or 4). Useful when creating render targets that must match the main framebuffer.

---

### isTouchDevice

* `virtual bool isTouchDevice()`

Returns `true` when touch is the main input, as on phones and tablets. Android and iOS
always report it. On the web the browser decides from its primary pointer, so a phone
reports `true` and a laptop with a touch screen and a mouse reports `false`. Desktop
platforms report `false`, and the editor reports `true` while
[touch simulation](../../editor/scene-view.md#touch-simulation) is on.

Use it to decide whether to start with on-screen controls. The player can still connect a
keyboard or touch a laptop screen, so following the last input used as well is more
reliable; see [On-screen controls](../../manual/input.md#on-screen-controls).

=== "C++"

    ```cpp
    bool showControls = System::instance().isTouchDevice();
    ```

=== "Lua"

    ```lua
    local showControls = System.isTouchDevice()
    ```

---

### getSystemLanguage

* `virtual std::string getSystemLanguage()`

Returns the language the player uses on the device as a BCP 47 tag, such as `"pt-BR"`,
`"en-US"` or `"ja"`, and `"en"` when the platform reports none. The tag starts with the
language, followed by a script (`"Hans"`) and a region (`"BR"`) when the platform gives them.

| Platform | Source |
| --- | --- |
| Windows | The first preferred language of the Windows interface, not the regional format |
| Linux | `LANGUAGE`, `LC_ALL`, `LC_MESSAGES` and `LANG`, read as gettext does |
| macOS, iOS | The first preferred language of the system settings |
| Android | The device language |
| Web | The first language of the browser |

In the editor, Play reports the language of the computer running the editor.

The same language can come in different forms: Simplified Chinese is `"zh-CN"` on Windows,
Linux and most browsers but `"zh-Hans-CN"` on Apple platforms. Compare the language first
and the rest only where the game has variants, such as Brazilian and European Portuguese.

Use it while the player has not picked a language in the game, and keep that pick in
[UserSettings](usersettings.md) so it wins over the device language on later runs.

=== "C++"

    ```cpp
    std::string lang = UserSettings::getStringForKey("language", "");
    if (lang.empty()){
        lang = System::instance().getSystemLanguage();
    }
    ```

=== "Lua"

    ```lua
    local lang = UserSettings.getStringForKey("language", "")
    if lang == "" then
        lang = System.getSystemLanguage()
    end
    ```

---

### showVirtualKeyboard

* `virtual void showVirtualKeyboard(std::wstring text = L"")`
* `void showVirtualKeyboard(const std::string& text)`

Displays the platform's on-screen keyboard on Android, iOS and the browsers of phones and tablets, and fires `Engine::onCharInput` for each key typed. `text` is what comes before the caret, which the keyboard can complete and correct; Lua always passes it, `""` for none. Has no effect on desktop platforms.

A browser opens the keyboard only in answer to a press, so on the web call it from a press or click event. It appears when the press ends.

=== "C++"

    ```cpp
    System::instance().showVirtualKeyboard(L"Enter name");
    ```

=== "Lua"

    ```lua
    System.showVirtualKeyboard("Enter name")
    ```

---

### hideVirtualKeyboard

* `virtual void hideVirtualKeyboard()`

Hides the on-screen keyboard.

---

### setClipboardText / getClipboardText

* `virtual void setClipboardText(const std::string& text)`
* `virtual std::string getClipboardText()`

Text of the system clipboard, in UTF-8, shared with the other programs of the device. Reading it
returns an empty string when it holds no text.

A [TextEdit](textedit.md) copies, cuts and pastes by itself, and so does a
[selectable](text.md#selectable) text with its copy.

=== "C++"

    ```cpp
    System::instance().setClipboardText(inviteCode);
    ```

=== "Lua"

    ```lua
    System.setClipboardText(inviteCode)
    ```

!!! note
    A web page can't look into the clipboard on its own. There, `getClipboardText()` returns the
    last text the game copied or the player pasted with Ctrl+V, and copying has to follow a click or
    a key press. Android lets only the game on screen read it, and iOS asks the player first.

---

### isFullscreen / requestFullscreen / exitFullscreen {#isfullscreen-requestfullscreen-exitfullscreen}

* `virtual bool isFullscreen()`
* `virtual void requestFullscreen()`
* `virtual void exitFullscreen()`

Query and control fullscreen mode. On desktop platforms, `requestFullscreen()` typically toggles borderless fullscreen; on web, it requests the Fullscreen API. Has no effect on mobile (always fullscreen), nor in the macOS app built with Xcode.

Whether a desktop build *starts* fullscreen is a project setting (see [Project Workflow — Window](../../editor/project-workflow.md#window)); `exitFullscreen()` restores the window size configured there.

=== "C++"

    ```cpp
    if (!System::instance().isFullscreen()) {
        System::instance().requestFullscreen();
    }
    ```

=== "Lua"

    ```lua
    if not System.isFullscreen() then
        System.requestFullscreen()
    end
    ```

---

### Window control {#window-control}

* `virtual bool isWindowMaximized()`
* `virtual void maximizeWindow()`
* `virtual void restoreWindow()`
* `virtual void setWindowSize(int width, int height)`
* `virtual bool isWindowResizable()`
* `virtual void setWindowResizable(bool resizable)`
* `virtual void setWindowTitle(const std::string& title)`

Control the OS window of desktop builds at runtime. `maximizeWindow()`/`restoreWindow()` toggle the maximized state, `setWindowSize()` resizes the window in screen coordinates (while fullscreen it instead updates the size restored by `exitFullscreen()`), and `setWindowTitle()` changes the title-bar text. The initial values come from the project's [Window settings](../../editor/project-workflow.md#window).

Note that `setWindowSize()` takes *window* coordinates while [getScreenWidth/getScreenHeight](#getscreenwidth-getscreenheight) report *framebuffer* pixels — on HiDPI/scaled displays these differ by the content scale, so the two do not round-trip 1:1.

Platform support: Windows, macOS and Linux builds have all of them. On web, `setWindowTitle()` sets the browser tab title and the rest are no-ops. All are no-ops on mobile and in the macOS app built with Xcode, which keeps its own window.

=== "C++"

    ```cpp
    System::instance().setWindowTitle("My Game — Level 2");
    System::instance().setWindowSize(1600, 900);
    if (!System::instance().isWindowMaximized()) {
        System::instance().maximizeWindow();
    }
    ```

=== "Lua"

    ```lua
    System.setWindowTitle("My Game — Level 2")
    System.setWindowSize(1600, 900)
    if not System.isWindowMaximized() then
        System.maximizeWindow()
    end
    ```

---

### quit

* `virtual void quit()`

Closes the application. The shutdown happens after the current frame ends, so it is safe to call from a button callback or any other script code, and [`Engine::onShutdown`](engine.md#onshutdown) still runs before the app goes away.

Platform support: desktop builds close the window, web stops the render loop and shuts the engine down (writing pending [user data](#getuserdatapath) to IndexedDB first — the browser tab itself stays open), and Android finishes the activity. On iOS it is a no-op and logs a warning, since apps are not supposed to terminate themselves.

Running a scene with Play in the editor stops play instead of closing the editor, so a quit button can be tested there.

=== "C++"

    ```cpp
    void UI_MainMenu::onButtonClickQuit() {
        System::instance().quit();
    }
    ```

=== "Lua"

    ```lua
    function UI_MainMenu:onButtonClickQuit()
        System.quit()
    end
    ```

---

### getDirSeparator

* `virtual char getDirSeparator()`

Returns the platform path directory separator: `'/'` on Unix/macOS/iOS/Android/Web, `'\\'` on Windows.

---

### getAssetPath

* `virtual std::string getAssetPath()`

Returns the root path for read-only assets bundled with the project: the project's assets directory in the editor, and the `assets` folder beside the executable in an exported build. Prepend this to asset file names when opening files directly from C++. In Lua and the high-level C++ loaders (`setTexture`, etc.), paths are automatically resolved relative to the asset root.

=== "C++"

    ```cpp
    std::string path = System::instance().getAssetPath() + "/textures/sprite.png";
    ```

---

### getUserDataPath

* `virtual std::string getUserDataPath()`

Returns the writable folder for the project's saves and settings, the root of `data://` paths:

| Where it runs | Folder |
| --- | --- |
| Windows | `%AppData%\<id>` |
| macOS | `~/Library/Application Support/<id>` |
| Linux | `~/.local/share/<id>`, or `$XDG_DATA_HOME/<id>` when that is set |
| Android, iOS, and a macOS app built with Xcode | The app's own storage |
| Web | `/datafs`, which the browser keeps |
| Editor and [Debug](../../editor/code-editor.md#debugging-scripts) | The project's `.doriax/user/rundata` |

`<id>` is the [application identifier](#persistent-keyvalue-storage). When its folder can't be made, the path is the working directory.

Desktop builds made before v0.9 kept these files in the working directory. A `data://` file that isn't in the new folder is still read from there, and saved to the new one. Code that builds a path from this function looks only in the new folder.

=== "C++"

    ```cpp
    std::string savePath = System::instance().getUserDataPath() + "/save.dat";
    ```

---

### getLuaPath

* `virtual std::string getLuaPath()`

Returns the base path prepended when Lua `require()` looks for script modules and when a `ScriptComponent` entry is loaded: the project's Lua directory in the editor, and the `lua` folder beside the executable in an exported build.

---

### getShaderPath

* `virtual std::string getShaderPath()`

Returns the directory holding compiled `.sdat` shader binaries, and the root for `shader://` paths: the project's `shaders` folder in the editor, and `assets/shaders` beside the executable in an exported build. The folder name is fixed, not configurable.

---

### getImportPath

* `virtual std::string getImportPath()`

Returns the directory holding the files the editor makes from assets, the glTF conversions of FBX models and the packed images of [sprite sheets](../../editor/sprite-sheets.md): the project's `.doriax/imported` folder in the editor and in a build run from the project folder, as [Debug](../../editor/code-editor.md#debugging-scripts) and IDEs do. It mirrors the assets directory, and a file missing from the assets is looked for there. It is empty in an exported build, where each of those files sits beside its source's path, as `<name>.fbx.glb` or `<name>.sheet.png`. See [3D Graphics — FBX models](../../manual/3d-graphics.md#fbx-models).

---

### Persistent key–value storage

The system exposes a simple cross-platform persistent store backed by `NSUserDefaults` (iOS, and a macOS app built with Xcode), `SharedPreferences` (Android), `localStorage` (Web), and the file `data://UserSettings.xml` (other desktop builds).

On the web, keys are stored as `<id>/<key>`, where `<id>` is the [application identifier](../../editor/project-settings.md#application), so games on the same site keep separate values. It also names the desktop [data folder](#getuserdatapath). While the identifier is the default `com.yourcompany.project`, the project name is used instead, so set one before publishing. Characters other than ASCII letters, digits, `.`, and `-` are written as `_` and their hex code, so `My Game` becomes `My_20Game`. Keys saved by builds before v0.8.1 are still read.

**Getters** return the stored value or `defaultValue` if the key does not exist:

| Method | Type |
| --- | --- |
| `getBoolForKey(key, defaultValue)` | bool |
| `getIntegerForKey(key, defaultValue)` | int |
| `getLongForKey(key, defaultValue)` | long |
| `getFloatForKey(key, defaultValue)` | float |
| `getDoubleForKey(key, defaultValue)` | double |
| `getStringForKey(key, defaultValue)` | string |

**Setters** write or update a value:

| Method | Type |
| --- | --- |
| `setBoolForKey(key, value)` | bool |
| `setIntegerForKey(key, value)` | int |
| `setLongForKey(key, value)` | long |
| `setFloatForKey(key, value)` | float |
| `setDoubleForKey(key, value)` | double |
| `setStringForKey(key, value)` | string |

**removeKey** deletes a stored entry:

* `virtual void removeKey(const char* key)`

=== "C++"

    ```cpp
    System& sys = System::instance();

    // Save high score
    sys.setIntegerForKey("highScore", score);

    // Load with default 0
    int best = sys.getIntegerForKey("highScore", 0);
    ```

=== "Lua"

    ```lua
    -- Preferences are exposed to Lua through UserSettings (not System).
    UserSettings.setIntegerForKey("highScore", score)
    local best = UserSettings.getIntegerForKey("highScore", 0)
    ```

## Service backends

* `virtual AdMobBackend* getAdMobBackend()`
* `virtual InAppPurchaseBackend* getInAppPurchaseBackend()`
* `virtual WebPortalBackend* getWebPortalBackend()`

How the [AdMob](admob.md), [InAppPurchase](inapppurchase.md) and [WebPortal](webportal.md) classes reach the platform's SDKs. Each returns the platform's implementation, or `nullptr` where the platform or the build has none, which the classes report as "not available". Games call those classes rather than these methods; a port to a new platform overrides them to plug in its own SDKs.
