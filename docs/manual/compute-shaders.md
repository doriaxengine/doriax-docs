---
description: Compile a standalone GLSL compute shader and dispatch it from C++ with storage buffers and uniforms.
---

# Compute Shaders

A compute shader runs a calculation on the GPU. This example transforms 64 floats
with `output = input * scale + bias` and leaves the result in a buffer for another
GPU operation. It uses [ComputeRender](../reference/classes/computerender.md),
a C++ API for standalone compute passes.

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

The uniform members occupy 20 bytes. The API expects the block size rounded
up to 16-byte alignment, so the example passes 32 bytes. For runtime arrays,
allocate enough space for every index the shader accesses. The renderer can
check the minimum block size but cannot infer the number of elements the
shader will use.
