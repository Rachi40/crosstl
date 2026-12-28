# CrossTL translation matrix: Metal to Rust

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime (255 on vulkan-lavapipe), compared with Rust's own probes. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.5 %: 410 supported, 0 refused, 2 wrong, 2 untested.

## Gaps

<details>
<summary>2 gaps: 0 refused, 2 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from rust-gpu, the translation binds other resources than the native probe` (2): `integer-storage-image`, `unorm-storage-image`

</details>

<details>
<summary>2 untested: function 2</summary>

- `the target's own probe is rejected: error: saturating_add is not implemented yet`: `addsat`
- `the target's own probe is rejected: error: saturating_sub is not implemented yet`: `subsat`

</details>

<details>
<summary>1 supported compute probe a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>
