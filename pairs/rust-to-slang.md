# CrossTL translation matrix: Rust to Slang

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature Slang has too straight to Slang, and slangc checked the result. The harness recorded compute probe verdicts (391 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 484 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>3 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (2): `read_clock_khr`, `read_clock_uvec2_khr`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>
