# CrossTL translation matrix: Mojo to WGSL

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Mojo probe whose feature WGSL has too straight to WGSL, and naga checked the result. The compute probes of its language constructs also ran on a runtime (175 on vulkan-lavapipe, 6 on webgpu-vulkan), compared with WGSL's own probes. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 234 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>1 supported compute probe a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>
