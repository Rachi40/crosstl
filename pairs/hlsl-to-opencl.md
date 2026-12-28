# CrossTL translation matrix: HLSL to OpenCL C

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature OpenCL C has too straight to OpenCL C, and clang checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.6 %: 260 supported, 1 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 1 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.opencl-lowering-unsupported: OpenCLLoweringRefused: OpenCL C cannot lower N construct: function: 'inverseSqrt' is neither a program function nor an OpenCL C built-in (target opencl) [project.translate.opencl-lowering-unsupported]`: `rsqrt`

</details>
