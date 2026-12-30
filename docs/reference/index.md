---
description: Index of all Doriax API classes (C++ and Lua on each page).
---

# API Reference

Each class page documents the **C++ and Lua** API together, in the style of the
[Supernova Engine docs](https://github.com/supernovaengine/supernova-docs).

Pages with detailed method descriptions: **Engine**, **Scene**, **Object**, **Input**,
**Camera**, **Body2D**, **PhysicsSystem**, and related core types. Other classes list
the full API surface; expand descriptions over time by editing the markdown files
under `docs/reference/classes/`.

Use `doriax/generate_api_suggestions.py` in the engine repo to inventory bindings
when adding new APIs.

See also [Enumerations](enums.md) and [Build Options](build-options.md).

## Actions

- [Action](classes/action.md)
- [AlphaAction](classes/alphaaction.md)
- [Animation](classes/animation.md)
- [ColorAction](classes/coloraction.md)
- [KeyframeTracks](classes/keyframetracks.md)
- [MorphTracks](classes/morphtracks.md)
- [PositionAction](classes/positionaction.md)
- [RotateTracks](classes/rotatetracks.md)
- [RotationAction](classes/rotationaction.md)
- [ScaleAction](classes/scaleaction.md)
- [ScaleTracks](classes/scaletracks.md)
- [SpriteAnimation](classes/spriteanimation.md)
- [TimedAction](classes/timedaction.md)
- [TranslateTracks](classes/translatetracks.md)

## Components

- [ActionComponent](classes/actioncomponent.md)
- [AlphaActionComponent](classes/alphaactioncomponent.md)
- [AnimationComponent](classes/animationcomponent.md)
- [Body2DComponent](classes/body2dcomponent.md)
- [Body3DComponent](classes/body3dcomponent.md)
- [BoneComponent](classes/bonecomponent.md)
- [ButtonComponent](classes/buttoncomponent.md)
- [CameraComponent](classes/cameracomponent.md)
- [Character2DComponent](classes/character2dcomponent.md)
- [Character3DComponent](classes/character3dcomponent.md)
- [ColorActionComponent](classes/coloractioncomponent.md)
- [FogComponent](classes/fogcomponent.md)
- [ImageComponent](classes/imagecomponent.md)
- [InstancedMeshComponent](classes/instancedmeshcomponent.md)
- [Joint2DComponent](classes/joint2dcomponent.md)
- [Joint3DComponent](classes/joint3dcomponent.md)
- [KeyframeTracksComponent](classes/keyframetrackscomponent.md)
- [Bone2DComponent](classes/bone2dcomponent.md)
- [IK2DComponent](classes/ik2dcomponent.md)
- [IK3DComponent](classes/ik3dcomponent.md)
- [Light2DComponent](classes/light2dcomponent.md)
- [LightComponent](classes/lightcomponent.md)
- [LinesComponent](classes/linescomponent.md)
- [MeshComponent](classes/meshcomponent.md)
- [MeshPolygonComponent](classes/meshpolygoncomponent.md)
- [MirrorComponent](classes/mirrorcomponent.md)
- [NetworkComponent](classes/networkcomponent.md)
- [ModelComponent](classes/modelcomponent.md)
- [MorphTracksComponent](classes/morphtrackscomponent.md)
- [Occluder2DComponent](classes/occluder2dcomponent.md)
- [PanelComponent](classes/panelcomponent.md)
- [ParticlesComponent](classes/particlescomponent.md)
- [PointsComponent](classes/pointscomponent.md)
- [PolygonComponent](classes/polygoncomponent.md)
- [PositionActionComponent](classes/positionactioncomponent.md)
- [ProgressbarComponent](classes/progressbarcomponent.md)
- [Ragdoll2DComponent](classes/ragdoll2dcomponent.md)
- [Ragdoll3DComponent](classes/ragdoll3dcomponent.md)
- [ReflectionProbeComponent](classes/reflectionprobecomponent.md)
- [RotateTracksComponent](classes/rotatetrackscomponent.md)
- [RotationActionComponent](classes/rotationactioncomponent.md)
- [ScaleActionComponent](classes/scaleactioncomponent.md)
- [ScaleTracksComponent](classes/scaletrackscomponent.md)
- [ScrollbarComponent](classes/scrollbarcomponent.md)
- [ScrollViewComponent](classes/scrollviewcomponent.md)
- [SkyComponent](classes/skycomponent.md)
- [SoftBody3DComponent](classes/softbody3dcomponent.md)
- [Skin2DComponent](classes/skin2dcomponent.md)
- [SoundComponent](classes/soundcomponent.md)
- [SpriteAnimationComponent](classes/spriteanimationcomponent.md)
- [SpriteComponent](classes/spritecomponent.md)
- [TerrainComponent](classes/terraincomponent.md)
- [TextComponent](classes/textcomponent.md)
- [TextEditComponent](classes/texteditcomponent.md)
- [TilemapComponent](classes/tilemapcomponent.md)
- [TimedActionComponent](classes/timedactioncomponent.md)
- [Transform](classes/transform.md)
- [TranslateTracksComponent](classes/translatetrackscomponent.md)
- [Vehicle3DComponent](classes/vehicle3dcomponent.md)
- [UIComponent](classes/uicomponent.md)
- [UIContainerComponent](classes/uicontainercomponent.md)
- [UILayoutComponent](classes/uilayoutcomponent.md)
- [WaterComponent](classes/watercomponent.md)
- [WaterExclusionComponent](classes/waterexclusioncomponent.md)

## Core

- [ComputeRender](classes/computerender.md) (C++ only)
- [Engine](classes/engine.md)
- [EntityManager](classes/entitymanager.md)
- [EntityRegistry](classes/entityregistry.md)
- [Input](classes/input.md)
- [Log](classes/log.md)
- [Scene](classes/scene.md)
- [System](classes/system.md)

## I/O

- [Data](classes/data.md)
- [File](classes/file.md)
- [FileData](classes/filedata.md)
- [UserSettings](classes/usersettings.md)

## Managers

- [BundleManager](classes/bundlemanager.md)
- [SceneManager](classes/scenemanager.md)

## Math

- [AABB](classes/aabb.md)
- [Angle](classes/angle.md)
- [Matrix3](classes/matrix3.md)
- [Matrix4](classes/matrix4.md)
- [OBB](classes/obb.md)
- [Plane](classes/plane.md)
- [Quaternion](classes/quaternion.md)
- [Ray](classes/ray.md)
- [Rect](classes/rect.md)
- [Sphere](classes/sphere.md)
- [Vector2](classes/vector2.md)
- [Vector3](classes/vector3.md)
- [Vector4](classes/vector4.md)

## Objects

- [Bone](classes/bone.md)
- [Bone2D](classes/bone2d.md)
- [IK2D](classes/ik2d.md)
- [IK3D](classes/ik3d.md)
- [Camera](classes/camera.md)
- [Fog](classes/fog.md)
- [Light](classes/light.md)
- [Light2D](classes/light2d.md)
- [Lines](classes/lines.md)
- [Mesh](classes/mesh.md)
- [Mirror](classes/mirror.md)
- [Model](classes/model.md)
- [Object](classes/object.md)
- [Occluder2D](classes/occluder2d.md)
- [Points](classes/points.md)
- [ReflectionProbe](classes/reflectionprobe.md)
- [Shape](classes/shape.md)
- [SkyBox](classes/skybox.md)
- [Sound](classes/sound.md)
- [Sprite](classes/sprite.md)
- [Terrain](classes/terrain.md)
- [Tilemap](classes/tilemap.md)
- [Water](classes/water.md)
- [WaterExclusion](classes/waterexclusion.md)

### UI

- [Button](classes/button.md)
- [Container](classes/container.md)
- [Image](classes/image.md)
- [Panel](classes/panel.md)
- [Polygon](classes/polygon.md)
- [Progressbar](classes/progressbar.md)
- [Scrollbar](classes/scrollbar.md)
- [ScrollView](classes/scrollview.md)
- [Text](classes/text.md)
- [TextEdit](classes/textedit.md)
- [TextStyles](classes/textstyles.md)
- [UILayout](classes/uilayout.md)

## Other

- [ActionFrame](classes/actionframe.md)
- [Base64](classes/base64.md)
- [Color](classes/color.md)
- [EntityHandle](classes/entityhandle.md)
- [FramebufferRender](classes/framebufferrender.md)
- [InstanceData](classes/instancedata.md)
- [LineData](classes/linedata.md)
- [MeshPolygon](classes/meshpolygon.md)
- [OverallBuildProgress](classes/overallbuildprogress.md)
- [PointData](classes/pointdata.md)
- [PolygonPoint](classes/polygonpoint.md)
- [PostProcessPass](classes/postprocesspass.md)
- [RayReturn](classes/rayreturn.md)
- [ResourceBuildInfo](classes/resourcebuildinfo.md)
- [ResourceProgress](classes/resourceprogress.md)
- [TerrainFoliageLayer](classes/terrainfoliagelayer.md)
- [TextureLoadResult](classes/textureloadresult.md)
- [TextureRender](classes/texturerender.md)
- [ThreadPoolManager](classes/threadpoolmanager.md)
- [TileData](classes/tiledata.md)
- [TileRectData](classes/tilerectdata.md)

## Particles

- [ParticleAccelerationInitializer](classes/particleaccelerationinitializer.md)
- [ParticleAccelerationModifier](classes/particleaccelerationmodifier.md)
- [ParticleAlphaInitializer](classes/particlealphainitializer.md)
- [ParticleAlphaModifier](classes/particlealphamodifier.md)
- [ParticleBurst](classes/particleburst.md)
- [ParticleColorGradient](classes/particlecolorgradient.md)
- [ParticleColorGradientStop](classes/particlecolorgradientstop.md)
- [ParticleColorInitializer](classes/particlecolorinitializer.md)
- [ParticleColorModifier](classes/particlecolormodifier.md)
- [ParticleLifeInitializer](classes/particlelifeinitializer.md)
- [ParticlePositionInitializer](classes/particlepositioninitializer.md)
- [ParticlePositionModifier](classes/particlepositionmodifier.md)
- [ParticleRotationInitializer](classes/particlerotationinitializer.md)
- [ParticleRotationModifier](classes/particlerotationmodifier.md)
- [Particles](classes/particles.md)
- [ParticleScaleInitializer](classes/particlescaleinitializer.md)
- [ParticleScaleModifier](classes/particlescalemodifier.md)
- [ParticleSizeInitializer](classes/particlesizeinitializer.md)
- [ParticleSizeModifier](classes/particlesizemodifier.md)
- [ParticleSpriteInitializer](classes/particlespriteinitializer.md)
- [ParticleSpriteModifier](classes/particlespritemodifier.md)
- [ParticleVelocityInitializer](classes/particlevelocityinitializer.md)
- [ParticleVelocityModifier](classes/particlevelocitymodifier.md)

## Physics

- [Body2D](classes/body2d.md)
- [Body3D](classes/body3d.md)
- [Character2D](classes/character2d.md)
- [Character3D](classes/character3d.md)
- [Collider3D](classes/collider3d.md)
- [CollideShapeResult3D](classes/collideshaperesult3d.md)
- [Contact2D](classes/contact2d.md)
- [Contact3D](classes/contact3d.md)
- [Joint2D](classes/joint2d.md)
- [Joint3D](classes/joint3d.md)
- [Manifold2D](classes/manifold2d.md)
- [PhysicsSystem](classes/physicssystem.md)
- [Ragdoll2D](classes/ragdoll2d.md)
- [Ragdoll3D](classes/ragdoll3d.md)
- [SoftBody3D](classes/softbody3d.md)
- [Vehicle3D](classes/vehicle3d.md)

## Scripting

- [ScriptBase](classes/scriptbase.md)

## Services

- [AdMob](classes/admob.md)
- [InAppPurchase](classes/inapppurchase.md)
    - [PricingPhase](classes/inapppurchase.md#pricingphase)
    - [ProductDetails](classes/inapppurchase.md#productdetails)
    - [ProductOffer](classes/inapppurchase.md#productoffer)
    - [PurchaseDetails](classes/inapppurchase.md#purchasedetails)
- [WebPortal](classes/webportal.md)
- [Network](classes/network.md)
- [NativePlugin](classes/nativeplugin.md)
    - [Plugin](classes/nativeplugin.md#plugin)
    - [PluginValue](classes/nativeplugin.md#pluginvalue)

## Systems

- [ActionSystem](classes/actionsystem.md)
- [AudioSystem](classes/audiosystem.md)
- [MeshSystem](classes/meshsystem.md)
- [NetworkSystem](classes/networksystem.md)
- [RenderSystem](classes/rendersystem.md)
- [SubSystem](classes/subsystem.md)
- [UISystem](classes/uisystem.md)

## Textures

- [Framebuffer](classes/framebuffer.md)
- [Material](classes/material.md)
- [Texture](classes/texture.md)
- [TextureData](classes/texturedata.md)
