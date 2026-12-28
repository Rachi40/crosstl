<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# WGSL

Measured on commit [`9795172`](https://github.com/CrossGL/crosstl/commit/9795172cee406465422ef68af30012c3e83aa9fe) at 2026-12-28T20:46:09Z (CrossTL 3.11.0) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/wgsl.rst) describes how CrossTL translates WGSL.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 418 | 0 | 0 | 0 | 374 on vulkan-lavapipe, 8 on webgpu-vulkan | naga (30.0.1) |
| input | 100.0 % | 418 | 0 | 0 | 0 | 378 on vulkan-lavapipe, 8 on webgpu-vulkan | naga (30.0.1) |

## Feature lists

- [Tint's WGSL built-in function definitions](https://github.com/google/dawn/blob/ff7c6960f62d4249f967a78448918eec21705a86/src/tint/lang/wgsl/wgsl.def), pinned at `ff7c6960f62d`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 34/34 | 34/34 |
| control-flow | 56/56 | 56/56 |
| function | 146/146 | 146/146 |
| graphics | 16/16 | 16/16 |
| operator | 48/48 | 48/48 |
| resource | 59/59 | 59/59 |
| stage | 3/3 | 3/3 |
| type | 56/56 | 56/56 |

## Translation pairs

The cells of the translation matrix that translate WGSL straight to another language or another language straight to it, measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| WGSL | CUDA | [100.0 %](../pairs/wgsl-to-cuda.md) | 229 | 0 | 0 | 0 | compile-only |
| WGSL | GLSL ES | [100.0 %](../pairs/wgsl-to-gles.md) | 369 | 0 | 0 | 0 | compile-only |
| WGSL | GLSL | [100.0 %](../pairs/wgsl-to-glsl.md) | 378 | 0 | 0 | 0 | yes |
| WGSL | HIP | [100.0 %](../pairs/wgsl-to-hip.md) | 232 | 0 | 0 | 0 | compile-only |
| WGSL | HLSL | [100.0 %](../pairs/wgsl-to-hlsl.md) | 361 | 0 | 0 | 0 | yes |
| WGSL | Metal | [100.0 %](../pairs/wgsl-to-metal.md) | 360 | 0 | 0 | 0 | compile-only |
| WGSL | Mojo | [100.0 %](../pairs/wgsl-to-mojo.md) | 231 | 0 | 0 | 0 | compile-only |
| WGSL | OpenCL C | [100.0 %](../pairs/wgsl-to-opencl.md) | 258 | 0 | 0 | 0 | compile-only |
| WGSL | Rust | [100.0 %](../pairs/wgsl-to-rust.md) | 358 | 0 | 0 | 0 | yes |
| WGSL | Slang | [100.0 %](../pairs/wgsl-to-slang.md) | 374 | 0 | 0 | 0 | yes |
| WGSL | SPIR-V | [100.0 %](../pairs/wgsl-to-spirv.md) | 379 | 0 | 0 | 0 | yes |
| WGSL | WebGL | [100.0 %](../pairs/wgsl-to-webgl.md) | 15 | 0 | 0 | 0 | compile-only |
| CUDA | WGSL | [100.0 %](../pairs/cuda-to-wgsl.md) | 234 | 0 | 0 | 0 | yes |
| GLSL ES | WGSL | [100.0 %](../pairs/gles-to-wgsl.md) | 369 | 0 | 0 | 0 | compile-only |
| GLSL | WGSL | [99.7 %](../pairs/glsl-to-wgsl.md) | 379 | 1 | 0 | 0 | yes |
| HIP | WGSL | [100.0 %](../pairs/hip-to-wgsl.md) | 236 | 0 | 0 | 0 | yes |
| HLSL | WGSL | [95.2 %](../pairs/hlsl-to-wgsl.md) | 439 | 22 | 0 | 0 | yes |
| Metal | WGSL | [97.6 %](../pairs/metal-to-wgsl.md) | 360 | 7 | 2 | 0 | yes |
| Mojo | WGSL | [100.0 %](../pairs/mojo-to-wgsl.md) | 234 | 0 | 0 | 0 | yes |
| OpenCL C | WGSL | [100.0 %](../pairs/opencl-to-wgsl.md) | 274 | 0 | 0 | 0 | yes |
| Rust | WGSL | [98.7 %](../pairs/rust-to-wgsl.md) | 381 | 5 | 0 | 0 | yes |
| Slang | WGSL | [99.7 %](../pairs/slang-to-wgsl.md) | 388 | 1 | 0 | 0 | yes |
| SPIR-V | WGSL | [100.0 %](../pairs/spirv-to-wgsl.md) | 378 | 0 | 0 | 0 | yes |
| WebGL | WGSL | [100.0 %](../pairs/webgl-to-wgsl.md) | 257 | 0 | 0 | 0 | compile-only |
