# 🛡️ Replacement Cost and Collateral

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Rules](https://img.shields.io/badge/Rules-CRE52.2_%C2%B7_.10_%C2%B7_.18_%C2%B7_CRR_274--275-1f3a5f?style=flat-square)](Regulatory-Sources)
[![Cap](https://img.shields.io/badge/Cap-C_%3D_NICA_in_both_regimes-2ea44f?style=flat-square)](Basel-vs-CRR)
[![Evidence](https://img.shields.io/badge/Evidence-T08_published_%C2%B7_T16--T18_illustrative-0969da?style=flat-square)](Worked-Examples)

</p>

> 📌 **Guide, not policy.** [docs/methodology/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md) (support matrix, regime differences and the note on the cap) governs; where this page differs, the repository wins.

The replacement cost (RC) is the current-exposure part of the EAD: what the
bank would lose if the counterparty defaulted today, after the collateral it
holds. This page gives the RC formulas as the engine implements them, how
collateral and variation margin enter them in each regime, the cap on the EAD
of a margined netting set, and a worked example in which the cap binds.

**Status at `v1.0.0`:** version 1.0.0, released on 2026-10-17
([GitHub Release](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.0)).

---

## 🧾 Inputs

All amounts are per netting set, in the reporting currency, after haircuts, and
from the bank's side.

| Symbol | NettingSets / Trades column | Meaning | Sign |
| --- | --- | --- | --- |
| **V** | Sum of the trades' `MtM` | Net market value of the trades in the netting set, converted with the FX table | Positive: an asset of the bank |
| **VM** | `Net VM held (+) / posted (-)` | Net variation margin | Held minus posted |
| **NICA** | `NICA` | Net independent collateral amount: collateral other than VM, such as independent amounts and initial margin, held minus posted | Held minus posted |
| **TH** | `Threshold TH` | Threshold of the margin agreement: the exposure below which no VM is called | At least 0 |
| **MTA** | `MTA` | Minimum transfer amount | At least 0 |
| **C** | Results column `C (VM + NICA)` | Net collateral, C = VM + NICA | Positive if held |

A blank VM, NICA, threshold or MTA is 0; a negative threshold or MTA, or a
value that cannot be read, makes the netting set `INVALID`
([#147](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/147)). Haircuts,
eligibility and the exclusion of segregated collateral posted by the bank from
NICA are applied by the user before entry (CRE52.11, CRE52.17; CRR Art. 276).

---

## 🛡️ Unmargined netting sets

$$
\mathrm{RC} = \max(V - C,\; 0)
$$

| Text | Formula as printed | Collateral |
| --- | --- | --- |
| Basel, CRE52.10 | RC = max(V − C, 0) | C is the haircut value of net collateral held, calculated with the NICA methodology of CRE52.17 |
| CRR, Art. 275(1) | RC = max(CMV − NICA, 0) | NICA (Art. 272(12a)); no VM term |

On an ordinary unmargined netting set VM is 0, so C = NICA and the two formulas
give the same number. They differ only when variation margin is entered on an
unmargined netting set (below). CRE99 Example 4 gives the published check: V =
40 thousand, no collateral, **RC = 40 thousand** (CRE99.77, test T08).

---

## 🔒 Margined netting sets

$$
\mathrm{RC} = \max\big(V - C,\; \mathrm{TH} + \mathrm{MTA} - \mathrm{NICA},\; 0\big), \qquad C = \mathrm{VM} + \mathrm{NICA}
$$

| Text | Formula as printed |
| --- | --- |
| Basel, CRE52.18 | RC = max(V − C, TH + MTA − NICA, 0) |
| CRR, Art. 275(2) | RC = max(CMV − VM − NICA, TH + MTA − NICA, 0) |

The first term is today's exposure after all collateral. The second is the
largest exposure the agreement allows without a margin call: the threshold
plus the MTA, less the independent collateral that protects against it. The
engine implements both texts with one function, `SACCR_ReplacementCost`
(also available as a [worksheet function](Worksheet-Functions)).

The picture shows the two terms on an illustrative value path, and the PFE
that follows during the margin period of risk (select it to open the
full-size version):

[![Replacement cost and potential future exposure: on an illustrative value path, RC = V - C at default when it exceeds TH + MTA - NICA, and the PFE is the rise over the MPOR; the add-on is aggregated from trade to hedging set, asset class and netting set; the multiplier falls from 1 towards its 5% floor as collateral exceeds the value of the trades](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_RC_PFE.png)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/assets/SACCR_RC_PFE.svg)

CRE99 Example 5 shows the second term at work: V = 80, VM = 50, NICA = 150,
TH = 0 and MTA = 5 (USD thousands, CRE99.80–.82), so V − C = −120 and
TH + MTA − NICA = −145, and RC = max(−120, −145, 0) = **0**. The example's
published EAD (T14) depends on it, which is why the margined RC is "exercised"
under Basel in the traceability table, but no published output names it.

The same C enters the PFE multiplier, which uses V − C for both kinds of
netting set; see [Potential Future Exposure](Potential-Future-Exposure).

---

## ↔️ Variation margin on an unmargined netting set

A margined netting set is one where the counterparty posts variation margin
(CRE52.2). Variation margin entered on a netting set marked `Margined = N`
therefore means one of two things, and the regimes treat them differently
([#39](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/39)):

| Entered on an unmargined netting set | `BCBS` | `CRR` |
| --- | --- | --- |
| **VM held** (positive): the counterparty posts | `INVALID`: a counterparty that posts VM makes the netting set margined (CRE52.2) | `INVALID`, for the same reason (Art. 272(7)) |
| **VM posted** (negative): a one-way agreement in the counterparty's favour, the bank posts and does not receive | `VALID`: the netting set stays unmargined, and C includes the posted VM with a negative sign (CRE52.2; CRE52.10, footnote 2); an `INFO` line on Checks says so | `INVALID`: a one-way margin agreement is a margin agreement (Art. 272(7a)), so the netting set is margined (Art. 275(2)); enter it as `Margined = Y`, with the threshold of the agreement |

The posted VM raises the Basel RC. In the input-validation suite, a swap worth
30 on a Basel netting set with 1,000 of VM posted has
RC = max(30 − (−1,000), 0) = **1,030**, while the same inputs under CRR give an
`INVALID` netting set (`netting-set-unmargined-vm-posted-bcbs` and `-crr`,
illustrative). This is one of the eight recorded
[regime differences](Basel-vs-CRR).

---

## 🧢 The cap on a margined netting set

Both texts cap the EAD of a margined netting set at the EAD of the same netting
set without margin (CRE52.2; CRR Art. 274(3)). The engine calculates both and
reports the lower:

$$
\mathrm{EAD} = \min\big(\mathrm{EAD}_{\mathrm{margined}},\; \mathrm{EAD}_{\mathrm{cap}}\big)
$$

On the **unmargined basis** every element is recalculated as if there were no
margin agreement:

| Element | Margined basis | Unmargined basis (the cap) |
| --- | --- | --- |
| Collateral | C = VM + NICA | **C = NICA** |
| RC | max(V − C, TH + MTA − NICA, 0) | max(V − NICA, 0) |
| Maturity factor | 1.5 × sqrt(MPOR / 250) | sqrt(min(M, 1)), M floored at 10 business days |
| Multiplier | on V − C and the margined add-on | on V − NICA and the unmargined add-on |
| Results columns | `RC`, `AddOn aggregate`, `Multiplier`, `PFE`, `EAD margined` | `C (cap basis)`, `RC (cap basis)`, `AddOn unmargined`, `Multiplier (cap basis)`, `EAD cap (unmargined)` |

`Cap applied` on Results is `Y` when the cap is lower than the margined EAD,
`N` otherwise, and `n/a` for an unmargined netting set.

### Why C = NICA in both regimes

The cap is **not** a regime difference. Both texts define the collateral of a
netting set without margin without variation margin:

- **CRR.** Article 274(3) caps at the exposure of the netting set "not subject
  to any form of margin agreement"; its RC follows Article 275(1), whose NICA
  "does not include the variation margin posted or received"
  ([EBA Q&A 2023_6962](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/sources/EBA_QA_2023_6962.md),
  final, 15/03/2024).
- **Basel.** CRE52.2 caps at the EAD "calculated on an unmargined basis", and
  CRE52.10 takes C from the NICA methodology of CRE52.17. Posted VM enters C
  only for a one-way agreement where the bank alone posts (footnote 2), and
  CRE52.2 already treats that netting set as unmargined, so it never has a cap.

The prototype workbook used VM + NICA for the Basel cap; v1.0.0 uses NICA only
(#39), which is one of the
[differences from the prototype](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/CHANGELOG.md#differences-from-the-prototype-workbook).

### What the cap is for

CRE52.2 FAQ1 explains that the cap ignores exposure from a large threshold
that small or no transactions would never reach. The same FAQ notes an
anomaly: for margined trades with a residual maturity of 10 business days or
less, the margined maturity factor exceeds the unmargined one because of the
3/2 multiplier of CRE52.52, and the cap negates it.

---

## 🧮 Worked example: posted VM and a binding cap

The illustrative fixture
[`illustrative-posted-vm-cap`](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/tests/fixtures/illustrative-posted-vm-cap.json)
has one margined netting set (daily remargining, threshold and MTA 0, NICA 0)
that has **posted** 1.3 billion of VM against one short 10-year EUR swap,
notional 5,845 million, worth −1.1 billion, valued on 2026-09-30. Amounts in
EUR.

**Unmargined basis (the cap).**

| Step | Value |
| --- | --- |
| E = 3,650 / 365 years; SD = (1 − exp(−0.05 × 10)) / 0.05 | 7.869387 |
| Adjusted notional d = 5,845,000,000 × SD | 45,996,565,879.59 |
| Interest-rate add-on = 0.5% × d × MF 1 | 229,982,829.40 |
| C = NICA = 0; RC = max(−1,100,000,000 − 0, 0) | 0 |
| Multiplier = 0.05 + 0.95 × exp(−1,100,000,000 / (2 × 0.95 × 229,982,829.40)) | 0.126639 |
| PFE = 0.126639 × 229,982,829.40 | 29,124,892.39 |
| EAD cap = 1.4 × (0 + 29,124,892.39) | **40,774,849.35** |

**Margined basis.**

| Step | Value |
| --- | --- |
| C = VM + NICA = −1,300,000,000; V − C | 200,000,000 |
| RC = max(200,000,000, 0 + 0 − 0, 0) | 200,000,000 |
| MPOR = 10 + 1 − 1 = 10 days; MF = 1.5 × sqrt(10 / 250) | 0.3 |
| Add-on = 229,982,829.40 × 0.3 | 68,994,848.82 |
| Multiplier (V − C > 0) | 1 |
| EAD margined = 1.4 × (200,000,000 + 68,994,848.82) | 376,592,788.35 |

**Result.** EAD = min(376,592,788.35, 40,774,849.35) = **40,774,849.35** with
`Cap applied = Y`, identical under both regimes:

| Test | Case | Quantity | Expected | Class |
| --- | --- | --- | --- | --- |
| T16 | `illustrative-posted-vm-cap.bcbs` | `exposure_value` | 40,774,849.34860364 EUR | illustrative |
| — | `illustrative-posted-vm-cap.bcbs` | `cap_applied` | `Y` | illustrative |
| T17 | `illustrative-posted-vm-cap.crr` | `exposure_value` | 40,774,849.34860364 EUR | illustrative |
| T18 | `illustrative-posted-vm-cap.crr` | `cap_applied` | `Y` | illustrative |

The scenario is an engineering case, not an authoritative figure: it comes
from the rejected EBA question 2022_6354, and its expected values are the
maintainer's hand calculation (T16) and a Python implementation not in the
repository (T17, T18). The fixture has category `regime`, but both regimes give
the same EAD. CRE99 Example 5 under CRR (T15, illustrative) shows the opposite
case: the cap does not bind and the EAD equals the Basel 1,879 thousand.

---

## 🚫 Structures that are rejected

| Structure | Texts | Treatment |
| --- | --- | --- |
| Several margin agreements, or margined and unmargined trades, in one netting set | CRE52.74; CRR Art. 274(4) | Enter `MIXED` in the `Margin agreements` column: the netting set is `INVALID` |
| One margin agreement over several netting sets | CRE52.75; CRR Art. 275(3), 278(2) | Enter `SHARED`: the netting set is `INVALID` |

Declaring them is what keeps such a netting set from being calculated as if it
had a single agreement of its own. Any other value in the column is an input
error.

---

## ✅ Evidence

| Rule | Status | Cases |
| --- | --- | --- |
| Unmargined RC (CRE52.10; CRR Art. 275(1)) | Basel validated; CRR not validated | Published T08; illustrative `illustrative-ir-swap-unmargined` and the one-way cases |
| Margined RC (CRE52.18; CRR Art. 275(2)) | Basel exercised; CRR not validated | Published EAD T14 |
| Cap (CRE52.2; CRR Art. 274(3)) | Not validated: no published example makes it bind | Illustrative T15–T18 and `TEST_Invariants` |

---

## 🔗 Related

- [SA-CCR Overview](SA-CCR-Overview) · [Margining and MPOR](Margining-and-MPOR) · [Potential Future Exposure](Potential-Future-Exposure)
- [Basel vs CRR](Basel-vs-CRR) · [Worked Examples](Worked-Examples) · [Regulatory Sources](Regulatory-Sources)
- [Inputs](Inputs) · [Outputs and Statuses](Outputs-and-Statuses) · [Worksheet Functions](Worksheet-Functions)
