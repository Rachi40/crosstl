# CrossTL translation matrix: Mojo to HLSL

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Mojo probe whose feature HLSL has too straight to HLSL, and dxc checked the result. The compute probes of its language constructs also ran on a runtime (187 on vulkan-lavapipe), compared with HLSL's own probes. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 230 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>1 supported compute probe a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>
