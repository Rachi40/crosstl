# CrossTL translation matrix: HLSL to SPIR-V

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. The harness recorded compute probe verdicts (371 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.8 %: 461 supported, 0 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 0 refused, 1 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from dxc, the translation binds other resources than the native probe`: `integer-storage-image`

</details>

<details>
<summary>4 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, dxc writes no SPIR-V for it` (2): `InterlockedCompareExchangeFloatBitwise`, `InterlockedCompareStoreFloatBitwise`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`
- `on vulkan-lavapipe, its native probe did not run (driver-rejected)`: `WaveMatch`

</details>
