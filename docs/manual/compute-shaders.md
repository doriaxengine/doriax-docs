---
description: Compile a standalone GLSL compute shader and dispatch it from C++ with storage buffers, uniforms and 2D or 3D storage images.
---

# Compute Shaders

A compute shader runs a calculation on the GPU. This example transforms 64 floats
with `output = input * scale + bias` and leaves the result in a buffer for another
GPU operation. It uses [ComputeRender](../reference/classes/computerender.md),
a C++ API for standalone compute passes. To generate a texture, see the
[2D gradient](#write-a-2d-storage-image) or the [3D volume](#write-a-3d-storage-image).

## Write the shader

Save this program as `scale.comp`. Each workgroup has 32 threads. Each thread
uses its global index to read and write one element. The count check also makes
the last group safe when the number of elements is not a multiple of 32.

```glsl
#version 450
layout(local_size_x = 32) in;

layout(std430) readonly buffer InputValues { float values[]; } src;
layout(std430) writeonly buffer OutputValues { float values[]; } dst;
layout(std140) uniform Params {
    vec4 scaleBias;
    int count;
} params;

void main() {
    uint i = gl_GlobalInvocationID.x;
    if (i < uint(params.count)) {
        dst.values[i] = src.values[i] * params.scaleBias.x + params.scaleBias.y;
    }
}
```

## Compile and package

Run the [shaders command](../editor/command-line.md#shaders-generate-shader-files-standalone)
from the directory containing `scale.comp`.

```bash
doriax-editor shaders --compute scale.comp --out ./compute --backend opengl
```

This writes `compute/scale_glsl430.sdat`. Copy the `compute` directory into the
game's assets. Project export does not discover standalone compute programs
from scenes. Omit `--backend` to generate all targets and ship the binary for
each backend your game uses.

| Backend | Output for this example |
| --- | --- |
| `opengl` | `scale_glsl430.sdat` |
| `opengles` | `scale_glsl310es.sdat` |
| `d3d11` | `scale_hlsl5.sdat` |
| `metal-macos` | `scale_msl21macos.sdat` |
| `metal-ios` | `scale_msl21ios.sdat` |
| `vulkan` | `scale_spirv10.sdat` |

Use `ComputeRender::isSupported()` after the view loads. OpenGL needs a 4.3
or newer context and OpenGL ES needs 3.1 or newer. Provide a CPU path or
skip the effect on WebGL 2 and other unsupported contexts. For the Metal
backend, the total thread count per workgroup must be a multiple of 32.

## Dispatch from C++

Keep the program and both buffers alive across frames. Call `init()` once
after the view loads, then `run()` on the render thread between graphics
passes, for example in `Engine::onDraw`. This example loads the OpenGL binary.

```cpp
#include "Doriax.h"
#include <array>

struct ScalePass {
    doriax::ComputeRender program;
    doriax::BufferRender input, output;

    bool init() {
        using namespace doriax;
        if (!ComputeRender::isSupported() ||
            !program.load("asset://compute/scale_glsl430.sdat"))
            return false;

        std::array<float, 64> values;
        for (unsigned i = 0; i < values.size(); ++i)
            values[i] = float(i);

        if (!input.createBuffer(sizeof(values), values.data(),
                                BufferType::STORAGE_BUFFER, BufferUsage::IMMUTABLE) ||
            !output.createBuffer(sizeof(values), nullptr,
                                 BufferType::STORAGE_BUFFER, BufferUsage::IMMUTABLE)) {
            destroy();
            return false;
        }
        return true;
    }

    bool run() {
        struct alignas(16) Params {
            float scaleBias[4];
            int count;
        } params = {{2, 3, 0, 0}, 64};
        static_assert(sizeof(Params) == 32);

        return program.dispatch((params.count + 31) / 32, 1, 1,
            {{"InputValues", &input}, {"OutputValues", &output}},
            {{"Params", &params, sizeof(params)}});
    }

    void destroy() {
        program.destroy();
        output.destroyBuffer();
        input.destroyBuffer();
    }
};
```

A successful dispatch submits two workgroups. The first three output values
are `3`, `5` and `7`. To apply the same operation again, bind `output` as
`InputValues` and `input` as `OutputValues` in the next dispatch. The data
stays on the GPU. Call `destroy()` before the view is destroyed.

## Check the bindings

Use `--format json` to inspect the block names, member offsets and workgroup
dimensions. Bind the names `InputValues`, `OutputValues` and `Params` in C++.
The names `src`, `dst` and `params` are local to GLSL.

Declare each uniform block and storage buffer separately. Arrays of blocks
are unsupported. Arrays inside a block, such as `values[]` above, are valid.
On OpenGL and OpenGL ES, keep `mat3` in a block with only floating-point
members. Put integer parameters in a separate block.

The uniform members occupy 20 bytes. The API expects the block size rounded
up to 16-byte alignment, so the example passes 32 bytes. For runtime arrays,
allocate enough space for every index the shader accesses. The renderer can
check the minimum block size but cannot infer the number of elements the
shader will use.

## Draw vertices written by compute

Use `BufferType::VERTEX_STORAGE_BUFFER` with `BufferUsage::IMMUTABLE` for
a buffer a compute shader writes and a graphics pass consumes as vertex data.
The byte layout must match the attribute offsets and stride, including any
padding. Dispatch before starting the draw pass. The built-in
[point particle simulation](../reference/classes/particles.md#gpuenabled)
uses this path without a CPU readback.

Check the return value of `BufferRender::createBuffer` before dispatching or
drawing. For `VERTEX_STORAGE_BUFFER` it returns `false` on platforms without
compute support, including WebGL 2, and on backends that require separate
buffer types. In those cases, update a regular vertex buffer on the CPU.

## Vulkan upload memory

The Vulkan backend reserves two host-visible staging buffers. Each uses
[the configured upload budget](../reference/classes/engine.md#vulkanuploadbudgetmib),
which defaults to 32 MiB. The driver determines how much of that reservation
is resident. If uploads exceed the budget between two commits, Doriax logs
a warning once and sends the excess through a slower copy path that can
stall the graphics queue.

Textures and meshes that were just loaded go through the same buffers. They
take at most three quarters of the budget, which leaves the rest for the
updates of the frame. With [async loading](threading-and-async-loading.md),
textures past that share wait for the next frames, and most over 8 MiB are
sent in parts. Meshes past it take the slower path with no warning, so a
higher budget makes heavy scenes start with fewer stalls. Without async
loading, a texture larger than that share takes the slower path too. With
its mipmaps, a 2048 × 2048 one takes 22 MiB, which fits the default budget,
and a 4096 × 4096 one takes 86 MiB, which needs a budget of 128 MiB.

For indirect mesh particles, allow 116 bytes per particle for the instance
record and bounds. A million particles take about 111 MiB per update. A
128 MiB budget covers that emitter in steady state and reserves 256 MiB
total. Include other emitters, textures and geometry when sizing the budget.
An occasional warning during startup may be less costly than reserving
more memory throughout the game.

## Indirect drawing

A compute shader can prepare draw arguments in a
`BufferType::INDIRECT_STORAGE_BUFFER` created with `BufferUsage::IMMUTABLE`.
Check that creation succeeds. Initialize the commands with `updateBuffer`
outside a pass, then dispatch compute to fill the instance counts. Keep
each count within its allocated vertex range.

For an indexed draw, each command contains five 32-bit words in order
(element count, instance count, first index, signed base vertex and base
instance). For a non-indexed draw, use four words (vertex count, instance
count, first vertex and base instance). Keep base vertex and base instance
zero for portability. Use `ObjectRender::supportsIndirectDraw()` to check
the current index buffer offset. After binding the pipeline and uniforms,
call `drawIndirect(commands, byteOffset)` in the graphics pass with a
four-byte-aligned offset. Zero instances draw nothing.

[Mesh particles](../reference/classes/particles.md#gpuenabled) use this path
for the main camera and projective shadows. Frame statistics count submitted
indirect calls. Instance and triangle totals exclude these calls because the
engine leaves the counts on the GPU.

## Write a 2D storage image

A storage image lets a compute shader write texels that a later graphics
pass can sample. Save this shader as `gradient.comp`. Each 8 × 8 workgroup
writes a tile. The bounds check skips threads outside the last row or column
of tiles.

```glsl
#version 450
layout(local_size_x = 8, local_size_y = 8) in;
layout(rgba16f) uniform writeonly image2D dest;

void main() {
    ivec2 p = ivec2(gl_GlobalInvocationID.xy);
    ivec2 size = imageSize(dest);
    if (any(greaterThanEqual(p, size))) return;

    vec2 uv = (vec2(p) + 0.5) / vec2(size);
    imageStore(dest, p, vec4(uv, 0.0, 1.0));
}
```

```bash
doriax-editor shaders --compute gradient.comp --out ./compute --backend opengl
```

Copy the generated file into the game's `compute` asset directory. Call
`init()` after the view loads and `run()` between graphics passes on the
render thread. The two empty lists stand for buffers and uniform blocks.
The final list binds the texture by the GLSL uniform name `dest`.

```cpp
#include "Doriax.h"

struct GradientPass {
    static constexpr int width = 513, height = 257;
    doriax::ComputeRender program;
    doriax::TextureRender texture;

    bool init() {
        using namespace doriax;
        if (!TextureRender::supportsStorageImage(ColorFormat::RGBA16F) ||
            !program.load("asset://compute/gradient_glsl430.sdat"))
            return false;
        if (!texture.createStorageImage("Gradient", width, height, ColorFormat::RGBA16F)) {
            program.destroy();
            return false;
        }
        return true;
    }

    bool run() {
        return program.dispatch((width + 7) / 8, (height + 7) / 8, 1,
                                {}, {}, {{"dest", &texture}});
    }

    void destroy() {
        program.destroy();
        texture.destroyTexture();
    }
};
```

The dispatch submits 65 × 33 workgroups. A later graphics pass can sample
`texture` directly. Red increases along X and green along Y. Keep the texture
alive through its last use and call `destroy()` before graphics shutdown.

For a later compute pass that reads and writes the image, remove `writeonly`
from that pass's declaration and use `imageLoad` and `imageStore`. Check
`TextureRender::supportsStorageImage(format, true)` first. OpenGL ES requires
`r32f` for this access mode. See [storage image formats and sampling](../reference/classes/computerender.md#storage-image-formats-and-sampling).

## Write a 3D storage image

Save this shader as `volume.comp`. Each thread writes one voxel. The red,
green and blue channels store the voxel's X, Y and Z coordinates, so you can
check which slice a later pass reads.

```glsl
#version 450
layout(local_size_x = 4, local_size_y = 4, local_size_z = 4) in;
layout(rgba16f) uniform writeonly image3D dest;

void main() {
    ivec3 p = ivec3(gl_GlobalInvocationID);
    if (any(greaterThanEqual(p, imageSize(dest)))) return;
    imageStore(dest, p, vec4(vec3(p), 1.0));
}
```

```bash
doriax-editor shaders --compute volume.comp --out ./compute --backend opengl
```

Copy `compute/volume_glsl430.sdat` into the game's `compute` asset directory.
Call `init()` after the view loads, then `run()` on the render thread between
graphics passes. The third argument to `dispatch` counts workgroups along Z.

```cpp
#include "Doriax.h"

struct VolumePass {
    static constexpr int width = 13, height = 9, depth = 7;
    doriax::ComputeRender program;
    doriax::TextureRender volume;

    bool init() {
        using namespace doriax;
        if (!TextureRender::supportsStorageImage(ColorFormat::RGBA16F) ||
            !program.load("asset://compute/volume_glsl430.sdat"))
            return false;
        if (!volume.createStorageImage3D("Coordinates", width, height, depth,
                                         ColorFormat::RGBA16F)) {
            program.destroy();
            return false;
        }
        return true;
    }

    bool run() {
        return program.dispatch((width + 3) / 4, (height + 3) / 4, (depth + 3) / 4,
                                {}, {}, {{"dest", &volume}});
    }

    void destroy() {
        program.destroy();
        volume.destroyTexture();
    }
};
```

The 4 × 3 × 2 workgroups cover all 819 voxels. The bounds check skips
threads outside the volume on each axis. In a later graphics pass, sampling
the center of the last voxel with a 3D sampler returns `(12, 8, 6, 1)`.
Keep the volume alive through that pass and call `destroy()` before graphics
shutdown.

## Sample 2D textures

Use the last argument of `dispatch` for sampled inputs. Each input needs
its own sampler uniform. This example blends two textures into a third.

```glsl
#version 450
layout(local_size_x = 8, local_size_y = 8) in;
uniform texture2D base;
uniform sampler base_smp;
uniform texture2D overlay;
uniform sampler overlay_smp;
layout(rgba8) uniform writeonly image2D dest;

void main() {
    ivec2 p = ivec2(gl_GlobalInvocationID.xy);
    ivec2 size = imageSize(dest);
    if (any(greaterThanEqual(p, size))) return;
    vec2 uv = (vec2(p) + 0.5) / vec2(size);
    vec4 a = textureLod(sampler2D(base, base_smp), uv, 0.0);
    vec4 b = textureLod(sampler2D(overlay, overlay_smp), uv, 0.0);
    imageStore(dest, p, mix(a, b, 0.5));
}
```

Bind each input by its GLSL texture name in any order. The renderer uses
the sampler attached to each texture. Keep the destination separate from
the inputs. For repeated passes, alternate between two destinations.

```cpp
bool submitted = program.dispatch((width + 7) / 8, (height + 7) / 8, 1,
    {}, {}, {{"dest", &result}}, {{"overlay", &layer}, {"base", &source}});
```

Sampling pragmas can go in the `.comp` file or in a file it includes.
For a filterable float texture, use `#pragma sampler_type base_smp nonfiltering`
to require nearest sampling. The texture must already have a nearest sampler.

To read raw depth from a completed frame, use a 2D depth texture with a
nearest, non-comparison sampler. Declare the texture and sampler as shown
below, then read the red channel. These directives also work with `R32F`
inputs.

```glsl
#pragma image_sample_type depthTex unfilterable_float
#pragma sampler_type depthSampler nonfiltering
uniform texture2D depthTex;
uniform sampler depthSampler;
```

## Sample a shadow atlas

A compute shader can sample a 2D depth texture with a comparison sampler.
This is how [volumetric fog](rendering-pipeline.md#volumetric-fog)
checks how much directional light reaches a point.

Declare the texture and sampler separately. The function below assumes the
caller has already projected the point into the light's view and mapped its
coordinates to the correct atlas tile.

```glsl
uniform texture2D u_shadowAtlas;
uniform samplerShadow u_shadowAtlas_smp;

float visibility(vec2 atlasUV, float referenceDepth) {
    return textureLod(sampler2DShadow(u_shadowAtlas, u_shadowAtlas_smp),
                      vec3(atlasUV, referenceDepth), 0.0);
}
```

Pass the depth texture in the sampled texture list of
[`dispatch`](../reference/classes/computerender.md#dispatch). For example,
a shader with a `Params` block and a writable image named `volume` can use
the depth texture from a completed shadow pass.

```cpp
TextureRender& atlas = shadowFramebuffer.getDepthTexture();
bool submitted = program.dispatch(groupsX, groupsY, 1, {},
                                  {{"Params", &params, sizeof(params)}},
                                  {{"volume", &volume}}, {{"u_shadowAtlas", &atlas}});
```

The atlas must have a valid sampling view and a comparison sampler. The caller
owns the texture and must keep it alive through the dispatch.

## Sample a 3D volume

To read the previous frame's volume while writing the next one, alternate
between two textures. The [temporal fog](rendering-pipeline.md#temporal-reprojection)
pass does this with two RGBA8 volumes and also samples the shadow atlas.

This example copies one volume into another. Use two equally sized, filterable
RGBA8 storage images. Fill the source before the first dispatch.

```glsl
#version 450
layout(local_size_x = 8, local_size_y = 8) in;
layout(rgba8) uniform writeonly image3D dest;
uniform texture3D prev;
uniform sampler prev_smp;

void main() {
    ivec3 p = ivec3(gl_GlobalInvocationID);
    ivec3 size = imageSize(dest);
    if (any(greaterThanEqual(p, size))) return;
    vec3 uv = (vec3(p) + 0.5) / vec3(size);
    imageStore(dest, p, textureLod(sampler3D(prev, prev_smp), uv, 0.0));
}
```

Bind the source as `prev` and the destination as `dest`. Swap the indices after a
successful dispatch. Here `volumes` holds two `TextureRender` objects and
`readIndex` starts at zero.

```cpp
const int writeIndex = 1 - readIndex;
if (program.dispatch((width + 7) / 8, (height + 7) / 8, depth, {}, {},
                     {{"dest", &volumes[writeIndex]}}, {{"prev", &volumes[readIndex]}})) {
    readIndex = writeIndex;
}
```
