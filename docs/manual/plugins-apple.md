---
description: The ios and macos parts of a plugin - Objective-C and Swift, frameworks, Swift packages, resources and Info.plist keys that the Xcode workspace of Source Code exports builds into the app.
---

# iOS and macOS Plugins

The `ios` and `macos` parts of a [plugin](plugins.md) hold Objective-C and Swift that the
Xcode workspace of a Source Code export builds into the app, with the frameworks, Swift
packages, resources and `Info.plist` keys they need. Use them for Game Center, StoreKit
features the engine has no class for, haptics, the share sheet, or an SDK distributed for
iOS. Scripts call them through [`NativePlugin`](../reference/classes/nativeplugin.md), as
described in [Plugins](plugins.md#calling-a-plugin).

The `ios` part goes into the **Doriax iOS** target and the `macos` part into **Doriax
macOS**; a plugin has either or both. Code they share can sit in one part and be copied
to the other, or live in the [C++ part](plugins-cpp.md).

## The ios and macos folders

```
plugins/Haptics/
├── doriax-plugin.yaml
├── ios/
│   ├── HapticsPlugin.m          ← Objective-C, Objective-C++ (.mm), Swift, C and C++ sources
│   ├── Frameworks/
│   │   └── Feedback.xcframework ← bundled frameworks and libraries (optional)
│   └── Resources/
│       └── patterns.ahap        ← copied into the app bundle (optional)
└── macos/
    └── HapticsPlugin.m
```

| What | Where | Goes to |
| --- | --- | --- |
| Sources: `.m`, `.mm`, `.swift`, `.c`, `.cpp`, `.cc`, `.cxx` | Anywhere in the folder | The target's sources |
| Frameworks: `.framework`, `.xcframework` | Anywhere in the folder | Linked with the app; copied into it when listed in `embed` |
| Static libraries: `.a` | Anywhere in the folder | Linked with the app |
| Resources | Each item directly in `Resources/`, and `.bundle` and `.xcassets` folders anywhere | Copied into the app bundle |

Headers stay out of the Xcode project, as the project's C++ headers do; the sources
include them by their relative paths.

## The ios and macos sections

```yaml
name: Haptics
ios:
  class: HapticsPlugin
  frameworks: [CoreHaptics]
  embed: [Frameworks/Feedback.xcframework]
  packages:
    - url: https://github.com/example/feedback-ios
      version: 2.1.0
      products: [Feedback]
  plist:
    NSMotionUsageDescription: "Shakes the screen when you crash"
    LSApplicationQueriesSchemes: [fb, twitter]
```

| Key | Required | Meaning |
| --- | --- | --- |
| `class` | No | The `DoriaxPlugin` subclass NativePlugin calls: an Objective-C class, or a Swift one by its `@objc` name or as `Module.Class`. Leave it out for a part that only adds to the build |
| `frameworks` | No | System frameworks to link, like `GameKit` or `CoreHaptics` |
| `embed` | No | Bundled frameworks to copy into the app, by their path in the folder. Dynamic frameworks need it; static ones don't |
| `packages` | No | Swift packages: `url` of the repository, the lowest `version` (up to the next major one) and the `products` to link |
| `plist` | No | `Info.plist` keys: strings, booleans, numbers, lists and maps. A quoted value stays a string. The keys of the app's identity, like `CFBundleIdentifier`, are the export's |

A package two plugins ask for is added once, at the higher version.

## The plugin class

The class extends `DoriaxPlugin`, which `DoriaxPlugin.h` declares:

```objc
// plugins/Haptics/ios/HapticsPlugin.m
#import "DoriaxPlugin.h"
#import <CoreHaptics/CoreHaptics.h>

@interface HapticsPlugin : DoriaxPlugin
@end

@implementation HapticsPlugin {
    CHHapticEngine *_engine;
}

- (void)onCreate {
    _engine = [[CHHapticEngine alloc] initAndReturnError:nil];
}

- (BOOL)isSupported {
    return CHHapticEngine.capabilitiesForHardware.supportsHaptics;
}

- (void)vibrate:(double)intensity duration:(double)seconds {
    UIImpactFeedbackGenerator *generator = [[UIImpactFeedbackGenerator alloc] initWithStyle:UIImpactFeedbackStyleHeavy];
    [generator impactOccurredWithIntensity:intensity];
    [self emit:@"vibrated" values:@[@(seconds)]];
}

@end
```

In Swift, the class needs an Objective-C name, which the descriptor's `class` gives:

```swift
// plugins/Haptics/ios/HapticsPlugin.swift
import UIKit

@objc(HapticsPlugin)
class HapticsPlugin: DoriaxPlugin {
    @objc func isSupported() -> Bool {
        return true
    }

    @objc func vibrate(_ intensity: Double, _ seconds: Double) {
        UIImpactFeedbackGenerator(style: .heavy).impactOccurred(intensity: intensity)
        emit("vibrated", values: [seconds])
    }
}
```

The export writes a bridging header that makes `DoriaxPlugin` visible to Swift code.

### Methods

Every method the class itself defines can be called, but none of `DoriaxPlugin` or
`NSObject`. A call matches the first part of a method's selector and its number of
arguments: `vibrate(0.5, 0.2)` calls `vibrate:duration:` in Objective-C, and the Swift
`vibrate(_:_:)`, whose selector is `vibrate::`. A Swift method whose first parameter has
a label gets it in its selector, like `vibrateWithIntensity:`, so give it a `_` or an
`@objc(vibrate:)` name.

| Value | Objective-C parameter or result | Swift |
| --- | --- | --- |
| nil | `nil`, and `void` results | `nil`, and no result |
| boolean | `BOOL`, `bool` | `Bool` |
| integer | `NSInteger`, `int`, `long` and the other integer types | `Int`, `Int32` and the other integer types |
| number | `double`, `float`, `CGFloat` | `Double`, `Float` |
| string | `NSString *` | `String` |
| any value | `id`, `NSNumber *` | `Any?`, `NSNumber?` |

A method that returns another object reaches the game as its `description`. A method that
throws an Objective-C exception returns nil, and the error goes to the log.

Methods run on the main thread, which runs the engine, so they can use UIKit and AppKit,
and must return quickly: the game waits for them. Report what takes longer, like a sign-in,
with an event when it finishes.

### Lifecycle

| Method | When |
| --- | --- |
| `onCreate` | The app created the plugin, before the engine starts |
| `onPause` / `onResume` | iOS: the scene went to the background, or became active. macOS: the app stopped or became active |
| `onOpenURL:` | The app was opened with a URL, like a link of one of its schemes (`CFBundleURLTypes` in `plist`) |
| `emit:values:` | Sends an [event](plugins.md#events), from any thread |
| `viewController` | iOS: the controller to present screens from |
| `window` | macOS: the app's window |

## What the export writes

For each plugin, a Source Code export:

1. Copies the `ios` and `macos` folders to `project/plugins/<plugin folder>/ios` and
   `macos`, and adds their files to the targets, in a `plugins` group of the project.
2. Links the frameworks, libraries and Swift package products, and copies the embedded
   frameworks into the app in an **Embed Frameworks** phase.
3. Writes the plugin classes to the `DoriaxPlugins` entry of each `Info.plist`, which the
   app creates them from, and the plugin's `plist` keys.
4. Points the target's `SWIFT_OBJC_BRIDGING_HEADER` to
   `project/plugins/Plugins-Bridging-Header.h` when a plugin has Swift code, and adds the
   folder of `DoriaxPlugin.h` and those of bundled frameworks and libraries to its search
   paths.

Capabilities that need entitlements, like Game Center, iCloud or push notifications, are
turned on in Xcode's **Signing & Capabilities**, as for any app.

The CMake builds of a Source Code export for Apple platforms (`python3 doriax.py -p
ios-xcode` and the macOS CMake build) compile the Objective-C, C and C++ sources of the
parts and link their system frameworks; Swift code, bundled frameworks and libraries,
resources and Swift packages need the Xcode workspace.
