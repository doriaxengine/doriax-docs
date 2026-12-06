---
description: Material API reference (C++ writable; Lua read-only).
---

# Material

**C++ type:** `Material` (struct)

## Description

A PBR (Physically Based Rendering) material definition that drives how a mesh surface looks under lighting. `Material` is a plain data struct — it holds colour factors, metallic/roughness values, up to five texture slots that correspond to the standard glTF 2.0 PBR workflow, and the [shader](#shader-shaderuniforms-shadertextures) the surface draws with.

Materials are attached to [Mesh](mesh.md) objects (or individual sub-meshes) via `Mesh::setMaterial()`. When loading a [Model](model.md), each sub-mesh automatically receives the material defined in the source file.

!!! note "Lua binding is read-only"
    Lua can read material fields from `mesh:getMaterial()`, but there is no
    `Material()` constructor and fields cannot be assigned from Lua. Create or edit
    materials in C++, or use editor `.material` files and mesh colour helpers like
    `mesh:setColor(...)`.

### Material files (`.material`)

In the editor, materials can be saved as standalone **`.material`** YAML files and
**linked** from multiple mesh submeshes. All linked meshes read from the same file, so
one edit updates every user of that material.

| Task | Editor workflow |
| --- | --- |
| Create a file | Drag the material preview from Properties into the Resources Browser |
| Apply to a mesh | Drag the `.material` file onto a mesh in the Scene view or onto the Material row in Properties |
| Share across meshes | Link each submesh to the same file |
| Break the link | Click the unlink button next to the material name in Properties |

Linked materials reload when the file changes on disk. See
[Resources Browser — Material files](../../editor/resources.md#material-files).

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| Vector4 | [baseColorFactor](#basecolorfactor) | `(1,1,1,1)` | C++ \| Lua (read-only) |
| float | [metallicFactor](#metallicfactor-roughnessfactor) | `0.0` | C++ \| Lua (read-only) |
| float | [roughnessFactor](#metallicfactor-roughnessfactor) | `1.0` | C++ \| Lua (read-only) |
| MaterialAlphaMode | [alphaMode](#alphamode-alphacutoff) | `AUTO` | C++ \| Lua (read-only) |
| float | [alphaCutoff](#alphamode-alphacutoff) | `0.5` | C++ \| Lua (read-only) |
| Vector3 | [emissiveFactor](#emissivefactor) | `(0,0,0)` | C++ \| Lua (read-only) |
| float | [foliageTransmission](#foliagetransmission) | `0` | C++ \| Lua (read-only) |
| [Texture](texture.md) | [baseColorTexture](#basecolortexture) | empty | C++ \| Lua (read-only) |
| [Texture](texture.md) | [emissiveTexture](#emissivetexture) | empty | C++ \| Lua (read-only) |
| [Texture](texture.md) | [metallicRoughnessTexture](#metallicroughnesstexture) | empty | C++ \| Lua (read-only) |
| [Texture](texture.md) | [occlusionTexture](#occlusiontexture) | empty | C++ \| Lua (read-only) |
| [Texture](texture.md) | [normalTexture](#normaltexture) | empty | C++ \| Lua (read-only) |
| std::string | [name](#name) | `""` | C++ |
| std::string | [shader](#shader-shaderuniforms-shadertextures) | `""` | C++ \| Lua (read-only) |
| vector&lt;pair&lt;string, Vector4&gt;&gt; | [shaderUniforms](#shader-shaderuniforms-shadertextures) | `{}` | C++ |
| vector&lt;pair&lt;string, Texture&gt;&gt; | [shaderTextures](#shader-shaderuniforms-shadertextures) | `{}` | C++ |

## Property details

### baseColorFactor

The base linear-space RGBA colour multiplied with `baseColorTexture`. When no texture is assigned, this is the solid colour of the surface. How the combined alpha is interpreted depends on [alphaMode](#alphamode-alphacutoff).

=== "C++"
    ```cpp
    Material mat;
    mat.baseColorFactor = Vector4(1.0f, 0.0f, 0.0f, 1.0f);  // solid red
    mesh.setMaterial(mat);
    ```

=== "Lua"
    ```lua
    -- Materials cannot be constructed or mutated from Lua yet.
    -- Prefer editor .material files, or tint with mesh:setColor(...).
    mesh:setColor(Vector4(1.0, 0.0, 0.0, 1.0))
    ```

---

### alphaMode / alphaCutoff

`alphaMode` controls how the combined alpha from `baseColorFactor.a` and the base-colour
texture is rendered:

| Mode | Behaviour |
| --- | --- |
| `MaterialAlphaMode::AUTO` | Legacy Doriax behaviour. `autoTransparency` selects the transparent pass when the texture or base-colour factor contains transparency. The submesh's **Texture Shadow** option remains a manual cutout control. |
| `MaterialAlphaMode::ALPHA_OPAQUE` | Ignores material alpha and renders every surviving fragment fully opaque. |
| `MaterialAlphaMode::MASK` | Discards fragments whose combined alpha is below `alphaCutoff`; surviving fragments are fully opaque. |
| `MaterialAlphaMode::BLEND` | Preserves alpha for conventional transparency and selects the transparent pass when `autoTransparency` is enabled. Depth testing stays on; depth writes are disabled in the colour pass. |

`alphaCutoff` is used only by `MASK` and defaults to `0.5`. The same combined-alpha
test is used by the lit pass, shadow/depth pass, and SSR G-buffer, so the visible
surface, its shadow, and screen-space effects keep the same silhouette.

```cpp
Material leaves;
leaves.baseColorTexture = Texture("textures/leaves.png");
leaves.alphaMode = MaterialAlphaMode::MASK;
leaves.alphaCutoff = 0.35f;
mesh.setMaterial(leaves);
```

Alpha-mode materials must be authored in C++ or as editor `.material` files; Lua cannot
construct or mutate `Material` instances.

GLTF/GLB loading maps the source material's `OPAQUE`, `MASK`, or `BLEND` mode directly
onto `MaterialAlphaMode::ALPHA_OPAQUE`, `MASK`, and `BLEND`.
Editor-created materials default to `AUTO` for compatibility with older projects.

---

### metallicFactor / roughnessFactor

Control the PBR metallic-roughness workflow, each multiplying its channel of `metallicRoughnessTexture`. A new material is matte, with `metallicFactor` `0.0` and `roughnessFactor` `1.0`; glTF models keep the file's values, or glTF's default of `1.0` for both.

* **metallicFactor** (`0.0`–`1.0`) — `1.0` is a fully metallic surface (like polished steel), `0.0` is dielectric (like plastic or wood). Multiplied with the blue channel of `metallicRoughnessTexture`.
* **roughnessFactor** (`0.0`–`1.0`) — `0.0` is a mirror-like glossy surface, `1.0` is fully diffuse. Multiplied with the green channel of `metallicRoughnessTexture`.

Since `metallicFactor` multiplies the texture, raise it to `1.0` when you add a `metallicRoughnessTexture` with a metallic map to a material you made.

---

### emissiveFactor

An additive linear-space RGB glow colour. The surface emits light of this colour independent of external lighting. Multiplied with `emissiveTexture` when present. Keep all channels at `0` (the default) to disable emission. Values above 1 make the surface brighter than white, which [HDR](../../manual/rendering-pipeline.md#hdr-and-tone-mapping) keeps and bloom picks up; the editor's colour picker takes them, and glTF models bring them from `KHR_materials_emissive_strength`.

---

### foliageTransmission

Light let through a thin surface when a light is behind it, `0`–`1` (values are clamped). Each light adds its intensity times the base colour, this factor, how directly the light shines through, and the same shadow term as direct lighting, so a leaf glows only where the sun actually reaches its back. `0` (the default) disables it; keep it there on opaque geometry. Unlit materials ignore it.

Imported glTF materials read it from the material extra `doriax_foliage_transmission`; in the editor it is the **Leaf Transmission** row of the Material and is kept as a submesh override.

=== "C++"
    ```cpp
    Material leaves = mesh.getMaterial(0);
    leaves.foliageTransmission = 0.3f;
    mesh.setMaterial(0, leaves);
    ```

---

### baseColorTexture

A [Texture](texture.md) that modulates the `baseColorFactor`. The texture's RGBA channels are multiplied component-wise with `baseColorFactor`. Supports 2D textures loaded from file or created from pixel data.

=== "C++"
    ```cpp
    Material mat;
    mat.baseColorTexture = Texture("textures/ground_albedo.png");
    mesh.setMaterial(mat);
    ```

=== "Lua"
    ```lua
    -- Read an existing material; assignment is not supported from Lua.
    local mat = mesh:getMaterial()
    Log.print("Base color factor: " .. tostring(mat.baseColorFactor))
    ```

---

### emissiveTexture

A [Texture](texture.md) whose RGB channels are multiplied with `emissiveFactor` to produce surface emission. Useful for glowing screens, neon signs, or lava surfaces.

---

### metallicRoughnessTexture

A [Texture](texture.md) encoding metallic information in the **blue channel** and roughness in the **green channel** (following the glTF 2.0 specification), each multiplied by its factor; the red channel is unused. A new material has `metallicFactor` `0.0`, which hides the blue channel: set `metallicFactor` to `1.0` when the texture holds a metallic map.

---

### occlusionTexture

A [Texture](texture.md) used for baked ambient-occlusion. The red channel is sampled to darken areas that receive less indirect light (crevices, seams). Scale is fixed at `1.0`.

---

### normalTexture

A tangent-space normal map [Texture](texture.md). Perturbs the surface normal per-pixel to simulate fine geometric detail without additional polygons.

---

### name

An optional human-readable identifier for the material, usually set automatically when loading a [Model](model.md) from a GLTF file. Can be used to look up or display material information at runtime.

---

### shader / shaderUniforms / shaderTextures

* `void setShaderTexture(const std::string& name, const Texture& texture)`
* `Texture getShaderTexture(const std::string& name) const`

`shader` is the project-relative path of the [shader file](../../manual/shader-files.md) (`.glsl`) or [shader graph](../../editor/shader-graphs.md) (`.shader`) the submesh draws with. Empty uses the scene's [defaultMeshShader](scene.md#defaultmeshshader), else the engine built-in. `shaderUniforms` holds the values of the shader's `#pragma param` parameters by name, and `shaderTextures` its texture parameters, which `setShaderTexture` and `getShaderTexture` set and read. Each submesh has its own material, so each can draw with its own shader and values.

On a live mesh, [Mesh.setShader](mesh.md#shader), [setShaderUniform](mesh.md#setshaderuniform) and [setShaderTexture](mesh.md#setshadertexture) edit these fields. A material given to `setMaterial` brings its shader and values along, and reloads the mesh when the shader differs. In the editor they are the **Shader** row of the material and its parameters, and a `.material` file keeps them. See [Custom Shaders](../../editor/custom-shaders.md).

=== "C++"
    ```cpp
    Material glass = mesh.getMaterial(1);
    glass.shader = "shaders/glass.glsl";
    mesh.setMaterial(1, glass);
    ```
