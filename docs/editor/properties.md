---
description: Using the Properties window to inspect, edit, and configure entity components in Doriax.
---

# Properties & Components

The **Properties window** displays every component attached to the selected entity and
lets you read and change their values. It is the primary place to configure transforms,
materials, physics, scripts, UI layout, audio, animations, and any other component
data.

![The Properties window showing a model's Transform, MeshComponent, and ModelComponent](../assets/screenshots/properties-components.png)

## Selecting an entity

Click an entity in the **Structure panel** or directly in the **Scene view** to select
it. The Properties window updates immediately to show its components.

The field at the top holds the entity name: edit it to rename the entity, or press
**F2** anywhere in the scene windows to jump straight into it with the name selected.
With several entities selected the field is read-only; with none selected, the window
shows the [scene settings](#scene-settings) instead and the same field renames it.

While a scene is playing, an entity the game created (drawn in green in the
[Structure panel](structure.md#while-playing)) is shown read-only: you can watch its
values change, but not rename it, edit its fields, or add and remove components, because
**Stop** destroys it.

## Adding components

Use the **New component** button at the top of the Properties window. A searchable
dialog lists all available component types grouped by category; type in its search
field to narrow the list. Components are added to the entity immediately and their
defaults appear in the panel for editing.

![The Add new component dialog](../assets/screenshots/properties-add-component.png)

## Component groups

The dialog groups the components into these categories:

| Category | Components |
| --- | --- |
| **Core** | Transform |
| **Rendering** | Mesh, Light, Camera, Sky, Fog, Mirror, Reflection Probe, Water, Water Exclusion, Model, Terrain, Instanced Mesh |
| **User Interface** | UI Base, UI Layout, UI Container, Image, Text, Button, Panel, Scrollbar, Scroll View, Progressbar, Text Edit |
| **2D Graphics** | Sprite, 2D Light, 2D Occluder, Sprite Animation, Tilemap, Polygon, Mesh Polygon |
| **Primitives** | Points, Lines, Particles |
| **Physics** | 2D Physics Body, 3D Physics Body, 2D Joint, 3D Joint, 2D Character, 3D Character, 3D Soft Body, 3D Ragdoll, 2D Ragdoll, 3D Vehicle |
| **2D Skeleton** | 2D Bone, 2D IK, 2D Skin |
| **Animation** | Animation, Action, Timed Action, Alpha / Color / Position / Rotation / Scale Action, Bone, Skin, 3D IK, Keyframe Tracks, Morph / Rotate / Scale / Translate Tracks |
| **Sound & Script** | Sound, Script, Network |

## Editing component fields

Most fields are edited with the mouse or keyboard directly in the panel:

| Field type | Editing method |
| --- | --- |
| Numbers (float, int) | Click and drag, or click without dragging to type a value |
| Vectors (Vector2, Vector3) | Per-component drag or type fields |
| Colors | Color picker with RGBA, HSV, and hex fields |
| Booleans | Toggle checkbox |
| Strings | Inline text input |
| Fonts | Pick or drag a TTF/OTF/TTC file for the main font; use the stacked layers button for ordered fallback fonts |
| Textures / assets | Drag from the Resources Browser, type the asset path, or pick a **camera** as the source (camera button / drag a camera entity) for render-to-texture. For image sources, a sliders button opens the **Texture Settings** popup (filter, wrap, alpha border and SVG scale) |
| Entity references | Drag an entity from the Structure panel |
| Enumerations | Drop-down selection |

Number fields show only the decimals a value needs, up to three in most of them: `0.026`,
`1.5`, `1280`. A field too narrow for the whole number shows fewer, and the text box that
opens when you click it still has them all. While you drag a field it keeps its trailing
zeros, so the digits hold their place. A value typed with more decimals is kept as typed,
and shown rounded.

A typed number can also be a math expression, such as `288*3` or `(10+5)/2`. Number fields
accept `+`, `-`, `*`, `/`, and parentheses, and integer fields round the result. The value
is applied when you press **Enter** or **Tab**, or click somewhere else, and **Esc** cancels
the edit. An expression that can't be calculated leaves the value unchanged. This works in
every number field of the editor, not only in Properties.

![The color picker](../assets/screenshots/properties-color-picker.png)

When a field differs from the component's default value, a small reset arrow appears next
to its label; clicking it restores the default. Edits apply to every selected entity and
every change is undoable.

On a button, the UIComponent **Color** and **Texture** are greyed out: the button replaces
them with the ones of its current state whenever it loads or changes state. Set **Color
Normal** and **Texture Normal**, and the hovered, pressed and disabled ones, in the
ButtonComponent instead. MCP agents are refused those two fields on a button for the same
reason.

A texture field set to a camera shows that camera's live output (render-to-texture). The
camera is switched to render-to-texture automatically and can no longer be the scene's
main camera. This is the manual building block behind effects like minimaps and monitors;
for reflections, prefer the [Mirror component](#mirror-component), which manages its own
camera.

The Transform of an entity that draws something, or has children, has a **Layers** grid, and
each camera a **Cull Mask** grid, of the 20 [render layers](../manual/rendering-pipeline.md#render-layers):
a camera draws the entities that share a lit button with it. An entity with no layer set follows
its parent, and shows those layers dimmed; so do the layers only part of a selection has. Hover a
button to see its number and what it does. The scene view always shows every layer, while a
camera's **Preview** and Play use its mask.

A camera's **Pixel Snap** group draws what it sees on whole pixels of its target, for pixel
art: **View** and **Transforms** on an orthographic or UI camera, **Vertices** on every camera.
See [Pixel snapping](../manual/multiple-resolutions.md#pixel-snapping). The scene's **Fixed
Resolution** group adds **Integer Scale** and **Smooth Scroll**.

Once a camera is in render-to-texture mode, its own properties gain a **Render Target**
section for setting the framebuffer **Width**, **Height**, and sampling **Filter**
(Nearest or Linear). These control the resolution and look of the output texture, are
saved with the scene, and are applied in exported projects.

A camera's properties also list the view [shader parameters](../manual/shader-files.md#in-the-editor)
the scene's shaders declare, such as the opening of the engine's see-through, under
**Shader Parameters**.

When the field holds an image texture (not a camera link or an empty slot), a sliders
button next to the camera button opens the **Texture Settings** popup:

* **Min Filter** / **Mag Filter** — sampling filters for minification and magnification.
  Picking a mipmap variant for Min Filter enables mipmap generation for the texture.
  **Linear Mipmap Anisotropic** also keeps a surface sharp at low angles, with the samples
  of the project's [Anisotropic Filtering](project-settings.md#canvas) setting.
* **Wrap U** / **Wrap V** — wrapping mode per texture axis. A new image on a sprite,
  tilemap, mesh polygon, UI image or button gets **Clamp to Edge**, also what the reset arrow
  restores there; other textures repeat. With several entities selected, each one resets to its
  own default.
* **Alpha Border** — whether transparent pixels next to visible ones take their color on
  load, so filtering does not draw a dark outline. **Auto** fixes sprites, tilemaps, polygons,
  UI and particles and keeps 3D materials as they are; see
  [Texture.alphaBorder](../reference/classes/texture.md#alphaborder).
* **SVG Scale** (only for `.svg` sources) — a multiplier on the vector's intrinsic size
  (a drag field plus 0.5×–4× presets), so the image rasterizes crisp when drawn larger or
  on high-DPI displays. The scale is stored on the texture reference, so different slots
  can use the same SVG at different resolutions.

![The Texture Settings popup](../assets/screenshots/properties-texture-settings.png)

Like any other field, each row shows the reset arrow when it differs from the component's
default, and the settings are saved with the scene and applied in exported projects. See
[Vector images (SVG)](../manual/resources-and-assets.md#vector-images-svg) for the
underlying behavior.

## Text fonts

The Text component's **Font** row controls the main font. Pick a `.ttf`, `.otf`, or
`.ttc` file with the folder button, drag one from the Resources Browser, or use the
clear button to return to the built-in default. Font files must be inside the project's
[assets directory](project-workflow.md#assets-and-lua-directories).

The stacked layers button opens **Additional fonts** with three fallback slots. The
engine tries **Fallback 1**, **Fallback 2**, and **Fallback 3** in order whenever the
main font does not contain a character; empty slots are skipped, and the built-in Roboto
and Arabic fonts finish the chain. Each slot has its own picker, drag target, clear
button, and reset action. A highlighted layers button means at least one fallback is
configured.

Dropping a font directly onto a Text entity in the Scene view replaces only the main
font and keeps its fallbacks. The preview is live and the final assignment is undoable.
Every slot is saved, generated into exported scene and bundle code, included in asset
path updates, and copied with the project assets.

The editor's AI assistant also treats a Font property as this ordered chain. A full-chain
edit replaces the main font and fallbacks, clearing slots omitted from the request; a
main-font-only edit preserves the current fallbacks. The assistant accepts only safe,
project-relative font paths inside the assets directory.

See [Text and fonts](../manual/user-interface.md#text-and-fonts) for runtime behavior and
the [Text API](../reference/classes/text.md#font) for C++ and Lua access.

## Rich text

With **Rich Text** checked, the Text component reads BBCode tags such as `[b]bold[/b]` in its
text. [Rich Text](../manual/rich-text.md) has every tag.

![The Text component with rich text on: tag buttons, style fonts, icons, outline and selection](../assets/screenshots/properties-rich-text.png)

| Row | What it does |
| --- | --- |
| Buttons over **Text** | Put tags around the selected part: bold, italic, underline, a color from a picker, a link, an icon from the list and an effect |
| **Align** | Alignment of the paragraphs, for plain texts too |
| **Visible** | Characters that show, for a [typewriter](../manual/rich-text.md#typewriter); `-1` shows all |
| **Bold**, **Italic**, **Bold Italic** | Font files for those tags. Empty ones are made from the main font |
| **Icons** | The [sprite sheet](sprite-sheets.md) or texture that `[img=name]` takes its icons from |
| **Outline Size / Color**, **Shadow Offset / Color** | A line around the letters and a shadow, for plain texts too |
| **Selectable** | Lets the player [select and copy](../manual/rich-text.md#selecting-and-copying) the text |

Tags the text can't read, mostly typing mistakes, are listed under the box after **Not read as
tags**. Font and image files named in tags count as used by the scene: they are exported with it,
and renaming one in the Resources Browser updates the tag.

## Model component

The **Model** component loads a GLTF/GLB/OBJ/FBX file onto the entity (an FBX through
its [glTF conversion](../manual/3d-graphics.md#fbx-models)). Multi-node GLTF
files usually create child entities under the model root — the full node tree when the
file has animation clips or more than one skin, otherwise one child mesh per mesh node.
See [3D Graphics — GLTF node hierarchy](../manual/3d-graphics.md#gltf-node-hierarchy).

| Control | Purpose |
| --- | --- |
| **Model File** | Path to the model asset (browse or drag from Resources) |
| **Skeleton** | Optional skeleton entity reference |
| **Animations** | Clips imported with the model |

For static multi-node models that need same-entity features such as
[Instanced Mesh](#instanced-mesh), use **Merge static model** on the entity in
[Structure](structure.md#merge-static-model) (or **Restore model mesh children** to undo).
That sets the serialized `mergeStaticMeshes` flag and reloads the model in one undoable
step. See [3D Graphics — Merging static model meshes](../manual/3d-graphics.md#merging-static-model-meshes).

Setting **Model File** rebuilds the child entities. Re-assigning the **same** file keeps
what you made of them: parts with components of their own, or that something refers to, are
kept and refreshed in place, parts you
[moved in Structure](structure.md#organizing-the-parts-of-a-model) stay where you put them,
and entities attached to bones or parts are kept in every case. See
[3D Graphics — Reloading a rearranged model](../manual/3d-graphics.md#reloading-a-rearranged-model).

Each skinned mesh of a model gets a **Skin** component with its bone matrices. The loader
adds and fills it, so Properties only shows how many bones the skin has. A mesh without
one draws rigid, in its bind pose. Scenes save the Skin only for meshes you build
yourself; a model rebuilds its skins when it loads.

## Instanced Mesh

**Instanced Mesh** draws many copies of the *same entity's* mesh geometry with per-instance
transforms. Add it from **New component**, then populate the instance list in Properties
or from script via `Mesh::createInstancedMesh` / `addInstance`.

Instancing only uses geometry on the entity that owns the component. If a Model still
stores its meshes as child entities (the default multi-node or animated GLTF layout), the
editor shows a warning and writes to the Output panel: instances will not render until you
[merge the static model](structure.md#merge-static-model).

| Property | Purpose |
| --- | --- |
| **Max Instances** | GPU instance-buffer capacity |
| **Billboard** / **Cylindrical Billboard** | Turn every instance to face the camera |
| **Cull Instances** | Skip instances outside the camera and shadow views. Turn off for shaders that move instances away from their bounds |
| **GPU Culling** | Requests [indirect draws](../manual/rendering-pipeline.md#gpu-culling) for opaque single-submesh batches. Off by default. Requires **Cull Instances**. |
| **Occlusion Culling** | Use [hierarchical depth](../manual/rendering-pipeline.md#occlusion-culling) to skip hidden instances in the main color pass. Requires **GPU Culling** and depth from GTAO, SSR or water. Off by default. |
| **Cull Distance** | Drop instances farther than this from the main camera, in world units; `0` = unlimited. A hard cut, so hide it with fog. Needs Cull Instances |
| **Distance Fade** | Shrink instances between **Fade Start** and **Fade End** (model-space distance) instead of popping. Fade End must be greater than Fade Start |

With the entity selected, click an instance in the viewport to select it, move it with the
gizmo, or remove it with **Delete**. [Precise selection](scene-view.md#precise-selection)
selects several. Billboard instances are picked and outlined as they
face the view, while the gizmo keeps the entity's axes.

A clone mark next to the entity in Structure indicates the instance count. See
[Rendering Pipeline — GPU instancing](../manual/rendering-pipeline.md#gpu-instancing).

## Mesh materials and IBL

The **Mesh** component exposes rendering flags beyond per-submesh material slots:

| Property | Purpose |
| --- | --- |
| **Receive IBL** | When enabled, the mesh is lit with image-based lighting (diffuse irradiance + specular reflections) in addition to punctual lights — from the scene's Sky environment, from a [Reflection Probe](../reference/classes/reflectionprobe.md) covering it, or both. Sky lighting requires a Sky entity with a cubemap texture. |
| **Receive Lights** | Master switch for dynamic lighting (must be on for IBL to apply). Turn it off for an unlit mesh that shows its colours as they are, like a glow or a light beam. |
| **Cast / Receive Shadows** | Shadow map participation. |
| **Shadow Faces Light** | Shown for a billboard that casts shadows. On, its shadow turns to the light and keeps its full shape; off, the billboard casts the shadow the main camera sees, turning with the camera. See [Mesh.shadowsBillboard](../reference/classes/mesh.md#shadowsbillboard). |
| **Detail Levels** | Let this mesh use [simplified meshes](../manual/rendering-pipeline.md#mesh-detail-lod) while the scene's Mesh Detail is on. Turn off to always keep it at full detail. |
| **Detail Bias** | Scales how far detail is kept: above 1 keeps it longer, below 1 drops it sooner. Shown only while the scene's Mesh Detail is on. |
| **Render in Probes** | Whether the mesh appears in [Reflection Probe](../reference/classes/reflectionprobe.md) captures. Turn it off so an object wrapped around a probe is not seen in its own reflection. |
| **Sort Offset** | Shown while **Transparent** is on or the mesh's shader reads the scene. Brings the mesh nearer in the transparent draw order, in world units, so a higher value draws it over the others. See [Mesh.sortOffset](../reference/classes/mesh.md#sortoffset). |

Effects such as wind, see-through or a dissolve are [shader files](custom-shaders.md#the-shader-row)
given to the mesh's materials. While one of them moves vertices, the mesh shows a
**Vertex Offset** section with **Max Offset**, the longest distance they move a vertex; turn
its checkbox off for no limit.

Each **Submesh** section contains a **Material** row with a shaded preview sphere. The
preview reflects the current **Receive IBL** setting so you can see environment
reflections before entering play mode.

On a mesh that came from a model file, every field you change in the Submesh section is
kept as an override on the model and re-applied whenever the file reloads, while the
fields you leave alone keep following the file. Geometry and submeshes always come from
the file, so these meshes show **From model file** instead of **Create Shape**, and
submeshes can't be added or removed. See
[3D Graphics — Editing an imported model's submeshes](../manual/3d-graphics.md#editing-an-imported-models-submeshes).

Expand the Material row to edit **Alpha Mode** and **Alpha Cutoff** alongside the base
colour, textures, metallic, and roughness controls:

![An expanded PBR material with its base, metallic-roughness, occlusion, and normal textures](../assets/screenshots/properties-pbr-material.png)

| Alpha mode | Use |
| --- | --- |
| **Auto** | Compatibility mode for editor-created and older materials. Texture/factor alpha can select transparent rendering automatically. |
| **Opaque** | Render the material fully opaque, regardless of base-colour alpha. |
| **Mask** | Cut out pixels below **Alpha Cutoff**; useful for leaves, hair cards, fences, and similarly sharp-edged transparency. |
| **Blend** | Render smooth or partial transparency through the transparent pass. Depth testing stays on; depth writes are off in the colour pass. |

**Alpha Cutoff** ranges from `0` to `1`, defaults to `0.5`, and only affects **Mask**.
Masked cutouts use the same threshold in the visible surface, shadows, depth, and SSR
G-buffer.

**Leaf Transmission** (`0`–`1`, default `0`) lets light through a thin surface when it
is lit from behind — backlit foliage. Leave it at `0` on bark, trunks, and solid
geometry. Like the other material fields it is stored as an override on imported models;
a glTF can also carry it as the material extra `doriax_foliage_transmission`. See
[3D Graphics — PBR materials](../manual/3d-graphics.md#pbr-materials).

For explicit **Opaque**, **Mask**, and **Blend** modes, the engine derives **Texture
Shadow** from the alpha mode: it is enabled for Mask and disabled for the other two.
The separate **Texture Shadow** checkbox remains meaningful in **Auto** mode for legacy
materials and sprites.

**Metallic Factor** and **Roughness Factor** multiply the blue and green channels of
**Met. Roug. Texture**. A new material starts matte, with **Metallic Factor** at `0`:
raise it to `1` when that texture has a metallic map, or the map's metal stays hidden.

### Linking material files

The Material row supports three workflows:

1. **Edit inline** — expand the material section and change factors and textures directly
   in the scene (values stored on the mesh component).
2. **Link to a file** — drag a `.material` file from the Resources Browser onto the
   Material row or preview; the mesh submesh links to that file and reloads when it
   changes on disk.
3. **Create a shared file** — drag the material preview **from Properties into the
   Resources Browser**; the editor writes a new `.material` file and links the submesh
   to it automatically.

When linked, the material name shows the file name and an **unlink** button (broken
chain icon) appears. Unlinking keeps the current values on the mesh but stops syncing
with the file.

![A submesh linked to the terrain material file](../assets/screenshots/properties-material-link.png)

You can also drop a single **image** onto the Material row to assign only the base colour
texture without replacing the rest of the material.

## Custom shaders

A mesh's materials, and UI, Points, Lines, Sky and Water components, have a **Shader** row
for a [shader file](../manual/shader-files.md) or a [shader graph](shader-graphs.md). It
shows **None** for the engine's shader; **New** writes a shader file or a graph of the
right type and opens it, and the other buttons list the engine's shader files, pick a
file, copy an engine one into the project, open the file, and remove it. You can also
drag a `.glsl` or `.shader` from the Resources Browser onto the row. A water's one file
also draws the fade seen from below its surface — see
[Custom Shaders — Water shaders](custom-shaders.md#water-shaders).

Each shader gets a **Parameters** section below its row with one field per `#pragma param`
line it declares. A material keeps its own values, and a component its own; they are
scriptable through `setShaderUniform`. See
[Custom Shaders — Shader parameters](custom-shaders.md#shader-parameters).

A scene can also define a **default custom shader per type** (in the scene settings'
**Default Shaders** section). Components with no shader of their own inherit it, and their
Shader row shows its name followed by *(scene default)*. A shader assigned on the component
always takes priority over the scene default. When the default declares parameters, the
section has fields for them too: those values belong to the scene, and an inheriting
component reads them for every parameter it does not set itself.

The scene settings also have a **Post-processing** section: an ordered list of fullscreen
passes, each one a post-process shader file or graph under a collapsible header with reorder and remove
buttons, and an enable checkbox in its Shader row. Each `#pragma param` the pass declares
becomes a field here.

See [Custom Shaders](custom-shaders.md) for the full workflow, scene defaults and
post-process passes.

![The Post-processing section with one pass and its parameters](../assets/screenshots/properties-postprocess.png)

## Sky component

The **Sky** component controls the scene cubemap background and the IBL environment:

![A Sky component using six separate cubemap face files](../assets/screenshots/properties-sky.png)

| Property | Purpose |
| --- | --- |
| **Visible** | Draw the sky in the viewport. When off, the sky is hidden but still feeds IBL to meshes with **Receive IBL** enabled. |
| **Texture** | Cubemap source: six faces, or a single image that is a cross of them (4:3 or 3:4) or a panorama (2:1). A `.hdr` image keeps what is brighter than white. Changing it rebuilds IBL maps. |
| **Color** | Tint multiplied with the sky texture. |
| **Intensity** | Multiplies the light of the sky, as drawn and on what it lights. It is the exposure of a `.hdr` image. |
| **Rotation** | Rotate the sky around the Y axis. |

Use **Default sky** to restore the built-in editor cubemap.

## Mirror component

The **Mirror** component turns its mesh into a planar reflection surface. Add it to a flat
mesh (a [Wall](structure.md#basic-shapes) works out of the box), or use the **Mirror**
entry in the Structure create menu, which sets up the wall and component together.

| Property | Purpose |
| --- | --- |
| **Normal** | The reflecting surface direction in the mesh's local space (default `+Z`, matching a Wall). It is rotated with the entity to form the world mirror plane. |
| **Cull Mask** | The [render layers](../manual/rendering-pipeline.md#render-layers) the mirror reflects, whatever the camera looking at it draws. |

The reflection camera is created and managed by the engine — there is nothing else to
wire. If the reflection is clipped on the wrong side, flip the sign of **Normal**. See
[Rendering Pipeline — Mirrors and planar reflections](../manual/rendering-pipeline.md#mirrors-and-planar-reflections)
for how it works and its cost.

## Reflection Probe component

The **Reflection Probe** component gives meshes inside its box-shaped influence volume a
local reflection environment instead of the global sky — see
[Rendering Pipeline — Reflection probes](../manual/rendering-pipeline.md#reflection-probes)
for how probes are selected, blended, and captured.

| Property | Purpose |
| --- | --- |
| **Mode** | **Static** (authored cubemap, or captured once at load) or **Dynamic** (re-captured at runtime). |
| **Update** | *(dynamic)* Capture policy: On Load, On Move, Interval, or Manual. |
| **Update Interval** | *(dynamic, Interval)* Seconds between captures. |
| **Cubemap** | *(static)* Authored six-face cubemap; leave empty to capture at load. |
| **Intensity** | Reflection strength multiplier. |
| **Priority** | Higher-priority probes win where influence boxes overlap. |
| **Box Offset / Box Size** | The influence volume, in the entity's local space. The cubemap is always captured at the entity origin. |
| **Blend Distance** | Fade band at the box edges where the probe blends into the sky IBL. |
| **Resolution** | Capture face size (16–1024). |
| **Near / Far** | Capture camera clip planes. |
| **Include Sky** | Whether the sky appears in captures. |

Selecting the probe draws its influence box in the viewport — cyan for static, purple for
dynamic — with a gold marker at the capture origin when **Box Offset** moves the box away
from it. The **Refresh Probe** button forces a re-capture (or re-bake of the authored
cubemap) regardless of mode.

## Water component

The **Water** component draws an animated water surface at the entity's height. Use the
**Water** entry in the Structure create menu, or add the component to any entity with a
Transform. See [Rendering Pipeline — Water](../manual/rendering-pipeline.md#water) for how
each feature is drawn and what it costs.

Under the **Shader** row, the fields are grouped into sections:

| Section | Property | Purpose |
| --- | --- | --- |
| **Surface** | **Size** | Width (X) and depth (Z) of the surface, centred on the entity and scaled by its transform. |
| | **Subdivisions** | Grid cells along each side (16–512). A wave needs about four of them to move the surface, a shorter one only shades it. With Adaptive Grid, the cells across each ring (32–256). |
| | **Adaptive Grid** | Draws rings of cells around each camera, small near it and larger with the distance, so a water of any size keeps its waves. |
| **Color** | **Shallow Color** | Colour of shallow water. With Refraction or Underwater, also the tint of the scene seen through it. |
| | **Deep Color** | Colour the water turns to as it deepens. |
| | **Depth Fade** | Depth where the deep colour takes over. Shallower water is lighter and clearer. |
| **Waves** | **Type** | Simple sums four waves. Ocean sums thousands of them, as the wind raises them on the open sea. |
| | **Height** | How far the crests rise above the water level. |
| | **Length** | Length of the longest wave, or of the main waves of an ocean. Longer waves also travel faster. |
| | **Max Length** | *(Ocean)* The longest the waves will be. Length can then change during Play without a jump. `0` for the length itself. |
| | **Speed** | Multiplier on the wave travel speed. |
| | **Direction** | Angle around Y the waves travel toward, in degrees. `0` is `+X`. |
| | **Steepness** | `0` gives round waves, `1` sharp crests. Lowered where the waves would fold over. |
| | **Spread** | *(Ocean)* How far the waves turn from the direction. `0` for long even crests, `1` for waves that run every way. |
| | **Resolution** | *(Ocean)* Texels across the maps of the waves (64, 128, 256). More of them repeat farther away and cost four times as much each step. |
| **Surf** | **Height** | Height of the waves that come in, break, and run up the beaches of the terrains, `0` for none. Best with Depth Effects and Refraction. |
| | **Period** | *(Surf)* Seconds between two waves. High ones take longer. |
| | **Ground Layers** | *(Surf)* The entity layers whose meshes are ground for the surf too. For what stands still, not for boats. A warning shows while the scene has no ground. |
| **Ripples** | **Normal Map** | Tiling normal map of the small ripples; the built-in one when empty. One left at Linear is sampled with mipmaps, so distant ripples do not shimmer. |
| | **Tile Size** | World size of one tile of the normal map. |
| | **Strength** | How much the ripples bend the lighting and reflections. |
| | **Speed** | How fast the ripple layers drift. |
| **Reflection** | **Reflectivity** | Strength of the reflection. |
| | **Specular** | Strength of the sun glints. |
| | **Roughness** | Spread of the sun highlight. Low values give sharp glints. |
| | **Receive Shadows** | Shadows of the scene lights darken the glints and the light under the surface. |
| | **Planar Reflection** | Reflects the scene, not only the sky. Draws the scene a second time at half resolution. |
| | **Distortion** | *(Planar Reflection)* How much the ripples bend the reflection. |
| | **Cull Mask** | *(Planar Reflection)* The [render layers](../manual/rendering-pipeline.md#render-layers) the reflection draws. |
| **Refraction** | **Refraction** | Shows the scene behind the water, bent by the ripples and tinted by the water it crosses. Copies the scene once per frame. |
| | **Distortion** | *(Refraction)* How much the ripples bend the scene behind the water. |
| | **Caustics** | *(Refraction)* Brightness of the sunlight patterns on the floor seen through the water, 0 turns them off. Needs Depth Effects. |
| | **Caustics Scale** | *(Refraction)* World size of one cell of the caustics. |
| **Underwater** | **Underwater** | A camera below the surface sees the scene fade into the water with distance. |
| **Foam** | **Depth Effects** | Shore foam, soft edges, and depth tint from the scene depth. Adds a depth pass when GTAO and SSR are off. |
| | **Foam Color** | Colour of the foam. |
| | **Foam Texture** | Tiling pattern of the foam: white stays the longest, dark shows only where the foam is dense. The built-in cells when empty. |
| | **Foam Scale** | World size of one tile of the foam texture, or of three built-in cells. |
| | **Shore Foam** | Water depth the shore foam covers. Needs Depth Effects. |
| | **Crest Foam** | How much of the surface breaks into whitecaps, `0` for none. |
| **Buoyancy** | **Buoyancy** | Floats the dynamic bodies that have Body3D buoyancy. |
| | **Depth** | *(Buoyancy)* How far below the surface bodies still float, `0` has no bottom. Where waters overlap, the one with the highest bottom is used. |
| **Wake** | **Area** | World size of the square around the camera that keeps the wakes of moving Water Exclusions. Larger reaches farther with less detail. |
| | **Fade** | Seconds a wake takes to fade. |

In the editor the waves and ripples hold still while the scene is stopped or paused, and
move during Play. To keep the editor view clear when the camera dips below the surface,
turn on **Disable underwater** in the [viewport settings](scene-view.md#viewport-settings).

A dynamic [3D Physics Body](../manual/physics.md#buoyancy) floats on the water once its
**Buoyancy** is above `0`, unless the water's own **Buoyancy** is off.

## Water Exclusion component

The **Water Exclusion** component keeps water out of a volume: the water surface is not drawn
inside it, a camera inside sees no underwater fade, and the dynamic bodies inside get no
buoyancy. Add it to a boat to keep the waves out of it, or create a **Water Exclusion**
entity from the Structure create menu for a volume of its own. See
[WaterExclusion](../reference/classes/waterexclusion.md).

| Property | Purpose |
| --- | --- |
| **Shape** | **Hull** wraps the meshes of this entity, like a boat, and follows them when they change. **Box** and **Sphere** fill a volume of their own. |
| **Center** | *(Box, Sphere)* Centre of the volume in local space. |
| **Size** | *(Box, Sphere)* Width, height, and depth of the volume in local space. |

A Hull on an entity without meshes shows *No mesh on this entity to wrap*. While selected,
the volume is drawn as an orange wireframe.

Under **Wake**, the volume leaves a [wake](../reference/classes/waterexclusion.md#wakefoam-wakewaves)
on the water while it moves. It is made only during Play, from how the entity moves.

| Property | Purpose |
| --- | --- |
| **Foam** | Foam left behind and along the sides while moving, more near hull speed. `0` leaves none, up to `2`. |
| **Waves** | Kelvin wake waves left while moving. `0` leaves none, up to `2`. The water's **Fade** sets how long they last. |

## Scene settings

With no entity selected, Properties edits the scene. Lighting, shadows, GTAO, SSR,
fixed resolution, bloom, tone mapping, default shaders, and post-processing live here — see
[Rendering Pipeline](../manual/rendering-pipeline.md) for those. The scene values of
[shader parameters](../manual/shader-files.md#in-the-editor), such as the wind, are under
**Shader Parameters**.

![Scene settings with GTAO and SSR enabled](../assets/screenshots/properties-scene-settings.png)

The button beside the scene name shows its type and turns a 2D scene into a 3D one, or
back — see [Scene types](project-workflow.md#scene-types).

The **Physics** section sets the scene's [gravity](../manual/physics.md#gravity). In a 2D
scene it also has **Wind Enabled** and, once that is on, **Wind Velocity**: air in points per
second that blows on the 2D bodies marked **Affected by Wind** — see
[2D wind](../manual/physics.md#2d-wind).

The lighting block also includes these scene-wide performance settings.

| Section | Purpose |
| --- | --- |
| **Advanced Settings** | [Clustered Lighting](../manual/rendering-pipeline.md#clustered-lighting) adds up to 32 local lights to lit meshes in the main camera. [Compute Skinning](../manual/rendering-pipeline.md#compute-skinning) reuses deformed vertices across rendering passes. Both options are independent and off by default. |
| **Mesh Detail (LOD)** | Draw [simplified meshes](../manual/rendering-pipeline.md#mesh-detail-lod) when their geometric error no longer shows. **Enabled** is off by default, and while it is off no levels are built; **Threshold** is the allowed screen-space error in pixels (lower keeps more detail). |
| **Depth Prepass** | Write [depth before the opaque colour pass](../manual/rendering-pipeline.md#depth-prepass) so each pixel is shaded once. Off by default; pays off with heavy overdraw. |

Each mesh can still opt out with **Detail Levels** on the Mesh component.

## Scripts

Two buttons at the top of the Properties window create scripts:

- **New Script** — opens a dialog that generates the script files (Lua module, C++
  header + source, a [logic graph](logic-graphs.md), or a file of a plugin's
  [script type](../manual/editor-extensions.md#script-types)), adds a `ScriptComponent`
  if the entity lacks one, and links an enabled entry to the new files — all in one
  undoable step. Its **Attach existing** option links script files, a `.logic` graph or
  a plugin's script that already exist instead, without changing them.
- **New component → Script**, then **Add Script** inside the component — adds
  an *empty* Lua or C++ script entry without creating files, or with **Logic Graph**, or
  a plugin's script type, an entry for a matching file you pick. Use the entry's pencil
  button to set the class name and link existing header/source (or `.lua`, `.logic` or
  plugin script) files.

Each script entry shows an enable checkbox, buttons to open its files in the Code
Editor, and a right-click menu to reorder or remove it.

### Script properties

When a script is linked, the Properties window shows every property declared with the
`DPROPERTY` macro (C++) or in the `properties` table (Lua). These fields are serialized
with the scene and injected into the script instance at play and export time. A C++ enum
or a Lua property with `options` shows a dropdown, and a button declared by the script
calls one of its functions while the scene plays.

![A Lua script's entity-reference properties linked to other entities](../assets/screenshots/properties-script.png)

See [Creating Scripts](../manual/creating-scripts.md) for the full workflow and
[Script Properties](../manual/script-properties.md) for declaring and typing custom
script properties.

## Entity references

Some fields take another entity as their value. For example, a physics joint links two
Body entities, an action animates a target entity, and script properties of pointer types
show an entity picker. Drag the target entity from the Structure panel into the field,
or use the picker icon.

Which scene the entity can come from depends on the field:

| Field | Accepts |
| --- | --- |
| Component fields: joint `bodyA`/`bodyB`, action target, a collision shape's source entity, UI parts, and so on | Only entities of the **same scene**. The value is a bare entity ID, and entity IDs are numbered per scene. |
| Script entity properties ([pointer types](../manual/script-properties.md#entity-reference-pointers)) | Entities of the same scene, or of a child scene shown inline in the Structure panel. The reference also stores the other scene's ID. |

An entity from a child scene dropped on a component field is refused with the tooltip
*Entity belongs to another scene*. A joint can therefore never connect bodies in two
scenes, since each scene runs its own
[physics world](../manual/physics.md#physics-across-scenes).

A script property that points into another scene is resolved when the script starts.
That scene must already be built at that point, for example as a child scene of the same
stack. If it isn't, the property is `nil` in Lua, and `nullptr` in C++ with an error in
the log.

## Transform gizmo

Selecting a transform field highlights the corresponding gizmo in the Scene view.
You can edit numeric values in the Properties window and see the result in the viewport
at the same time, or manipulate the gizmo and watch the numbers update live.

## Undo / redo

Every property edit is recorded in the command history. Use **Ctrl+Z** / **Ctrl+Y** to
step back and forward through changes made in the Properties window or in the viewport.

## Best practices

- Prefer editor-exposed `DPROPERTY` fields for any value a designer should tune,
  rather than hard-coding it in script logic.
- Keep generated or runtime-only data out of serialized component fields.
- After changing physics, script, or animation fields, test in play mode immediately
  because those affect runtime behavior, not just visual appearance.
- Use [bundles](bundles.md) for repeated configured entity hierarchies so the same
  property values do not have to be re-entered manually in many scenes. For entities
  inside a bundle instance, the component header's right-click menu offers
  **Make Unique** (override this instance) and **Revert to Bundle** (re-link to the
  shared values).
