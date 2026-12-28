# CrossTL translation matrix: Slang to HLSL

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Slang probe whose feature HLSL has too straight to HLSL, and dxc checked the result. The harness recorded compute probe verdicts (392 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 543 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>20 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (13): `QuadAll`, `QuadAny`, `WaveMatch`, `WaveMultiPrefixBitAnd`, `WaveMultiPrefixBitOr`, `WaveMultiPrefixBitXor`, `WaveMultiPrefixExclusiveBitAnd`, `WaveMultiPrefixExclusiveBitOr`, `WaveMultiPrefixExclusiveBitXor`, `WaveMultiPrefixExclusiveProduct`, `WaveMultiPrefixExclusiveSum`, `WaveMultiPrefixProduct`, `WaveMultiPrefixSum`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (4): `asfloat16`, `f32tof16_`, `half`, `unpackHalf2x16ToHalf`
- `on vulkan-lavapipe, dxc writes no SPIR-V for the translation`: `InterlockedCompareExchangeFloatBitwise`
- `on vulkan-lavapipe, slangc and dxc write no SPIR-V for it`: `WaveMultiPrefixCountBits`
- `on vulkan-lavapipe, slangc writes no SPIR-V for it`: `dst`

</details>
