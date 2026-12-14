# 🛡️ Replacement Cost and Collateral

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Rules](https://img.shields.io/badge/Rules-CRE52.2_%C2%B7_.10_%C2%B7_.18_%C2%B7_CRR_274--275-1f3a5f?style=flat-square)](Regulatory-Sources)
[![Cap](https://img.shields.io/badge/Cap-C_%3D_NICA_in_both_regimes-2ea44f?style=flat-square)](Basel-vs-CRR)
[![Evidence](https://img.shields.io/badge/Evidence-T08_published_%C2%B7_T16--T18_illustrative-0969da?style=flat-square)](Worked-Examples)

</p>

> 📌 **Guide, not policy.** [docs/methodology/README.md](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md) (support matrix, regime differences and the note on the cap) is the project's governing implementation specification. Applicable law and the official regulatory texts prevail over the repository and this guide; implementation and validation boundaries are stated below.

The replacement cost (RC) measures exposure arising from replacing transactions
following a counterparty default, as a component of regulatory EAD.
For unmargined transactions it measures exposure on immediate default and
close-out, after recognised net collateral. For margined transactions it also
reflects the exposure that can arise without triggering a variation-margin
call; it need not equal today's net mark-to-market exposure. It is not a
prediction of the realised credit loss (CRE52.3–.4, .14, .19).
This page gives the RC formulas as the engine implements them, how
collateral and variation margin enter them in each regime, the cap on the EAD
of a margined netting set, and a worked example in which the cap binds.

**Status at `v1.3.5`:** version 1.3.5, released on 2026-12-08
([GitHub Release](https://github.com/danielep71/K-SACCR/releases/tag/v1.3.5)).
The RC and cap rules are unchanged from 1.0.1. From 1.3.0 the FX table quotes
units of the currency per one unit of the reporting currency, and an amount is
converted by dividing it by that rate, the reciprocal of the 1.2.0 quote
([Inputs](Inputs)). From 1.3.5 `Results` also shows the EAD pre-CRM
([Outputs and Statuses](Outputs-and-Statuses)).

---

## 🧾 Inputs

The formulas use netting-set amounts in the reporting currency, from the
bank's perspective. The engine converts trade MtM with the FX table; VM,
NICA, TH and MTA on NettingSets must already be in the reporting currency.
Collateral amounts are entered after the applicable valuation adjustments;
this does not mean applying collateral haircuts to trade MtM, TH or MTA.

| Symbol | NettingSets / Trades column | Meaning | Sign |
| --- | --- | --- | --- |
| **V** | Sum of the trades' `MtM` | Net market value of the trades, gross of collateral, converted with the FX table; corresponds to CMV under CRR | Positive: an asset of the bank |
| **VM** | `Net VM held (+) / posted (-)` | Recognised variation margin, after applicable collateral adjustments | Held minus posted |
| **NICA** | `NICA` | Net independent collateral amount: recognised collateral other than VM, such as independent amounts and initial margin, after adjustments and the bankruptcy-remote exclusion below | Held minus posted |
| **TH** | `Threshold TH` | Applicable threshold before the counterparty must provide collateral to the bank; use the relevant side of the agreement | At least 0 |
| **MTA** | `MTA` | Minimum transfer amount applicable to the counterparty's collateral transfer to the bank | At least 0 |
| **C** | Results column `C (VM + NICA)` | Net collateral, C = VM + NICA | Positive if held |

A blank VM, NICA, threshold or MTA is 0; a negative threshold or MTA, or a
value that cannot be read, makes the netting set `INVALID`
([#147](https://github.com/danielep71/K-SACCR/issues/147)). A blank is a
zero input, not confirmation that the contractual amount is actually zero.
From 1.1.0 these NettingSets columns can also be filled from a CSV file,
through the `Import_NettingSets` staging sheet and **Commit import**; the run
reads them as before.

**Preparing collateral inputs.** Eligibility, haircuts, currency-mismatch
adjustments and legal protection are the user's responsibility:

- Exclude collateral posted by the bank from NICA only when it is segregated
  from the counterparty's assets **and bankruptcy remote** in the event of
  that counterparty's default or insolvency. Segregation alone is insufficient
  (CRE52.17; CRR Art. 276(1)(g)). Received independent collateral can be
  segregated or unsegregated, provided the bank can use it to offset exposure
  on the counterparty's default and the recognition conditions are met
  (CRE52.16–.17).
- Adjust collateral received downwards and collateral posted upwards in
  absolute value before applying its negative sign. Under CRR Art. 276(2),
  posted collateral uses `C × (1 + Hc + Hfx)`; received collateral follows
  Art. 223. The applicable rules and holding periods matter: under Basel,
  CRE52.5, .10 FAQ1 and .11 distinguish the haircut horizons for margined and
  unmargined exposures. The workbook does not derive these adjustments.
- Under CRR Art. 276(1)(a)–(b), eligible collateral depends on whether all
  transactions are in the trading book (Arts. 197 and 299) or at least one is
  in the non-trading book (Art. 197). The workbook does not establish
  collateral eligibility or enforceability.
- Never count the same collateral item in both VM and NICA (CRR
  Art. 276(1)(e)). Keep trade MtM gross of collateral, so that subtracting
  collateral in RC does not count it twice.

Netting also requires legal recognition. Group transactions only where the
applicable netting conditions are met; otherwise each transaction is its own
netting set. The workbook does not verify legal opinions or enforceability
(CRE52.7–.8; CRR Art. 272(4), 295–298).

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

The first term is today's net market value less recognised net collateral,
including collateral posted with a negative sign. The second is the
largest exposure the agreement allows without a margin call: the threshold
plus the MTA, less the independent collateral that protects against it. The
engine implements both texts with one function, `SACCR_ReplacementCost`
(also available as a [worksheet function](Worksheet-Functions)).

The picture illustrates the two terms and the possible increase in exposure
during the margin period of risk (select it to open the full-size version).
Its path is schematic: the regulatory PFE is calculated from the add-on and
multiplier, not measured as the realised rise along this particular path:

[![Replacement cost and potential future exposure: on an illustrative value path, RC = V - C at default when it exceeds TH + MTA - NICA, and the PFE is the rise over the MPOR; the add-on is aggregated from trade to hedging set, asset class and netting set; the multiplier falls from 1 towards its 5% floor as collateral exceeds the value of the trades](https://raw.githubusercontent.com/danielep71/K-SACCR/main/docs/assets/SACCR_RC_PFE.png)](https://github.com/danielep71/K-SACCR/blob/main/docs/assets/SACCR_RC_PFE.svg)

CRE99 Example 5 illustrates the **zero floor**: V = 80, VM = 50, NICA = 150,
TH = 0 and MTA = 5 (USD thousands, CRE99.80–.82), so V − C = −120 and
TH + MTA − NICA = −145, and RC = max(−120, −145, 0) = **0**.
Both exposure terms are negative; the second term does not determine this RC.

**A published example where the second term determines RC.** In
[CRE99.102–.104](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/99/inforce/2023-01-01/published/2020-03-27),
the bank has V = €80 million, VM received = €79.5 million, TH = 0 and
MTA = €1 million. Independent collateral received and non-segregated
independent collateral posted are both €10 million, so NICA = 0:

| Term | EUR millions |
| --- | --- |
| V − C = 80 − 79.5 | 0.5 |
| TH + MTA − NICA = 0 + 1 − 0 | 1 |
| Zero floor | 0 |
| **RC = max(0.5, 1, 0)** | **1** |

This distinguishes an RC of €1 million from today's net exposure of
€0.5 million. The reference is published, but this additional example is not
an implemented validation case in the v1.3.5 catalogue.

The v1.3.5 traceability table calls margined RC **exercised** because the
catalogued published EAD T14 depends on it. That describes the tests actually
adopted, not the absence of a published RC: CRE99.82 explicitly presents the
RC calculation, and CRE99.102–.104 gives the further example above. Promoting
the rule to validated requires a dedicated expected RC, its source locator
and a passing test under the project's evidence policy.

The same C enters the PFE multiplier, which uses V − C for both kinds of
netting set; see [Potential Future Exposure](Potential-Future-Exposure).

---

## ↔️ Variation margin on an unmargined netting set

Under Basel, a margined netting set is covered by an agreement under which
the counterparty **has to post** variation margin (CRE52.2). Classification
follows the contractual obligation, not the sign or existence of today's VM
balance. A two-way agreement remains margined when VM is zero or when the
bank is currently the party posting it. Under CRR, one-way margin agreements
also fall within the margin-agreement definition (Art. 272(7), (7a)).

The following table describes the engine's checks when the user has entered
`Margined = N`; the engine does not independently verify the contract
([#39](https://github.com/danielep71/K-SACCR/issues/39)):

| Entered on an unmargined netting set | `BCBS` | `CRR` |
| --- | --- | --- |
| **VM held** (positive) | `INVALID`: inconsistent with the declared unmargined treatment when the amount is VM under an agreement requiring the counterparty to post it (CRE52.2) | `INVALID`: VM under a margin agreement requires margined treatment (Art. 272(7)) |
| **VM posted** (negative), with `Margined = N` intended to represent a genuine one-way agreement under which only the bank must post | `VALID` if the other inputs pass: the engine assumes that one-way arrangement, keeps the set unmargined and includes posted VM in C with a negative sign (CRE52.2; CRE52.10, footnote 2); Checks records an `INFO` line | `INVALID`: a one-way margin agreement is a margin agreement (Art. 272(7a)), so the netting set is margined (Art. 275(2)); enter it as `Margined = Y`, with the threshold of the agreement |

A negative VM balance alone does not establish that the agreement is
one-way. The user must verify that only the bank is obliged to post; an
ordinary two-way CSA entered as `Margined = N` would be misclassified even
if the engine accepts the negative balance. Collateral received without a
VM obligation must be classified according to its terms rather than being
labelled VM solely because cash was received.

The posted VM raises the Basel RC. In the input-validation suite, a swap worth
30 on a Basel netting set with 1,000 of VM posted has
RC = max(30 − (−1,000), 0) = **1,030**, while the same inputs under CRR give an
`INVALID` netting set (`netting-set-unmargined-vm-posted-bcbs` and `-crr`,
illustrative). This is a recorded [regime difference](Basel-vs-CRR).

Settlement is different from collateral: a contractual payment that settles
the exposure and resets the contract's value to zero is not simply VM held
against an unchanged MtM. Qualifying settlement/reset terms can change the
remaining maturity under CRE52.37(5) and CRR Art. 279c(2). From 1.0.2 such a
trade is declared with Settlement type `STM` and its next reset date in an
unmargined netting set; daily variation margin alone is not `STM`, and an
`STM` trade in a margined netting set makes it `INVALID`. See
[Margining and MPOR](Margining-and-MPOR) and the
[settlement and reset coverage](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/CLEARING_COVERAGE.md#settlement-and-reset)
for the input contract and its limitations.

---

## 🧢 The cap on a margined netting set

Both texts cap the EAD of a margined netting set at the EAD of the same netting
set without margin (CRE52.2; CRR Art. 274(3)). The engine calculates both and
reports the lower:

$$
\mathrm{EAD} = \min\big(\mathrm{EAD}_{\mathrm{margined}},\; \mathrm{EAD}_{\mathrm{cap}}\big)
$$

On the **unmargined basis**, the engine recalculates RC, maturity factors,
add-ons, the multiplier and EAD as follows, retaining the entered NICA:

| Element | Margined basis | Unmargined basis (the cap) |
| --- | --- | --- |
| Collateral | C = VM + NICA | **C = NICA** |
| RC | max(V − C, TH + MTA − NICA, 0) | max(V − NICA, 0) |
| Maturity factor | 1.5 × sqrt(MPOR / 250) | sqrt(min(M, 1)), M floored at 10 business days |
| Multiplier | on V − C and the margined add-on | on V − NICA and the unmargined add-on |
| Results columns | `RC`, `AddOn aggregate`, `Multiplier`, `PFE`, `EAD margined` | `C (cap basis)`, `RC (cap basis)`, `AddOn unmargined`, `Multiplier (cap basis)`, `EAD cap (unmargined)` |

`Cap applied` on Results is `Y` when the cap is lower than the margined EAD,
`N` otherwise, and `n/a` for an unmargined netting set.

The table uses the default convention of 250 business days per year; M is in
years, and the unmargined maturity factor is determined trade by trade.
The engine uses the same already-adjusted NICA input on both bases: it does
not recalculate collateral haircuts when constructing the cap. For non-cash
collateral, the user must assess the applicable haircut horizons and whether
the supplied input represents the required treatment; the workbook has no
separate NICA input for the cap basis.

**Reading Results when the cap binds.** The ordinary `RC`, `AddOn aggregate`,
`Multiplier` and `PFE` columns continue to show the margined basis; they are
not overwritten with cap-basis components. Consequently, final EAD can be
less than `Alpha × (RC + PFE)` calculated from those columns. Reconcile it
against `EAD margined`, `EAD cap (unmargined)` and `Cap applied`.

### Why C = NICA in both regimes

The cap is **not** a regime difference. Both texts define the collateral of a
netting set without margin without variation margin:

- **CRR.** Article 274(3) caps at the exposure of the netting set "not subject
  to any form of margin agreement"; its RC follows Article 275(1), whose NICA
  "does not include the variation margin posted or received"
  ([EBA Q&A 2023_6962](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/sources/EBA_QA_2023_6962.md),
  final, 15/03/2024; [official EBA answer](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2023_6962)).
  This is the EBA's non-binding interpretation; the submitter's question and
  proposed interpretation are distinct from that final answer.
- **Basel.** CRE52.2 caps at the EAD "calculated on an unmargined basis", and
  CRE52.10 takes C from the NICA methodology of CRE52.17. Posted VM enters C
  only for a one-way agreement where the bank alone posts (footnote 2), and
  CRE52.2 already treats that netting set as unmargined, so it never has a cap.

The prototype workbook used VM + NICA for the Basel cap; from v1.0.0 the
engine uses NICA only (#39), which is one of the
[differences from the prototype](https://github.com/danielep71/K-SACCR/blob/main/CHANGELOG.md#differences-from-the-prototype-workbook).

### What the cap is for

CRE52.2 FAQ1 explains that the cap ignores exposure from a large threshold
that small or no transactions would never reach. The same FAQ notes an
anomaly: for margined trades with a residual maturity of 10 business days or
less, the margined maturity factor exceeds the unmargined one because of the
3/2 multiplier of CRE52.52, and the cap negates it.

---

## 🧮 Worked example: posted VM and a binding cap

The illustrative fixture
[`illustrative-posted-vm-cap`](https://github.com/danielep71/K-SACCR/blob/main/tests/fixtures/illustrative-posted-vm-cap.json)
has one margined netting set (daily remargining, threshold and MTA 0, NICA 0)
that has **posted** 1.3 billion of VM against one short 10-year EUR swap,
notional 5,845 million, worth −1.1 billion, valued on 2026-09-30. Amounts in
EUR. Its margined flag assumes an agreement requiring the counterparty to
post VM when the bank has a collateral claim; today's posted balance does
not imply a one-way agreement.

All intermediate calculations use **unrounded values**. The displayed values
below are rounded for readability and should not be used recursively to
reproduce the final cents. The end date is 2036-09-27, exactly 3,650 days after
the valuation date, with the fixture's 365-calendar-day convention.

**Unmargined basis (the cap).**

| Step | Value |
| --- | --- |
| E = 3,650 / 365 years; SD = (1 − exp(−0.05 × 10)) / 0.05 | 7.869387 |
| Adjusted notional d = 5,845,000,000 × SD | 45,996,565,879.59 |
| Interest-rate add-on = 0.5% × d × MF 1 | 229,982,829.40 |
| C = NICA = 0; RC = max(−1,100,000,000 − 0, 0) | 0 |
| Multiplier = 0.05 + 0.95 × exp(−1,100,000,000 / (2 × 0.95 × 229,982,829.40)) | 0.126639 |
| PFE = unrounded multiplier × unrounded add-on | 29,124,892.39 |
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
from the rejected EBA question 2022_6354, and its expected values are a
hand calculation (T16) and a Python implementation not in the
repository (T17, T18). The fixture has category `regime`, but both regimes give
the same EAD. CRE99 Example 5 under CRR (T15, illustrative) shows the opposite
case: the cap does not bind and the EAD equals the Basel 1,879 thousand.

---

## 🚫 Structures that are rejected

| Structure | Texts | Treatment |
| --- | --- | --- |
| Several margin agreements, or margined and unmargined trades, in one netting set | CRE52.74; CRR Art. 274(4) | Enter `MIXED` in the `Margin agreements` column: the netting set is `INVALID` |
| One margin agreement over several netting sets | CRE52.75; CRR Art. 275(3), 278(2) | Enter `SHARED`: the netting set is `INVALID` |
| A settled-to-market trade in a margined netting set (from 1.0.2) | CRE52.74; CRR Art. 274(4) | `INVALID: STM requires unmargined treatment; mixed margined/unmargined netting sets are not supported`, a limitation of the engine |

Declaring them is what keeps such a netting set from being calculated as if it
had a single agreement of its own. A blank means the ordinary supported
structure; any non-blank value other than `MIXED` or `SHARED` is an input
error. Leaving the field blank does not establish that the agreement really
has a supported structure: the workbook cannot infer an undeclared legal
arrangement from the amounts.

From 1.0.2 a clearing member's trade exposure to a CCP (role `CCP`) uses the
same RC and cap as any netting set: its exposure value is SA-CCR. Collateral
the bank posted to the CCP and that is held bankruptcy remote is left out of
NICA by the user; posted collateral that is not bankruptcy remote is entered
in NICA with a negative sign (CRE52.17; CRE54.21, .23; CRR Art. 306(2)).
Whether the CCP retains VM without protecting the collateral changes only
the maturity factor ([Margining and MPOR](Margining-and-MPOR)). A CCP entered
as an ordinary counterparty with role `N` is calculated as bilateral and
cannot be detected. See [Regulatory Basis](Regulatory-Basis) and the
[clearing coverage](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/CLEARING_COVERAGE.md).

---

## ✅ Evidence

| Rule | Status | Cases |
| --- | --- | --- |
| Unmargined RC (CRE52.10; CRR Art. 275(1)) | Basel validated; CRR validated by production reconciliation and by the independent implementation from 1.3.0 (#667, #100) | Published T08; illustrative `illustrative-ir-swap-unmargined` and the one-way cases |
| Margined RC (CRE52.18; CRR Art. 275(2)) | Basel exercised in the v1.3.5 catalogue; CRR validated by production reconciliation and, with threshold, MTA and NICA, by the independent implementation from 1.3.0 (#667, #100) | Published EAD T14; the available published RC references in CRE99.82 and .102–.104 are not direct RC checks in that catalogue |
| Cap (CRE52.2; CRR Art. 274(3)) | Not validated: none of the adopted published checks T01–T14 makes it bind, and neither the production reconciliation of #667 nor the independent implementation of #100 covers it | Illustrative T15–T18 and `TEST_Invariants` |

These are the recorded test statuses, not a claim that published reference
values are unavailable. Adding a worked example to this page does not add a
test to the workbook or change a rule's validation status. Collateral
eligibility, haircut derivation, legal netting and the accuracy of user inputs
also remain outside those numerical checks.

---

## 🔗 Related

- [SA-CCR Overview](SA-CCR-Overview) · [Margining and MPOR](Margining-and-MPOR) · [Potential Future Exposure](Potential-Future-Exposure)
- [Basel vs CRR](Basel-vs-CRR) · [Worked Examples](Worked-Examples) · [Regulatory Sources](Regulatory-Sources)
- [Inputs](Inputs) · [Outputs and Statuses](Outputs-and-Statuses) · [Worksheet Functions](Worksheet-Functions)
