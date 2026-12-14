# 🧾 Worksheet Functions

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![API](https://img.shields.io/badge/Public_API-12_SACCR__*_functions-217346?style=flat-square)
![Errors](https://img.shields.io/badge/Errors-%23NUM!_%C2%B7_%23VALUE!_%C2%B7_%23REF!-d73a49?style=flat-square)
![FormulaTest](https://img.shields.io/badge/FormulaTest-22_rows-0969da?style=flat-square)

</p>

> 📌 **Guide, not policy.** [docs/PUBLIC_API.txt](https://github.com/danielep71/K-SACCR/blob/main/docs/PUBLIC_API.txt) and the headers of [`SACCR_Formulas.bas`](https://github.com/danielep71/K-SACCR/blob/main/src/modules/SACCR_Formulas.bas) govern; where this page differs, the repository wins.

The module `SACCR_Formulas` is the **only supported API** of K-SACCR: twelve
`SACCR_*` functions that compute the SA-CCR building blocks. The engine calls
them for every regulatory formula, and you can type them in any cell to check
an intermediate figure on your own inputs. They depend on the VBA runtime
only (no `WorksheetFunction`), so results do not depend on the Excel version
or locale. Their names, arguments, defaults and results are a contract:
changing one is a public API change. Releases 1.1.0 and 1.2.0 left the
module and `docs/PUBLIC_API.txt` unchanged; 1.3.0 added
`SACCR_BusinessDays` and 1.3.5 its weekend mask and `SACCR_WeekendMask`
(#892), both listed in `docs/PUBLIC_API.txt` at `v1.3.5`.

---

## 🧭 Error contract (#42)

Each function checks the domain of its inputs and returns an Excel **error
value** instead of raising a VBA error or returning a misleading number:

| Error | Returned when |
| --- | --- |
| `#NUM!` | A number is outside its domain, or a result overflows the range of a `Double` |
| `#VALUE!` | A value that is not a number where one is needed: a text `Threshold` in `SACCR_LambdaCRR`; a text, Boolean or other non-number element in `SACCR_FactorAggregation` |
| `#REF!` | `SACCR_FactorAggregation` gets ranges or arrays of different sizes or shapes |
| The error itself | An error value inside an input range (`SACCR_FactorAggregation`) or as `Threshold` (`SACCR_LambdaCRR`) is passed on |

Eleven functions return a **`Variant`**, so they can carry the error value; a
VBA caller tests it with `IsError`. **`SACCR_NormCDF` returns a `Double`**: it
accepts any real number and has no error result. The documented floors (S
below 0, M below the minimum, SD below its floor) are **applied, not
rejected**.

---

## 📚 The twelve functions

| Function | Returns | Reference |
| --- | --- | --- |
| `SACCR_SupervisoryDuration(S, E, [FloorYears])` | Supervisory duration | CRE52.34; CRR Art. 279b |
| `SACCR_MaturityFactor(M, [Margined], [MPOR_BD], [MinBD], [BDPerYear])` | Maturity factor | CRE52.48, 52.52; CRR Art. 279c |
| `SACCR_OptionDelta(P, K, T, Vol, IsCall, IsBought, [Lambda])` | Supervisory delta of an option | CRE52.40; CRR Art. 279a |
| `SACCR_LambdaCRR(P, K, IsInterestRate, [Threshold])` | CRR lambda shift | Del. Reg. (EU) 2021/931 Art. 5, as amended by 2025/855 |
| `SACCR_CDODelta(A, D, IsLong)` | Supervisory delta of a CDO tranche | CRE52.41 |
| `SACCR_IREffectiveNotional(D1, D2, D3, [Rho12], [Rho23], [Rho13])` | IR effective notional across buckets | CRE52.57 |
| `SACCR_FactorAggregation(AddOns, Rhos)` | Single-factor aggregation | CRE52.61, .66, .70 |
| `SACCR_Multiplier(VminusC, AddOn, [FloorPct])` | PFE multiplier | CRE52.23; CRR Art. 278(3) |
| `SACCR_ReplacementCost(V, C, [Margined], [TH], [MTA], [NICA])` | Replacement cost | CRE52.10, .18; CRR Art. 275 |
| `SACCR_BusinessDays(StartDate, EndDate, [Holidays], [UseTarget], [WeekendMask])` (from 1.3.0; `WeekendMask` from 1.3.5) | Business days after `StartDate` up to and including `EndDate` | ECB TARGET closing days |
| `SACCR_WeekendMask([Mask])` (from 1.3.5) | The days of the weekend as a number, Monday 1 to Sunday 64 (96 = Saturday and Sunday) | — |
| `SACCR_NormCDF(x)` | Standard normal distribution N(x) | — |

### `SACCR_BusinessDays` and `SACCR_WeekendMask` (from 1.3.0 and 1.3.5)

```vb
Public Function SACCR_BusinessDays(ByVal StartDate As Double, ByVal EndDate As Double, Optional ByVal Holidays As Variant, Optional ByVal UseTarget As Boolean = True, Optional ByVal WeekendMask As Variant) As Variant
Public Function SACCR_WeekendMask(Optional ByVal Mask As Variant) As Variant
```

`SACCR_BusinessDays` counts the business days after `StartDate` up to and
including `EndDate`, negative for a reversed interval. The days of the
weekend mask, Saturday and Sunday by default, are never counted; the TARGET
closing days are counted out unless `UseTarget` is `FALSE`, and `Holidays` is
a date, a range or an array of further closing days. A date before 1 March
1900, or, under the TARGET rule, an interval that touches a year before 1999,
gives `#NUM!`; a weekend mask that `SACCR_WeekendMask` refuses gives
`#VALUE!`. The engine counts business days the same way.

`SACCR_WeekendMask` returns the days of the weekend as a number from 1 to
126 (Monday 1, Tuesday 2, Wednesday 4, Thursday 8, Friday 16, Saturday 32,
Sunday 64, added up). A blank or 0 gives 96; day names such as `"FRI,SAT"`
are accepted; 127, a text of seven 0s and 1s, a fraction or an unknown name
give `#VALUE!`.

### `SACCR_SupervisoryDuration`

```vb
Function SACCR_SupervisoryDuration(S As Double, E As Double, Optional FloorYears As Double = 0) As Variant
```

SD = (exp(−0.05 S) − exp(−0.05 E)) / 0.05, in years. S and E are years from
the reporting date; a negative S (already started) is floored at 0. The
result is at least `FloorYears` (ten business days is `10/250`).
**`#NUM!`** when E is before S after the floor, or `FloorYears` is negative.

```text
=SACCR_SupervisoryDuration(0, 10)           → 7.8693868057…
=SACCR_SupervisoryDuration(0, 0.01, 10/250) → 0.04
```

### `SACCR_MaturityFactor`

```vb
Function SACCR_MaturityFactor(M As Double, Optional Margined As Boolean = False, Optional MPOR_BD As Double = 10, Optional MinBD As Double = 10, Optional BDPerYear As Double = 250) As Variant
```

Unmargined: √min(max(M, MinBD / BDPerYear), 1). Margined:
1.5 × √(MPOR_BD / BDPerYear); M is then ignored. **`#NUM!`** when
`BDPerYear` ≤ 0, or (margined) `MPOR_BD` ≤ 0, or (unmargined) `MinBD` < 0.

```text
=SACCR_MaturityFactor(0.75)       → 0.8660254…
=SACCR_MaturityFactor(3/365)      → 0.2          (floored at 10 business days)
=SACCR_MaturityFactor(0, TRUE, 10) → 0.3
```

### `SACCR_OptionDelta`

```vb
Function SACCR_OptionDelta(P As Double, K As Double, T As Double, Vol As Double, IsCall As Boolean, IsBought As Boolean, Optional Lambda As Double = 0) As Variant
```

d1 = (ln((P + λ)/(K + λ)) + ½ Vol² T) / (Vol √T); bought call +N(d1), sold
call −N(d1), bought put −N(−d1), sold put +N(−d1). Result between −1 and 1.
**`#NUM!`** when T ≤ 0, Vol ≤ 0, P + λ ≤ 0 or K + λ ≤ 0.

```text
=SACCR_OptionDelta(0.06, 0.05, 1, 0.5, FALSE, TRUE) → -0.2693952…   (CRE99 Example 1 swaption)
```

### `SACCR_LambdaCRR`

```vb
Function SACCR_LambdaCRR(P As Double, K As Double, IsInterestRate As Boolean, Optional Threshold As Variant) As Variant
```

Interest rate: λ = max(threshold − min(P, K), 0), default threshold 0.001
(0.10%). Commodity: λ = max(−(1 + threshold) × min(P, K), 0), default 0.1.
Result 0 or positive. Under Basel the shift is left to judgement (CRE52.40
FAQ) and is entered on the trade instead. **`#VALUE!`** when `Threshold` is
not a number, **`#NUM!`** when it is negative, the error itself when it is an
error value.

```text
=SACCR_LambdaCRR(-0.002, 0.001, TRUE) → 0.003
=SACCR_LambdaCRR(-5, -4, FALSE)       → 5.5
```

### `SACCR_CDODelta`

```vb
Function SACCR_CDODelta(A As Double, D As Double, IsLong As Boolean) As Variant
```

δ = ±15 / ((1 + 14A)(1 + 14D)), positive for purchased protection.
**`#NUM!`** unless 0 ≤ A < D ≤ 1.

```text
=SACCR_CDODelta(0.03, 0.06, TRUE) → 5.7409675…
```

### `SACCR_IREffectiveNotional`

```vb
Function SACCR_IREffectiveNotional(D1 As Double, D2 As Double, D3 As Double, Optional Rho12 As Double = 0.7, Optional Rho23 As Double = 0.7, Optional Rho13 As Double = 0.3) As Variant
```

EN = √(D1² + D2² + D3² + 2ρ12 D1D2 + 2ρ23 D2D3 + 2ρ13 D1D3); the defaults
give the regulatory cross terms 1.4, 1.4 and 0.6. **`#NUM!`** when a
correlation is outside 0 to 1 or the three do not form a valid correlation
matrix (the same test the engine applies to `IRCorrBucket*`).

### `SACCR_FactorAggregation`

```vb
Function SACCR_FactorAggregation(AddOns As Variant, Rhos As Variant) As Variant
```

AddOn = √((Σ ρk Ak)² + Σ (1 − ρk²) Ak²). `AddOns` is a range, an array or a
single number (any sign; blank counts as 0); `Rhos` the matching correlations
0 to 1 (a blank correlation only beside a blank add-on). Two vectors are paired
in order whatever their orientation; anything else must have the same rows and
columns. **`#REF!`** for different sizes or shapes, **`#VALUE!`** for a
non-number element, **`#NUM!`** for a correlation outside 0 to 1, and the
first error value found in either input.

```text
=SACCR_FactorAggregation(E18:G18, H18:J18) → 282.1288…   (FormulaTest row 18, CRE99 Example 2)
```

### `SACCR_Multiplier`

```vb
Function SACCR_Multiplier(VminusC As Double, AddOn As Double, Optional FloorPct As Double = 0.05) As Variant
```

m = min(1, F + (1 − F) exp((V − C) / (2 (1 − F) AddOn))); 1 when AddOn is 0.
Result between F and 1. **`#NUM!`** when AddOn < 0 or F is not in [0, 1).

```text
=SACCR_Multiplier(-20, 282) → 0.9651926…
=SACCR_Multiplier(10, 282)  → 1
```

### `SACCR_ReplacementCost`

```vb
Function SACCR_ReplacementCost(V As Double, C As Double, Optional Margined As Boolean = False, Optional TH As Double = 0, Optional MTA As Double = 0, Optional NICA As Double = 0) As Variant
```

Unmargined: max(V − C, 0). Margined: max(V − C, TH + MTA − NICA, 0); TH, MTA
and NICA are used only when margined. **`#NUM!`** when a margined set has a
negative TH or MTA.

```text
=SACCR_ReplacementCost(5, 10, TRUE, 0, 10, 2) → 8
```

### `SACCR_NormCDF`

```vb
Function SACCR_NormCDF(x As Double) As Double
```

N(x) by the Hart (1968) double-precision algorithm as published by West
(2005), absolute error below 1E-14; N(−|x|) is taken as 0 beyond |x| = 37.
Any real number; no error result.

```text
=SACCR_NormCDF(1.96) → 0.9750021…
```

---

## 🧪 The FormulaTest sheet

FormulaTest unit-tests ten of the functions (not `SACCR_BusinessDays` and
`SACCR_WeekendMask`, which `TEST_Formulas` checks) on the workbook's yellow
inputs.
Each row computes the **same rule with Excel's own functions** (column L) and
with the VBA function (column M), so changing an input tests the function on
new values. Portfolio-level tests are on TestCatalogue (see
[Test Catalogue](Test-Catalogue)). From 1.1.0 the sheet is protected: only E4
and the yellow inputs can be changed, and from 1.3.0 also the seed in H4 and
the editable columns of the range table (see
[WORKBOOK_PROTECTION.md](https://github.com/danielep71/K-SACCR/blob/main/docs/workbook/WORKBOOK_PROTECTION.md)).

| Position | Content |
| --- | --- |
| **E4** | Tolerance, workbook name `FormulaTest_Tolerance`; template value 0.00001 (0.001%); data validation > 0 and ≤ 0.01 |
| Row 6 | Headers |
| **Rows 7–28** | 22 tests |
| C | Test name |
| D | Arguments (what Inputs 1–7 mean on that row) |
| E–K | Input 1 … Input 7 (yellow, editable) |
| L | Expected (Excel) |
| M | Function (VBA) |
| N | Rel. diff |
| O | Result: `PASS` / `FAIL` |
| P | Rule (CRE52 / CRR reference) |

| Rows | Function | Tests |
| --- | --- | --- |
| 7–9 | `SACCR_SupervisoryDuration` | S=0 E=10; S=1 E=11; floor 10/250 |
| 10–12 | `SACCR_MaturityFactor` | M = 0.75; M = 3 days (floor); margined, MPOR 10 |
| 13–15 | `SACCR_OptionDelta` | Bought put; sold call; with lambda shift |
| 16 | `SACCR_CDODelta` | 3–6% tranche, protection bought |
| 17 | `SACCR_IREffectiveNotional` | CRE99 Example 1, USD |
| 18 | `SACCR_FactorAggregation` | CRE99 Example 2 |
| 19–20 | `SACCR_Multiplier` | V − C = −20; V − C > 0 |
| 21 | `SACCR_ReplacementCost` | Margined, TH 0, MTA 10, NICA 2 |
| 22–23 | `SACCR_NormCDF` | x = 1.96; x = −4 |
| 24–28 | `SACCR_LambdaCRR` | Three interest-rate and two commodity cases |

### Normalized difference

Column N is labelled **Rel. diff** but is a **normalized** difference:

```text
Rel. diff = |Function − Expected| / max(1, |Expected|)
=IFERROR(ABS(M7-L7)/MAX(1,ABS(L7)),"")
```

It is a relative error only when |Expected| ≥ 1; below 1 it is an absolute
difference. A row **PASSes** when Rel. diff ≤ E4
(`=IF(ISNUMBER(N7),IF(N7<=FormulaTest_Tolerance,"PASS","FAIL"),"FAIL")`); an
error value fails. Below about 1E-16 (double precision) only an exact match
passes.

The Expected formulas apply the same boundaries as the functions: a negative
duration start is floored at zero, a non-positive add-on or a positive V − C
gives a multiplier of 1. Agreement between Excel and VBA is a regression
check of the implementation, **not** an independent regulatory validation;
from 1.3.0, 14 of the 22 rows are also checked by `TEST_Formulas` against the
R package `SACCR`, an independent implementation (#100).

**Randomize inputs** (from 1.3.0,
[#165](https://github.com/danielep71/K-SACCR/issues/165)) draws every input
of every test within its range, as values, from a seed written beside the
tolerance (`H4`): type a seed and press the button to replay a draw. The
ranges are in an editable table on the sheet, from row 30; a range that leaves
a function's domain is refused with a message. **Restore defaults** writes the
delivered inputs back. `TEST_FormulaRandom` runs 1,000 reproducible draws of
each range set.

<details>
<summary>Screenshot: FormulaTest</summary>

<br>

![FormulaTest sheet: unit tests of the SACCR_ worksheet functions, each with its inputs, the value recomputed with Excel's own functions, the function's value, the relative difference, PASS and the CRE52 or CRR rule](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_FormulaTest.png)

</details>

The domain and error contract itself is tested by the `TEST_Formulas` suite
(at `v1.3.5` 12 cases, 149 checks on 64-bit; 147 on 32-bit, which skips two
`LongLong` checks; it also checks the engine's calendar against
`SACCR_BusinessDays`), which also writes the formulas on a temporary sheet to check that the
same results reach worksheet cells. From 1.1.0 that case unprotects the
workbook structure for the temporary sheet and protects it again.

---

## 🔗 Related

- [How It Works](How-It-Works) — where the engine calls each function
- [Test Catalogue](Test-Catalogue) — TEST_Formulas and TEST_Harness
- Regulation: [Potential Future Exposure](Potential-Future-Exposure) · [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) · [Margining and MPOR](Margining-and-MPOR)
- [Workbook Guide](Workbook-Guide) · [Home](Home)
