# ⚖️ Basel vs CRR

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Regimes](https://img.shields.io/badge/Regimes-CRR_%C2%B7_Basel_CRE52-1f3a5f?style=flat-square)](Regulatory-Basis)
[![Differences](https://img.shields.io/badge/Recorded_differences-8-d97706?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#regime-differences)
[![Cap](https://img.shields.io/badge/Cap-not_a_difference-2ea44f?style=flat-square)](Replacement-Cost-and-Collateral)

</p>

> 📌 **Guide, not policy.** The [regime differences](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#regime-differences) of docs/methodology/README.md govern; where this page differs, the repository wins.

K-SACCR calculates every netting set under one of two regimes: `CRR`, the EU
baseline and default, or `BCBS`, Basel CRE52. Where the texts agree the engine
has one implementation; where they differ, the difference is recorded with
locators in both texts before any code depends on it, and a test case shows it.
This page lists every recorded difference, what it does to the numbers, how
the workbook handles it and which tests cover it.

**Status at `v1.0.1`:** eight differences are recorded; version 1.0.1 was
released on 2026-10-18 ([GitHub Release](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.1)). The CRR
side of each row is implemented but, like every CRR rule in v1.0.1, not
numerically validated (see [Regulatory Basis](Regulatory-Basis)).

---

## 🔀 Recorded differences

| # | Topic | `CRR` (locator) | `BCBS` (locator) | Effect on numbers |
| --- | --- | --- | --- | --- |
| 1 | Interest-rate aggregation across maturity buckets | Only the formula with offsets (Art. 280a(3)) | The formula with offsets, or the sum of absolute bucket values at the bank's choice (CRE52.57(5)) | `IRBucketOffset` = FALSE is valid only under Basel |
| 2 | Asset classes | Six, with other risks (Art. 277(1)(f), 280f: factor 8%) | Five (CRE52.72) | Other-risk trades are rejected under Basel |
| 3 | Commodity hedging sets | Energy, metals, agricultural goods, other commodities and climatic conditions (Art. 277a(1)(e)); climatic conditions take 18% (Art. 280e(5)) | Energy, metals, agricultural and other commodities (CRE52.45, CRE52.70 step 2); CRE52.72 sets factors by commodity type, not by hedging set | Climatic trades form their own hedging set under CRR only |
| 4 | Single-name credit factor | By credit quality step 1–6 (Art. 280c(5), Table 3) | By rating AAA to CCC (CRE52.72) | Same factors on a different scale |
| 5 | Supervisory delta of interest-rate and commodity options | Shifted by the regulatory lambda (`CRR-RTS` Art. 5) | CRE52.40; the shift is the bank's judgement | Delta differs when a price or strike is near or below zero |
| 6 | Interest-rate maturity bucket 1 | End date > 0 and ≤ 1 year (Art. 280a(3), Table 2) | Less than one year (CRE52.57(3)) | An end date of exactly 1 year is in bucket 1 under CRR, bucket 2 under Basel |
| 7 | MPOR floor of a client facing its clearing member | 5 business days: the client, like the clearing member, replaces the 10-day minimum of Art. 285(2)(b) (Art. 279c(1)(b)) | 10 business days: if the conditions of CRE54.15 are met, the client takes the clearing member's treatment towards a CCP (CRE54.14), minimum MPOR 10 days for OTC derivatives (CRE54.8(2)); CRE54.16 changes only the risk weight, to 4%; if CRE54.14–.16 are not met, a bilateral trade (CRE54.17; CRE52.50). The 5-day floor of CRE54.12 is for the clearing member | Lower MPOR, so a lower maturity factor, for a CRR `CLIENT` netting set; `CM` takes 5 days in both |
| 8 | Variation margin posted under a one-way margin agreement (the bank posts, the counterparty does not) | A one-way agreement is a margin agreement (Art. 272(7), (7a)), so the netting set is margined (Art. 275(2)); entered as unmargined with VM posted, it is rejected | The netting set is unmargined (CRE52.2) and C includes the posted VM with a negative sign (CRE52.10, footnote 2) | Unmargined with posted VM: `INVALID` under CRR, `VALID` under Basel, where the posted VM raises RC |

### Workbook treatment and tests

| # | Workbook treatment | Covered by |
| --- | --- | --- |
| 1 | Params `IRBucketOffset`: TRUE (default) is the formula with offsets; FALSE is the sum of absolutes for Basel netting sets, and makes a CRR netting set with interest-rate trades `INVALID` with its EAD withheld | `illustrative-ir-sum-of-absolutes` (Basel); `TEST_InputValidation` `params-ir-sum-of-absolutes-crr`, `-bcbs`; relation in `TEST_Invariants` |
| 2 | Asset class `OT`, allowed only in CRR netting sets; one hedging set per identical risk factor; rejected under Basel, which makes the netting set `INCOMPLETE` | T24, T25 (CRR), T26 (Basel), fixture `illustrative-other-risks` |
| 3 | Commodity sub-class `CLIMATIC`: a CRR-only factor-table row with its own hedging set `CLIMATIC`, 18% | T27 (CRR only), fixture `illustrative-climatic-commodity` |
| 4 | Sub-classes `AAA`–`CCC` and `CQS1`–`CQS6` side by side in the factor table; unrated names entered as `CQS3`, `CQS5` or the mapped step | T28 (CRR only), fixture `illustrative-credit-quality-step` |
| 5 | CRR: λ computed per option, an entered λ ignored with a warning. Basel: λ from the Lambda shift column; a trade with P + λ or K + λ ≤ 0 is rejected | T20, T21 (CRR), T22 (Basel), fixture `illustrative-negative-ir-forward`; T23 (CRR only), `illustrative-negative-commodity-price` |
| 6 | The bucket follows the netting set's regime; its key stays `<1Y` in both | `TEST_InputValidation` `ir-bucket-boundaries-crr`, `-bcbs`; the add-on effect in `ir-bucket-offset-crr`, `-bcbs` |
| 7 | Client clearing role `N`, `CM` or `CLIENT` on NettingSets: `CM` takes `MPORFloorCleared` (5) in both regimes, `CLIENT` under CRR only; a Basel client keeps `MPORFloorBilateral` (10), with an `INFO` line | `TEST_InputValidation` `netting-set-clearing-client-crr`, `-bcbs`; for `CM`, `netting-set-clearing-member-crr`, `-bcbs` |
| 8 | Basel: `Margined = N` with negative VM is accepted, with an `INFO` line. CRR: rejected; enter `Margined = Y` with the threshold of the agreement | `TEST_InputValidation` `netting-set-unmargined-vm-posted-crr`, `-bcbs` (Basel RC 1,030) |

Every regime difference has a case that shows it, as the
[completeness policy](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/TEST_CASES.md#completeness-policy)
requires; for rows 3 and 4 only the CRR side has a case. All these cases are
illustrative.

---

## 🔎 The differences in numbers

| # | Example | `CRR` | `BCBS` |
| --- | --- | --- | --- |
| 1 | CRE99 Example 1 inputs with `IRBucketOffset` = FALSE | `INVALID`, EAD withheld | IR add-on 625,153.16, EAD 959,214.42 USD (illustrative), against 346,764.39 with offsets |
| 2 | Three other-risks swaps (`illustrative-other-risks`) | Other-risks add-on 880, EAD 1,232 (T24, T25) | Every trade `EXCLUDED`, netting set `INCOMPLETE: 3 of 3 trade(s) rejected` (T26) |
| 3 | Heating-degree-day swap (`illustrative-climatic-commodity`) | Hedging set `CO\|CLIMATIC\|STD`, factor 18% (T27) | Row `CO_CLIMATIC` is CRR-only: the trade is rejected |
| 4 | Single-name CDS on a name of credit quality step 2 | Factor 0.42% (T28) | The same factor for rating `A` |
| 5 | Receiver swaption, forward −0.20%, strike 0.10% (`illustrative-negative-ir-forward`) | λ = 0.10% − (−0.20%) = 0.30% (T20), δ = −0.994175 (T21) | No λ entered: rejected (T22) |
| 5 | Commodity call, price −5, strike −4 (`illustrative-negative-commodity-price`) | λ = −(1 + 0.1) × (−5) = 5.5 (T23) | λ as entered |
| 6 | Interest-rate swap ending exactly one year after the reporting date | Bucket 1 | Bucket 2 |
| 7 | Margined netting set, daily remargining, role `CLIENT` | MPOR 5, MF 0.212132 | MPOR 10, MF 0.3 |
| 8 | Unmargined swap worth 30 with 1,000 of VM posted | `INVALID` | RC = 30 − (−1,000) = 1,030 |

---

## 🧢 The cap is not a difference

Both regimes cap the EAD of a margined netting set at its EAD without margin,
and both calculate that unmargined EAD with **C = NICA**:

- **CRR.** Art. 274(3) caps at the exposure "not subject to any form of margin
  agreement"; its RC follows Art. 275(1), whose NICA "does not include the
  variation margin posted or received" (EBA Q&A 2023_6962, final, 15/03/2024).
- **Basel.** CRE52.2 caps at the EAD "calculated on an unmargined basis";
  CRE52.10 takes C from the NICA methodology of CRE52.17 and adds posted VM only
  for a one-way agreement where the bank alone posts (footnote 2), a netting set
  CRE52.2 already treats as unmargined.

So `illustrative-posted-vm-cap` gives 40,774,849.35 EUR under both regimes (T16,
T17), although the fixture has category `regime`. The prototype workbook used
VM + NICA for the Basel cap and gave a different Basel figure; v1.0.0 corrected
it ([#39](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/39)). Details
and the worked numbers are on
[Replacement Cost and Collateral](Replacement-Cost-and-Collateral).

---

## 🤝 Where the texts agree

The template's Basel_vs_CRR sheet compares 25 areas. Those marked *same* in
substance run through one implementation:

| Area | Both texts | Locators |
| --- | --- | --- |
| EAD and alpha | EAD = 1.4 × (RC + PFE); the consolidated CRR has no alpha exception by counterparty type | CRE52.1; CRR Art. 274(2) |
| Cap of a margined EAD | At the unmargined EAD, with C = NICA | CRE52.2, .10; CRR Art. 274(3), 275(1) |
| Margined RC | max(V − C, TH + MTA − NICA, 0) | CRE52.18; CRR Art. 275(2) |
| Multiplier | Floor 5%, the same exponential | CRE52.23; CRR Art. 278(3) |
| Supervisory duration | (exp(−0.05 S) − exp(−0.05 E)) / 0.05, floored at 10 business days | CRE52.34; CRR Art. 279b(1)(a) |
| FX adjusted notional | The foreign leg, or the larger converted leg | CRE52.35; CRR Art. 279b(1)(b) |
| Basis and volatility | Own hedging sets, SF × 0.5 and × 5 | CRE52.46–.47; CRR Art. 277a(2), 280 |
| Inflation | Interest rate, own hedging set per currency, 0.5% | Basel FAQ; CRR Art. 277(4)(a), 277a(1) |
| Supervisory option volatilities | The same table, with 150% for other risks under CRR | CRE52.72; CRR Art. 279a Table 1; `CRR-RTS` Art. 5(3) |
| Maturity factor | sqrt(min(M, 1)) unmargined, 1.5 × sqrt(MPOR / 250) margined; MPOR floors aside (row 7) | CRE52.48–.52; CRR Art. 279c |
| Sold options and sold protection | Optional reductions in both; not applied by K-SACCR, which gives a higher EAD | CRE52.1 FAQ1–2; CRR Art. 274(5), (7) |

### Differences that do not change the engine's numbers

| Area | Difference | Workbook treatment |
| --- | --- | --- |
| Risk-driver mapping | The CRR prescribes it (Art. 277(2)–(3), `CRR-RTS`); Basel lets supervisors require allocation to several classes | Not automated: one leg per risk category, same Economic trade ID |
| Option combinations | Explicit in the CRR (Art. 274(6)); Basel treats a combination of European options as separate trades (CRE52.42(4), .43) | Legs of one economic trade; legs in one class must be options |
| Several margin agreements; one agreement over several netting sets | Similar rules (CRE52.74–.75; CRR Art. 274(4), 275(3), 278(2)) | Not implemented: declared `MIXED` or `SHARED` and rejected |
| Proportional alternatives | EU only: simplified SA-CCR and the original exposure method (CRR Art. 273a, 281, 282) | Not implemented |
| Collateral eligibility and haircuts | Different rule sets (Basel credit risk mitigation; CRR Art. 276, 223) | Collateral is an input after haircuts |
| MPOR after disputes | Basel doubles F + N − 1 (CRE52.51(3)); the CRR's minimum is 2F + N − 1 (Art. 285(4)–(5)) | The engine uses 2 × (F + N − 1) in both regimes: a recorded decision, higher than the CRR minimum when N > 1; see [Margining and MPOR](Margining-and-MPOR) |

---

## 🖥️ The Basel_vs_CRR sheet

The workbook carries the comparison on its Basel_vs_CRR sheet: for each area,
the Basel and EU rule, whether they are the same, the effect on numbers, the
workbook treatment, the tests and the status of the source check.

![Basel_vs_CRR sheet of the workbook](https://raw.githubusercontent.com/danielep71/VBA-SACCR-Toolkit/main/docs/assets/SACCR_Basel_vs_CRR.png)

Column G (same or different) is green when it starts with "Same" and red bold
otherwise; column K (source check) is black for `VERIFIED` and red bold
otherwise (conditional formatting,
[#296](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/296)). The sheet
is a summary in the workbook; the methodology's regime-differences table is
the record that governs.

---

## 🔗 Related

- [SA-CCR Overview](SA-CCR-Overview) · [Regulatory Basis](Regulatory-Basis) · [Regulatory Sources](Regulatory-Sources)
- [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) · [Margining and MPOR](Margining-and-MPOR) · [Potential Future Exposure](Potential-Future-Exposure)
- [Worked Examples](Worked-Examples) · [Test Catalogue](Test-Catalogue) · [Workbook Guide](Workbook-Guide)
