<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# Slang

Measured on commit [`9795172`](https://github.com/CrossGL/crosstl/commit/9795172cee406465422ef68af30012c3e83aa9fe) at 2026-12-28T20:46:09Z (CrossTL 3.11.0) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/slang.rst) describes how CrossTL translates Slang.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 714 | 0 | 0 | 8 | 497 on vulkan-lavapipe | slangc (2026.20) |
| input | 100.0 % | 714 | 0 | 0 | 8 | 497 on vulkan-lavapipe | slangc (2026.20) |

## Feature lists

- [Slang v2026.20 core module: HLSL-compatible built-in functions](https://github.com/shader-slang/slang/blob/d9ede2dd5836afc0e9586da18d9236b171d0faa8/source/slang/hlsl.meta.slang), pinned at `d9ede2dd5836`
- [Slang v2026.20 core module: core built-in functions](https://github.com/shader-slang/slang/blob/d9ede2dd5836afc0e9586da18d9236b171d0faa8/source/slang/core.meta.slang), pinned at `d9ede2dd5836`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 37/37 | 37/37 |
| control-flow | 62/62 | 62/62 |
| function | 344/344 | 344/344 |
| graphics | 67/67 | 67/67 |
| operator | 51/51 | 51/51 |
| resource | 69/69 | 69/69 |
| stage | 14/14 | 14/14 |
| type | 70/70 | 70/70 |

## Translation pairs

The cells of the translation matrix that translate Slang straight to another language or another language straight to it, measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| Slang | CUDA | [100.0 %](../pairs/slang-to-cuda.md) | 268 | 0 | 0 | 0 | compile-only |
| Slang | GLSL ES | [99.8 %](../pairs/slang-to-gles.md) | 473 | 1 | 0 | 4 | compile-only |
| Slang | GLSL | [100.0 %](../pairs/slang-to-glsl.md) | 521 | 0 | 0 | 0 | yes |
| Slang | HIP | [100.0 %](../pairs/slang-to-hip.md) | 270 | 0 | 0 | 0 | compile-only |
| Slang | HLSL | [100.0 %](../pairs/slang-to-hlsl.md) | 543 | 0 | 0 | 0 | yes |
| Slang | Metal | [100.0 %](../pairs/slang-to-metal.md) | 444 | 0 | 0 | 0 | compile-only |
| Slang | Mojo | [100.0 %](../pairs/slang-to-mojo.md) | 248 | 0 | 0 | 0 | compile-only |
| Slang | OpenCL C | [100.0 %](../pairs/slang-to-opencl.md) | 305 | 0 | 0 | 0 | compile-only |
| Slang | Rust | [99.8 %](../pairs/slang-to-rust.md) | 468 | 1 | 0 | 0 | yes |
| Slang | SPIR-V | [100.0 %](../pairs/slang-to-spirv.md) | 502 | 0 | 0 | 0 | yes |
| Slang | WebGL | [100.0 %](../pairs/slang-to-webgl.md) | 17 | 0 | 0 | 0 | compile-only |
| Slang | WGSL | [99.7 %](../pairs/slang-to-wgsl.md) | 388 | 1 | 0 | 0 | yes |
| CUDA | Slang | [100.0 %](../pairs/cuda-to-slang.md) | 299 | 0 | 0 | 0 | yes |
| GLSL ES | Slang | [100.0 %](../pairs/gles-to-slang.md) | 455 | 0 | 0 | 4 | compile-only |
| GLSL | Slang | [100.0 %](../pairs/glsl-to-slang.md) | 505 | 0 | 0 | 0 | yes |
| HIP | Slang | [100.0 %](../pairs/hip-to-slang.md) | 300 | 0 | 0 | 0 | yes |
| HLSL | Slang | [100.0 %](../pairs/hlsl-to-slang.md) | 531 | 0 | 0 | 0 | yes |
| Metal | Slang | [99.3 %](../pairs/metal-to-slang.md) | 438 | 0 | 3 | 0 | yes |
| Mojo | Slang | [100.0 %](../pairs/mojo-to-slang.md) | 246 | 0 | 0 | 0 | yes |
| OpenCL C | Slang | [99.7 %](../pairs/opencl-to-slang.md) | 315 | 1 | 0 | 0 | yes |
| Rust | Slang | [100.0 %](../pairs/rust-to-slang.md) | 484 | 0 | 0 | 0 | yes |
| SPIR-V | Slang | [100.0 %](../pairs/spirv-to-slang.md) | 487 | 0 | 0 | 0 | yes |
| WebGL | Slang | [100.0 %](../pairs/webgl-to-slang.md) | 267 | 0 | 0 | 0 | compile-only |
| WGSL | Slang | [100.0 %](../pairs/wgsl-to-slang.md) | 374 | 0 | 0 | 0 | yes |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Untested, by reason:

- `needs the OptiX SDK headers in CROSSTL_COVERAGE_OPTIX_INCLUDE` (8): `GetInstanceTraversable`, `GetTransformListHandle`, `GetTransformListSize`, `GetTraversableChild`, `GetTraversableInstanceId`, `GetTraversableObjectToWorld`, `GetTraversableTransformType`, `GetTraversableWorldToObject`

### Input

Untested, by reason:

- `needs the OptiX SDK headers in CROSSTL_COVERAGE_OPTIX_INCLUDE` (8): `GetInstanceTraversable`, `GetTransformListHandle`, `GetTransformListSize`, `GetTraversableChild`, `GetTraversableInstanceId`, `GetTraversableObjectToWorld`, `GetTraversableTransformType`, `GetTraversableWorldToObject`
