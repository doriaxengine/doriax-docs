---
description: Doriax API enumerations exposed to C++ and Lua.
---

# Enumerations

Most enums are exposed as Lua namespaces (`Scaling.FITWIDTH`) and C++ `enum class`
types. C++-only enums are noted below. See [Engine](classes/engine.md) for `Scaling`,
`Platform`, and `GraphicBackend`, and [AdMob](classes/admob.md#enumerations),
[InAppPurchase](classes/inapppurchase.md#enumerations),
[WebPortal](classes/webportal.md#enumerations) and
[NativePlugin](classes/nativeplugin.md#enumerations) for the values of their enums.

| Enum | Typical use |
| --- | --- |
| `Scaling` | Canvas scaling mode |
| `TextureStrategy` | Non-power-of-two texture handling |
| `Platform` | Runtime OS |
| `GraphicBackend` | Graphics API |
| `BodyType` | `STATIC`, `KINEMATIC`, `DYNAMIC` |
| `CameraType` | UI, orthographic, perspective |
| `LightType` | Directional, point, spot |
| `Occluder2DShape` | 2D shadow occluder outline (`AUTO_QUAD`, `POLYGON`) |
| `ShadowQuality` | Shadow PCF filter, 3D and 2D (`NONE`, `LOW`, `MEDIUM`, `HIGH`) |
| `ToneMapping` | Tone curve of the scene (`NONE`, `REINHARD`, `ACES`, `AGX`) |
| `Shape2DType` / `Shape3DType` | Physics shapes |
| `Shape3DBuildQuality` | Mesh shape collision tree (`FAVOR_RUNTIME_PERFORMANCE`, `FAVOR_BUILD_SPEED`) |
| `Joint2DType` / `Joint3DType` | Constraints |
| `Joint3DMotorState` | Hinge and prismatic motor (`OFF`, `VELOCITY`, `POSITION`, `POSITION_AND_VELOCITY`) |
| `Character3DGroundState` | What a 3D character stands on (`ON_GROUND`, `ON_STEEP_GROUND`, `NOT_SUPPORTED`, `IN_AIR`) |
| `Character2DGroundState` | What a 2D character stands on (`ON_GROUND`, `ON_STEEP_GROUND`, `IN_AIR`) |
| `Ragdoll3DMode` | What a 3D ragdoll's bodies do (`KINEMATIC`, `DYNAMIC`, `POWERED`) |
| `Ragdoll3DShape` | Shape of a 3D ragdoll part (`CAPSULE`, `BOX`, `SPHERE`) |
| `Ragdoll2DMode` | What a 2D ragdoll's bodies do (`KINEMATIC`, `DYNAMIC`, `POWERED`) |
| `Ragdoll2DShape` | Shape of a 2D ragdoll part (`CAPSULE`, `BOX`, `CIRCLE`) |
| `IK3DType` | What a 3D IK chain does (`REACH`, `LOOK_AT`) |
| `AnchorPreset` / `PivotPreset` | UI layout and the pivot of a sprite (`CUSTOM` takes [Sprite.pivot](classes/sprite.md#pivot)) |
| `TextAlign` | Paragraphs of a [text](classes/text.md#align) (`LEFT`, `CENTER`, `RIGHT`, `JUSTIFY`) |
| `ImageFillDirection` / `ProgressbarFillMode` | The side a cut [Image](classes/image.md#fillamount) keeps, and whether a progress bar's fill [squeezes or is cut](classes/progressbar.md#fillmode) |
| `EaseType` | Animation easing |
| `SoundState` / `SoundAttenuation` | Audio |
| `ActionState` | Action playback |
| `FogType` | Fog mode |
| `ReflectionProbeMode` | Reflection probe source (`STATIC`, `DYNAMIC`) |
| `ReflectionProbeUpdateMode` | Dynamic probe capture policy (`ON_LOAD`, `ON_MOVE`, `INTERVAL`, `MANUAL`) |
| `WaterWaveType` | How the [waves](classes/water.md#wavetype-wavespread-waveresolution) of a water are made (`SIMPLE`, `OCEAN`) |
| `WaterExclusionShape` | Volume keeping water out (`BOX`, `SPHERE`, `HULL`) |
| `LightState` / `UIEventState` | Scene flags |
| `ShaderType` | Scene default shader types for [Scene.setDefaultShaderUniform](classes/scene.md#setdefaultshaderuniform) (`MESH`, `UI`, `SKYBOX`, `POINTS`, `LINES`, `WATER`) |
| `PrimitiveType` / `CullingMode` / `WindingOrder` | Rendering |
| `MaterialAlphaMode` | Material alpha handling (`AUTO`, `ALPHA_OPAQUE`, `MASK`, `BLEND`) |
| `TextureFilter` / `TextureWrap` / `TextureType` | Textures |
| `CursorType` | Mouse cursor |
| `NavigationDirection` | Keyboard and gamepad UI focus |
| `ResourceLoadState` | Async loading |
| `AdMobFormat` / `AdMobBannerSize` / `AdMobBannerPosition` | AdMob ad formats and banner layout |
| `AdMobRating` / `AdMobAgeRestriction` / `AdMobPersonalization` | AdMob request settings |
| `AdMobConsentStatus` / `AdMobDebugGeography` / `AdMobPrecision` | AdMob consent and paid-event precision |
| `ProductType` / `PurchaseState` / `BillingResponse` | In-app purchases |
| `RecurrenceMode` / `SubscriptionReplacementMode` | Subscription pricing and plan changes |
| `WebPortalType` / `WebPortalAdType` / `WebPortalEnvironment` | Web game portals |
| `NetworkState` | Multiplayer sessions |
| `PluginValueType` | What a native plugin value holds (C++ only) |

Run `doriax/generate_api_suggestions.py` against the engine binding folder for the
authoritative member list when documenting new enum values.
