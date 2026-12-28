# CrossTL translation matrix: Rust to Metal

Measured on commit [`29606ae`](https://github.com/CrossGL/crosstl/commit/29606aefdf6e0708ddca40f137bd7f7e3a73d814) at 2026-12-28T17:38:50Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature Metal has too straight to Metal, and metal checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.8 %: 423 supported, 0 refused, 1 wrong, 2 untested.

## Gaps

<details>
<summary>1 gaps: 0 refused, 1 wrong</summary>

Wrong, by cause:

- `the translation loses Decoration.Invariant`: `invariant-position`

</details>

<details>
<summary>2 untested: function 2</summary>

- `untested in the rust input row: the probe itself is rejected: error: saturating_add is not implemented yet`: `IVec3::saturating_add`
- `untested in the rust input row: the probe itself is rejected: error: saturating_sub is not implemented yet`: `IVec3::saturating_sub`

</details>
