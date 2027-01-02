---
description: How Doriax keys shader variants, where a project's set is collected, and what to do when an exported build is missing one.
---

# Shader Variants

The engine does not ship a single mesh shader. It compiles one **variant** per feature
combination a scene actually uses — lit or unlit, with or without normals, tangents,
skinning, vertex colors, shadows, instancing — and each variant is a separate compiled
program. A build carries only the variants it was told to compile, so the set has to be
known before the export runs.

## How a variant is identified

A variant is a **shader type** plus a **property mask**. `mesh:Uv1,Puc,Shw,Nor,Tan,Aop`
is the lit, textured, shadowed, opaque mesh shader with tangents; `depth:Ski` is the
skinned depth pass that feeds shadow maps. That spelling is what
[`--shader`](../editor/command-line.md#shader-specs) accepts and what the
[Export Window](../editor/export.md#common-settings) **Shaders** list shows.

A [custom shader](../editor/custom-shaders.md), a shader file or graph, adds a third
dimension: the engine's shader with the file's hooks is compiled per property combination
as well, alongside the built-in variant it falls back to when the file fails to build.

## Where the set comes from

Each scene stores its variants in the `shaderKeys` field of its `.scene` file.
Saving merges variants from the scene's components and from objects the editor
has drawn into the stored list. This preserves variants learned during earlier runs.
A save drops entries for shader files or graphs deleted from the project. The settings
you try leave their variants in the list. The Export Window marks them, and
[**Forget Unused**](../editor/export.md#shaders) takes them out.

A [command-line export](../editor/command-line.md#shader-variants-from-scenes)
can discover variants without drawing the scene. For example, it can reconstruct
a sprite's geometry and read its material settings. The editor can verify the list
before the first frame for 2D and UI scenes that use only supported components,
such as sprites, images, text and progress bars with an image fill. Scenes with
models, bundle instances or widgets that create extra objects may still need to
be drawn.

Use **Play** to capture variants that depend on what happens at runtime.

When Play finds variants that a scene file does not list yet, Stop adds them, including
those of entities scripts created while it played, such as a HUD built from C++ or Lua.
What a script destroyed or turned off again before Stop counts too, such as an explosion
or a storm. A scene that only loaded during Play, such as a level opened from the title
menu, gets just its `shaderKeys` rewritten, and the rest of its file stays as it was.

Each save also stores a `shaderKeysHash` of the rest of the scene and of the bundles its
instances use. If a scene or bundle changed outside the editor, or the scene was
saved while still loading, export warns when it cannot verify the list from the
scene's components.

```
Shader keys of Level1 may be out of date, and the exported project exits if it needs a missing shader. Open and save these scenes in the editor to update them.
```

Open the scene, wait for it to finish drawing and save it. If a script creates
objects only during gameplay, make sure each of them appears once during Play.

## Property reference

A property name is a three-letter abbreviation of the feature it switches on, and its
position in the list below is the bit it occupies in the numeric mask. Both spellings
are accepted by `--shader` and the `set_export_shaders` AI tool (`mesh:Uv1,Nor` and
`mesh:0x42` are the same variant), and
the numeric form is what a scene file's `shaderKeys` entries hold.

### `mesh`

| Bit | Name | Feature |
| --- | --- | --- |
| 0 | `Ult` | Unlit material |
| 1 | `Uv1` | Primary UV set |
| 2 | `Uv2` | Secondary UV set |
| 3 | `Puc` | Punctual lights |
| 4 | `Shw` | Shadow maps |
| 6 | `Nor` | Vertex normals |
| 7 | `Nmp` | Normal map |
| 8 | `Tan` | Vertex tangents |
| 9 | `Vc3` | Vertex color, RGB |
| 10 | `Vc4` | Vertex color, RGBA |
| 11 | `Txr` | Texture rect |
| 12 | `Fog` | Fog |
| 13 | `Ski` | Skinning |
| 14 | `Mta` | Morph targets |
| 15 | `Mnr` | Morph normals |
| 16 | `Mtg` | Morph tangents |
| 17 | `Ter` | Terrain |
| 18 | `Ist` | Instancing |
| 19 | `Ibl` | Image-based lighting |
| 20 | `Mir` | Mirror |
| 21 | `Gao` | GTAO |
| 22 | `L2d` | 2D lights |
| 23 | `S2d` | 2D shadows |
| 24 | `Ams` | Alpha mask |
| 25 | `Aop` | Alpha opaque |
| 26 | `Ifd` | Instance distance fade |
| 27 | `Tpb` | Terrain PBR layers |
| 28 | `Dlo` | Directional lights only |
| 29 | `Hu1` | Primary UV set a shader file's hooks read, where the material alone would not bind it |
| 30 | `Hnr` | Vertex normals a shader file's hooks read, where the material alone would not bind them |
| 31 | `Hu2` | Secondary UV set a shader file's hooks read |
| 32 | `Tmi` | Terrain material index mode |

Bit 5 is reserved: it used to select the PCF shadow filter, which is uniform-driven now
(Scene shadow quality).

A terrain in [material index mode](terrain.md#material-index-mode) with a material map
draws with `Tpb` and `Tmi`, and its painted G-buffer variant takes `Tmi` at bit 18. A
terrain in the classic mode never compiles the index path.

A scene whose lights are all directional draws built-in lit meshes with `Dlo`, which leaves
out the point and spot light code, also when the mesh has a shader file. An export
ships every such variant both with and without it, so a script can still add a point or
spot light at runtime.

### `depth`

| Bit | Name | Feature |
| --- | --- | --- |
| 0 | `Tex` | Texture (alpha-masked shadow casters) |
| 1 | `Ski` | Skinning |
| 2 | `Mta` | Morph targets |
| 3 | `Mnr` | Morph normals |
| 4 | `Mtg` | Morph tangents |
| 5 | `Ter` | Terrain |
| 6 | `Ist` | Instancing |
| 7 | `Ams` | Alpha mask |
| 8 | `Ifd` | Instance distance fade |
| 9 | `Uv1` | Primary UV set |
| 10 | `Nor` | Vertex normals |
| 11 | `Vc3` | Vertex color, RGB |
| 12 | `Vc4` | Vertex color, RGBA |
| 13 | `Uv2` | Secondary UV set |
| 14 | `Tan` | Vertex tangents |

Bits 9 to 14 are the vertex data a [shader file](shader-files.md)'s hooks read, which the
depth passes otherwise leave out. The `gbuffer` type takes them as `Uv1`, `Vc3`, `Vc4`,
`Uv2` and `Tan` at bits 12 to 16, beside `Nor` at bit 1.

A shader file needs no bit of its own: its project-relative path follows `@` in a spec,
for example `mesh:Uv1,Puc,Nor@shaders/wind.glsl` or `depth:Uv1@shaders/dissolve.glsl`, and
its hooks are compiled into every variant of that name.

### `ui`, `points`, `lines`

| Type | Bit 0 | Bit 1 | Bit 2 | Bit 3 |
| --- | --- | --- | --- | --- |
| `ui` | `Tex` texture | `Ftx` font texture | `Vc3` | `Vc4` |
| `points` | `Tex` texture | `Vc3` | `Vc4` | `Txr` texture rect |
| `lines` | `Vc3` | `Vc4` | - | - |

### `water`

| Bit | Name | Feature |
| --- | --- | --- |
| 0 | `Fog` | Fog |
| 1 | `Dep` | Scene depth (**Depth Effects**) |
| 2 | `Prf` | Planar reflection |
| 3 | `Shw` | Shadow maps |
| 4 | `Rfr` | Refraction |
| 5 | `Oce` | Ocean waves (**Type**) |
| 6 | `Srf` | Surf (its **Height** above 0) |
| 7 | `Foa` | Foam texture |

`Fog` and `Shw` follow the scene: a [Water](../reference/classes/water.md) sets them when
the scene has a Fog component, or a shadow-casting light and **Receive Shadows** on. The
others follow the water's own switches.

`sky`, `blit`, `gtao`, `gtaoblur`, `gtaoblurcompute`, `ssr`, `ssrblur`, `composite`, `shadow2d`,
`postprocess`, `underwater`, and `probefilter` have no properties; name the type on its own.
The older names `ssao`, `ssaoblur`, `Sao` and `SSAO` still load from scene files, project lists and
commands, but they are deprecated and will be removed in a later version.

### Ambient occlusion

For scenes with [GTAO](rendering-pipeline.md#ambient-occlusion-gtao), the editor
includes `gtao`, `gtaoblur` and `gtaoblurcompute`. If you enable GTAO only
at runtime, include these shaders and the `Gao` variants of lit meshes.
Keep `gtaoblur` for devices that use the fragment filter.

### Clustered lighting

[Clustered lighting](rendering-pipeline.md#clustered-lighting) adds the
`clusterlights` compute shader and the `Clu` property on eligible `mesh` and
`volmesh` variants. The export keeps the standard variants as a fallback.
If you enable the setting only from a script, include the compute shader
and matching `Clu` variants manually.

### Compute skinning

Enabling [Compute Skinning](rendering-pipeline.md#compute-skinning) in the scene
adds `skinning` to the export. Include it manually if a script enables the option
at runtime. Keep the usual `Ski` variants of `mesh`, `depth` and `gbuffer` for
the vertex stage and fallback.

### Point particles

Scenes containing points include `pointparticles` for
[GPU motion](../reference/classes/particles.md#gpuenabled) and
`pointparticles:Sort` for transparent points. Keep both when exporting
emitters created at runtime. The sort pass orders depth keys and indices
in groups of 256, merges them across groups and writes a vertex buffer
for the usual `points` variants. No CPU readback is required.

Instanced meshes with **GPU Culling** enabled also export `meshparticles:Cull`.
With [Occlusion Culling](rendering-pipeline.md#occlusion-culling) enabled,
the export also includes `hiz` and `meshocclusion`. Add both manually if
only a script enables occlusion culling.
For instancing enabled entirely at runtime, add this compute variant and
the matching `Ist` graphics variants manually.

When a particle action targets a mesh, export includes `meshparticles`,
`meshparticles:Cull` and
the instanced graphics variants even if the action creates the instance
component only at startup. For actions created entirely at runtime, add
`meshparticles`, `meshparticles:Cull` and the corresponding `Ist` variants of `mesh`, `depth` and
`gbuffer` as needed by the scene.

### Bloom

The editor exports `bloomdowncompute` for RGBA8 and `bloomdowncompute:Hdr`
for RGBA16F. Keep `bloomdown` and `bloomup` in the export. Even when compute
is available, [bloom](rendering-pipeline.md#bloom) uses fragment shaders for
some reductions, upsampling and the final blend.

### Glossy reflections

For [screen-space reflections](rendering-pipeline.md#screen-space-reflections-ssr),
the editor includes `ssrblurcompute` for RGBA8 and `ssrblurcompute:Hdr` for
RGBA16F, along with the `ssrblur` fragment filter. Both compute variants ship
even if the scene starts with sharp reflections, so scripts can change
**Glossy Blur** and HDR at runtime.

### Water wakes

The editor includes the `waterwake` compute shader for scenes containing
[Water](../reference/classes/water.md). It has no variant properties.
If you create all water at runtime, add `waterwake` under **Export → Shaders**
along with the required `water` variants. Without `waterwake`, the CPU
updates foam and wave crests.

### Volumetric fog

When a saved scene enables [volumetric fog](rendering-pipeline.md#volumetric-fog),
the editor collects the built-in compute shader `froxel` and a matching
`volmesh` or `volwater` variant for each mesh or water shader with `Fog`.
The editor also collects `froxel:Tmp` when [Temporal Reprojection](rendering-pipeline.md#temporal-reprojection)
is enabled. It keeps `froxel` for single-frame rendering and the analytic
variants for devices without compute support.

If only a script enables volumetric fog, add `froxel` under **Export → Shaders**.
Include `froxel:Tmp` too if the script will use temporal reprojection. If the
scene already exports single-frame fog, adding `froxel:Tmp` is enough to
enable the temporal option at runtime.

For each affected shader, copy its properties and custom shader path to the
corresponding volumetric type. For example, keep `mesh:Ult,Vc4,Fog` and add
`volmesh:Ult,Vc4,Fog`. For `water:Fog,Dep`, add `volwater:Fog,Dep`.
A missing `froxel:Tmp` leaves single-frame fog available. A missing
`froxel` leaves the scene with analytic fog. A missing
volumetric variant can fall back to the matching analytic shader for that surface.

### Combinations that are easy to miss

Several properties come from the scene or the frame rather than from the model, so a
variant list assembled by hand tends to be short by a factor of two or four:

- **`Gao`** is set on every lit mesh in a scene with GTAO enabled, terrain included.
- **`Ibl`** is off until the sky's environment maps finish generating, so the same mesh
  needs the variant both with and without it - the first frames are drawn before they
  exist.
- **`Ifd`** is a separate program from `Ist`, and terrain foliage chunks always set both.
- **`Vc4`** turns on for any model whose glTF carries `COLOR_0`, which many scanned
  assets do without it being obvious.
- **`Uv1`** needs a texture, not just UVs: a generated mesh with texture coordinates but
  an untextured material does not set it, unless the mesh has a coverage function, which
  reads the UV set in every pass.

## When a build is missing one

An exported game loads each variant from its precompiled set. When one is absent, it
draws with the nearest variant that leaves out some optional features, such as fog,
shadows, or a texture, and logs a warning:

```
Shader mesh_Uv1Uv2PucShwNorTanFogSkiSaoAop is missing, using mesh_PucShwNorTanFogSkiSaoAop
```

If no such variant exists either, it prints the missing specs together with the command
that generates them, then exits:

```
Doriax is missing precompiled shaders in:
assets/shaders

Missing shaders:
mesh:Uv1,Uv2,Puc,Shw,Nor,Tan,Ski,Aop; mesh:Uv1,Puc,Shw,Nor,Tan,Aop

Bundle precompiled shaders for graphic backend: opengl
To generate them manually with Doriax Editor:

> doriax-editor shaders --out "assets/shaders" --backend opengl --shader "mesh:Uv1,Uv2,Puc,Shw,Nor,Tan,Ski,Aop" --shader "mesh:Uv1,Puc,Shw,Nor,Tan,Aop"
```

The listed specs are authoritative — they are what the running scene asked for. Fix it in
whichever way suits the workflow:

| Situation | Fix |
| --- | --- |
| Exporting from the editor | Play each scene once, then export. The **Shaders** list fills itself |
| Scripted or CI export | Pass the specs with `--shader`, which replaces what the scenes report |
| Scenes generated by a tool | Write the `shaderKeys` entries into the generated `.scene` files |

For a CI pipeline the `--shader` route is the reliable one: it does not depend on whether
a machine with a GPU ever opened the project.

## See also

- [Custom Shaders](../editor/custom-shaders.md) — shader files and graphs of the project
- [Command-Line Tools](../editor/command-line.md) — `export`, `shaders`, and `benchmark` subcommands
- [Rendering Pipeline](rendering-pipeline.md#shaders) — what the built-in shaders do
