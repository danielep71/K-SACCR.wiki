# 🧭 Regulatory Basis

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Regimes](https://img.shields.io/badge/Regimes-CRR_default_%C2%B7_Basel_per_netting_set-1f3a5f?style=flat-square)](Basel-vs-CRR)
[![Parameters](https://img.shields.io/badge/Parameter_set-CRE52--CRR--2026--10--09-6f42c1?style=flat-square)](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#parameters)
[![Validated](https://img.shields.io/badge/Validated-CRE99_T01--T14_only-0969da?style=flat-square)](Validation-Approach)

</p>

> 📌 **Guide, not policy.** [docs/methodology/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md) (regulatory basis, assumptions and scope, support matrix, parameters, traceability) governs; where this page differs, the repository wins.

This page sets out the project's regulatory policy: which regimes K-SACCR
calculates, what the first release covers and leaves out, how a run is
classified against the regulatory parameter set, what counts as validation, and
what remains the user's responsibility.

**Status as of 2026-10-16 (main `0a6138c`):** nothing has been released;
version 1.0.0 is in preparation
([#46](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/46)). The
methodology records no open decision at present.

---

## ⚖️ Regimes

Decided by the owner on 2026-10-06 in
[#8](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/8).

| Regime | Identifier | Role |
| --- | --- | --- |
| EU Capital Requirements Regulation, SA-CCR | `CRR` | **Baseline.** Default for every calculation and test case |
| Basel Framework, CRE52 | `BCBS` | Also supported; implemented as differences from the baseline |

- The **Regime** parameter on Params sets the default, `CRR` in the template.
- The **Regime override** column on NettingSets sets a netting set to `BCBS`
  or `CRR`; blank takes the Params default, any other value makes the netting
  set `INVALID`.
- Every Results row reports its regime, every expected test value names its
  regime, and Results has one total per regime, `TOTAL CRR` then `TOTAL BCBS`,
  with no total across regimes.
- Where the texts agree, the engine has one implementation tagged with both
  rule IDs. Where they differ, the difference is recorded in the methodology's
  [regime differences](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#regime-differences)
  before any code depends on it; see [Basel vs CRR](Basel-vs-CRR).

A Basel example that gives the same number under CRR is not thereby a published
CRR result: CRE99 Example 5 under CRR (T15) is illustrative.

---

## 🧾 Decisions behind the basis

The settled decisions, from the methodology's
[assumptions and scope](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#assumptions-and-scope):

| Topic | Decision | Date, issue |
| --- | --- | --- |
| Sources | `CRR` is the consolidated CRR of 26.06.2026 (version 021.001) with Delegated Regulation (EU) 2021/931 as amended by (EU) 2025/855 and the EBA Q&A 2023_6962; `BCBS` is CRE52 effective 1 January 2023, last updated 5 June 2020 | 2026-10-09, decisions 1–2, [#33](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/33) |
| Scope | Full SA-CCR only; inputs that ask for anything else are rejected, since a limitation stated only in prose is not enough | 2026-10-09, decision 3, #33 |
| Margined netting sets | In scope, with VM, NICA, threshold, MTA and MPOR as inputs | 2026-10-09, decision 4, #33 |
| Day count | S, E, M and T in years of 365 calendar days (`DaysPerYear`); floors and MPOR in business days of 250 a year (`BusinessDaysPerYear`); no holiday calendars | 2026-10-09, decision 5, #33 |
| Currency | Amounts are converted into the reporting currency with the FX table on Params, whose rates the user supplies | 2026-10-09, decision 6, #33 |
| Test cases | VBA generated from the JSON test files by a checked tool; cases run through the input sheets | 2026-10-06, decision 7, [#44](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/44) |
| Evidence | v1.0.0 validates rules only with the `published` values of CRE99; no `independent` values | 2026-10-09, decision 8, #44 |
| Interest-rate aggregation | Basel: formula with offsets or sum of absolute bucket values (`IRBucketOffset`); CRR: formula with offsets only | 2026-10-09, decision 9, #33 |
| Open treatments | Climatic conditions 18%; no unrated credit sub-class; one other-risks hedging set per identical primary risk driver; inflation as interest rate (`EUR-INFL`); optional reductions for sold options and sold protection not applied | 2026-10-09, decision 10, #33 |
| Cap and one-way agreements | Cap with C = NICA in both regimes; VM held on an unmargined set rejected; VM posted on an unmargined set kept in C under Basel, rejected under CRR | 2026-10-10, [#39](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/39) |
| Client clearing | Role N, CM or CLIENT; 5-day floor for CM in both regimes and for CLIENT under CRR only | 2026-10-10, #39 |
| MPOR combinations | Disputes double F + N − 1; large or illiquid sets take 20 + N − 1 | 2026-10-10, #39 |
| Margin-agreement structures | Several agreements in one netting set (`MIXED`) or one agreement over several (`SHARED`) are declared and rejected | 2026-10-09 / 2026-10-10, #33, #39 |

---

## 🗂️ First-release scope

What v1.0.0 calculates, in summary. The full
[support matrix](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#support-matrix)
says how each item is entered.

| Area | Supported |
| --- | --- |
| Method | Full SA-CCR under CRR (default) and Basel CRE52, per netting set |
| Asset classes | Interest rate (inflation as `EUR-INFL` and similar), FX, credit, equity, commodity (climatic conditions under CRR); other risks under CRR only |
| Instruments | Linear trades; European, American, Bermudan and Asian options; CDO tranches and nth-to-default; basis and volatility transactions |
| Complex trades | Transactions with several risk drivers and option combinations, entered as legs of one economic trade ([#38](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/38)) |
| Netting sets | Unmargined and margined; VM, NICA, threshold, MTA; MPOR floors, remargining, disputes, large or illiquid sets, client clearing role; the cap |
| Credit factors | Ratings `AAA`–`CCC` (Basel), credit quality steps `CQS1`–`CQS6` (CRR), quoted IG and SG indices |
| Run control | `REGULATORY` or `WHAT-IF` classification; statuses `VALID`, `INVALID`, `INCOMPLETE`, `NO TRADES` |

### 🚫 Out of scope, with the later milestones

"Not supported" means nothing is calculated: the case cannot be entered or,
where it can be declared, the netting set is rejected. The
[milestones](https://github.com/danielep71/VBA-SACCR-Toolkit/milestones) hold the
current schedule.

| Item | Treatment in v1.0.0 | Planned in |
| --- | --- | --- |
| Digital options | No digital instrument; option legs are an ordinary combination (neither the CRR payoff-sized collar nor the Basel cap of the effective notional is applied) | [#120](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/120), v1.4.0 |
| Simplified SA-CCR (CRR Art. 281) | Cannot be entered | [#107](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/107), v1.5.0 |
| Original exposure method (CRR Art. 282) | Cannot be entered | [#111](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/111), v1.6.0 |
| Exposures to central counterparties, default fund | Cannot be entered | [#112](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/112), v1.7.0 |
| Securities financing transactions | Cannot be entered | [#113](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/113), v1.8.0 |
| CVA | Cannot be entered | [#114](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/114), v1.9.0 |
| Risk-weighted assets | Cannot be entered | [#115](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/115), v1.10.0 |
| Several margin agreements in one netting set; one agreement over several netting sets | Declared `MIXED` or `SHARED`; netting set rejected | Not scheduled |
| Optional reductions for sold options and sold credit protection (CRR Art. 274(5), (7); CRE52.1 FAQ1–2) | Not applied: the trades are calculated as ordinary trades, which gives a higher EAD and is permitted | Not scheduled |
| Automated risk-driver mapping (CRR Art. 277(2)–(3)) and automatic decomposition of option combinations (Art. 274(6)) | The user enters legs | Not scheduled |
| Automated factor of an unlisted multi-name credit position (Art. 280c(5)(b)(ii)) | The user enters the resulting credit quality step or a quoted index | Not scheduled |

---

## 🔢 Regulatory or what-if

Every run is compared with the built-in regulatory parameter set
**`CRE52-CRR-2026-10-09`** (`CORE_Config.REF_SET_ID`), whose values were checked
against the CRR, `CRR-RTS` Article 5 and the CRE52.72 table on 2026-10-09
([#41](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/41)).

### What is compared

| Compared | Regulatory value |
| --- | --- |
| `Alpha` | 1.4 |
| `MultiplierFloor` | 0.05 |
| `BusinessDaysPerYear` | 250 |
| `MinMaturityBD`, `SDFloorBD` | 10 business days each |
| `MPORFloorBilateral`, `MPORFloorCleared`, `MPORFloorLarge` | 10, 5, 20 business days |
| `BasisFactor`, `VolatilityFactor` | 0.5, 5 |
| `IRCorrBucket12`, `IRCorrBucket23`, `IRCorrBucket13` | 0.7, 0.7, 0.3 |
| `LambdaThresholdIR`, `LambdaThresholdCO` | 0.001 (0.10%), 0.1 |
| Every row of the supervisory-factor table | The 26 Basel and CRR rows, with factor, correlation, volatility, commodity hedging set and regimes; a row missing, changed or added counts |
| Each netting set's alpha override | 1.4 |

When everything equals the set, the run is **`REGULATORY`**: the run summary on
Results C4 and the message box name the set, and the silent result line gives
`run_class=REGULATORY`. Any difference makes it **`WHAT-IF`**, and each
difference is a warning beginning "What-if:" on Checks.

### Conventions that do not change the class

| Parameter | Why it is not compared | What still applies |
| --- | --- | --- |
| `DaysPerYear` | A day-count convention, any value from 360 to 366. CRE99 Example 3 needs 360 to enter its printed 9 months as exactly 0.75 years | The default is 365 (decision 5) |
| `IRBucketOffset` | The bank's option under CRE52.57(5) | `FALSE` is valid only under Basel: a `CRR` netting set with interest-rate trades is then `INVALID` and its EAD withheld |

The reporting currency's FX rate must be 1, or the run stops; it is a condition
of the run, not a what-if.

### What the class means

`REGULATORY` says the calculation used the regulatory calibration. It does not
certify the portfolio, validate the inputs, make a withheld EAD available,
decide eligibility or legal enforceability, or amount to supervisory approval.
A `WHAT-IF` run was not calculated with the regulatory calibration; Checks
lists each difference, so the result can be read as a sensitivity.

---

## ✅ Validation boundary

Decision 8 (2026-10-09, #44): v1.0.0 validates rules only with values printed in
a registered source, and the only such values are the Basel worked examples of
CRE99, tests **T01–T14**. The project has one maintainer, who also wrote the code
under test, so there are no `independent` values. Because the published
examples are Basel examples, **every CRR rule is implemented but not
numerically validated** in v1.0.0, and the release says so. A later release
cross-checks the results against a second source
([#100](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/100)).

The [traceability table](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#traceability)
uses four statuses: **validated** (a published output of the rule passes in that
regime), **exercised** (no published output names the rule, but a published
value that passes depends on it), **not validated** (implemented; any cases are
illustrative) and **not implemented**.

| Status (Basel) | Rules |
| --- | --- |
| Validated | EAD and alpha (CRE52.1); unmargined RC (CRE52.10, T08); multiplier (CRE52.23, T05, T13); aggregate add-on (CRE52.25, T09, T12); supervisory duration and adjusted notional (CRE52.34, T01); option delta (CRE52.40, T02); MPOR with remargining (CRE52.50, T11); interest-rate formula with offsets (CRE52.57, T03) |
| Exercised | Margined RC (CRE52.18); PFE (CRE52.20); unmargined and margined maturity factor (CRE52.48–.49, .52); credit (CRE52.60–.64); commodity (CRE52.69–.70); the CRE52.72 factors used by the examples |
| Not validated | The cap (no published example makes it bind); sum of absolute bucket values; CDO delta; basis and volatility transactions; FX; equity; MPOR exceptions (disputes, large or illiquid) and the client-clearing floors |
| **CRR** | Every rule not validated, including the lambda shift, climatic conditions and other risks |

Illustrative cases never count toward validation. Engine behaviour that is not
a regulatory figure, such as a status, is tested too, but validates no rule.
The suites and their counts are on [Test Catalogue](Test-Catalogue) and
[Validation Approach](Validation-Approach).

---

## 👤 User responsibilities

K-SACCR applies the rules to the inputs it is given. These decisions and data
stay with the user:

| Responsibility | Where it matters | Reference |
| --- | --- | --- |
| Define netting sets as the legal agreements allow | One NettingSets row per netting set; there is no input for legal recognition | — |
| Enter collateral after haircuts, and only eligible collateral; exclude segregated collateral posted by the bank from NICA | VM and NICA columns | CRE52.11, .17; CRR Art. 276 |
| Enter a one-way CRR agreement as margined, with its threshold | `Margined = Y` | CRR Art. 272(7a), 275(2) |
| Declare structures the engine does not model | `MIXED` or `SHARED` | CRR Art. 274(4), 275(3); CRE52.74–.75 |
| Set the large-or-illiquid and disputes flags from the history the workbook cannot see (trade count in the previous quarter, disputes in the previous two quarters) | NettingSets flags; a warning above 5,000 trades with the flag N | CRE52.51; CRR Art. 285(3)–(4) |
| Check that a client-clearing arrangement is eligible | Client clearing role CM or CLIENT | CRE54; CRR Art. 279c(1) |
| Map each transaction to its risk categories, primary risk driver and direction | One leg per risk category, same Economic trade ID | CRR Art. 277; `CRR-RTS` Art. 1–4, 6 (not checked by K-SACCR) |
| Choose the FX notional leg | The foreign leg, or the larger leg in the reporting currency when both are foreign | CRE52.35; CRR Art. 279b(1)(b) |
| Map unrated or unlisted credit names | `CQS3`, `CQS5` where Art. 128 applies, or the mapped step | CRR Art. 280c(5) |
| Enter one notional and one maturity for amortising, leveraged, multi-exchange or resetting trades | Notional and dates as described in the support matrix | CRE52.37; CRR Art. 279b(2), 279c(2) |
| Enter a lambda for Basel options on negative or near-zero rates or prices | Lambda shift column (Basel); computed under CRR | CRE52.40 FAQ |
| Supply FX rates; keep the reporting currency's rate at 1 | FX table on Params | Decision 6 |
| Keep real portfolio data out of the repository | Fixtures and examples | [tests/README.md](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/tests/README.md) |

---

## 🔗 Related

- [SA-CCR Overview](SA-CCR-Overview) · [Regulatory Sources](Regulatory-Sources) · [Basel vs CRR](Basel-vs-CRR)
- [Replacement Cost and Collateral](Replacement-Cost-and-Collateral) · [Margining and MPOR](Margining-and-MPOR) · [Potential Future Exposure](Potential-Future-Exposure)
- [Worked Examples](Worked-Examples) · [Validation Approach](Validation-Approach) · [Open Items and Limitations](Open-Items-and-Limitations) · [Inputs](Inputs)
- Repository: [support matrix](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#support-matrix) · [parameters](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#parameters) · [traceability](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#traceability)
