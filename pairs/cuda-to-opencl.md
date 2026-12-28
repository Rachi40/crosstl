# CrossTL translation matrix: CUDA to OpenCL C

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native CUDA probe whose feature OpenCL C has too straight to OpenCL C, and clang checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.7 %: 306 supported, 4 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>4 gaps: 4 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.rule-inexpressible: RuleInexpressibleError: __cgl_libm_sin on a N-bit floating-point operand has no helper for opencl: the helper takes binary32 values only (target opencl) [project.translate.rule-inexpressible]` (2): `sin`, `sincos`
- `project.translate.opencl-lowering-unsupported: OpenCLLoweringRefused: OpenCL C cannot lower N construct: function: 'remquo' is neither a program function nor an OpenCL C built-in (target opencl) [project.translate.opencl-lowering-unsupported]`: `remquo`
- `project.translate.rule-inexpressible: RuleInexpressibleError: __cgl_libm_cos on a N-bit floating-point operand has no helper for opencl: the helper takes binary32 values only (target opencl) [project.translate.rule-inexpressible]`: `cos`

</details>
