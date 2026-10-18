# 🚧 Open Items and Limitations

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Release](https://img.shields.io/badge/Release-1.0.1-2ea44f?style=flat-square)
![Tag](https://img.shields.io/badge/Tag-v1.0.1-2ea44f?style=flat-square)
![Snapshot](https://img.shields.io/badge/Snapshot-2026--10--18-1f3a5f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [CHANGELOG](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/CHANGELOG.md), the [support matrix](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#support-matrix) and the linked issues govern; issue state can change after this snapshot, and where this page differs, the repository wins.

---

## 📍 Status at release 1.0.1 (`v1.0.1`, 2026-10-18)

- **Version 1.0.1 is released.** The annotated tag `v1.0.1` is on commit
  `31222d1`, and the
  [GitHub Release](https://github.com/danielep71/VBA-SACCR-Toolkit/releases/tag/v1.0.1)
  carries the production workbook `K-SACCR_1.0.1.xlsm`, the user manual
  `K-SACCR_User_Manual_1.0.1.pdf` and `SHA256SUMS.txt`. No calculation changed
  from 1.0.0 (2026-10-17, tag `v1.0.0`). Check the hash before
  unblocking the workbook
  ([INSTALLATION.md › Released workbook](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/INSTALLATION.md#released-workbook)).
- Development continues on the active release branch `release/1.0.2`
  (milestone *v1.0.2 - Clearing Coverage and CCP Completeness*);
  `release/1.0.1` and `release/1.0.0` are closed. Behaviour on the release
  branch can change until the next release; use the `v1.0.1` tag or its
  workbook for stable results.
- The engine implements EU CRR and Basel CRE52; only Basel rules covered by a
  published CRE99 output are **validated** (T01–T14). CRR is implemented and
  tested against illustrative values, not validated.

---

## 🧾 Release 1.0.1 certification — [#308](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/308)

| Item | Result at `31222d1` |
| --- | --- |
| Compile | **PASS** |
| Full regression | All eight suites **PASS**, each run on its own: 230 cases, 1,033 checks |
| Evidence validator | **PASS** with the candidate's own policy; no deviation |
| Release workbook source round trip | **PASS**: `K-SACCR_1.0.1.xlsm` holds exactly the source of the tag, 24 components, 0 differences, bound to the workbook |
| Development workbook source round trip | **PASS**: the certified development workbook holds exactly the source of the tag, 35 components, 0 differences, bound to the workbook |
| Published workbook | Downloaded from the release, hash checked, unblocked and used as a user would: Validate, Run, Clear, save and reopen, an evidence export, and a refused export after an edited output |

## 🧾 Release 1.0.0 certification — [#46](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/46)

| Item | Result at `87194e8` |
| --- | --- |
| Compile | **PASS** |
| Full regression | All eight suites **PASS**, each run on its own: 228 cases, 1,001 checks |
| Release workbook source round trip | **PASS**: `K-SACCR_1.0.0.xlsm` holds exactly the source of the tag, 24 components (7 standard + 17 document), 0 differences |
| Evidence validator | **Declared deviation**: against the evidence policy at the tag, the validator rejects the record (`EVIDENCE_INVALID`) only because that policy names `TEST_InputValidation`'s first case without the `input-` prefix the suite prints. The same record validates **PASS** against the policy as corrected in [#305](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/305), which ships in 1.0.1 |
| Supported-size measurements | **Done** ([#291](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/291)): 1,000 to 500,000 legs measured on the Windows 64-bit host, with an inflated UsedRange scenario; see [Getting Started › Portfolio size](Getting-Started#-portfolio-size) |

The tag messages and the release notes record these certifications. A fix to a
released version is published as a new patch release; a published release is
never changed.

---

## ⚠️ Product limitations

From the CHANGELOG's *Known limitations*, the README and the methodology's
support matrix:

### Validation and hosts

- Only Basel rules covered by a published CRE99 output are validated; **no
  CRR rule is validated** in this release. There are no `independent`
  expected values (#100).
- No automated check compiles VBA or runs Excel; Excel evidence is manual and
  covers one **64-bit Windows** host. 32-bit is best effort and untested;
  Excel for Mac and for the web are not supported.
- Portfolio size: 500,000 legs calculated in under two minutes on one host;
  the Trades dropdowns and validation cover rows 5 to 5,000 only, and an
  inflated used range slows every run
  ([portfolio size](Getting-Started#-portfolio-size)).

### Not calculated

| Item | Treatment | Planned |
| --- | --- | --- |
| Digital options | No digital instrument; option legs of one economic trade are an ordinary combination — neither the CRR payoff-sized collar nor the BCBS cap of the effective notional is applied | [#120](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/120) (v1.4.0) |
| Optional reductions for sold options and sold credit protection (CRR Art. 274(5), (7); CRE52.1 FAQ1–2) | Not applied, which gives a **higher** exposure | — |
| Several margin agreements in one netting set; one agreement over several netting sets | Declared as `MIXED` / `SHARED` and **rejected** | — |
| The 1904 date system | The run stops | — |
| Simplified SA-CCR, original exposure method, CCP default funds, SFTs, CVA, RWA | Cannot be entered | #107, #111–#115 (v1.5.0–v1.10.0) |

### Inputs that remain the user's responsibility

- Trade-level data, the mapping of risk drivers and of legs of
  multi-risk trades (`CRR-RTS` Articles 1–4 are applied by the user, not
  checked), and input completeness.
- Collateral eligibility and haircuts: VM and NICA are entered **after
  haircuts**, in reporting currency.
- FX rates: user-supplied; K-SACCR sources no market data (the template's
  rates are illustrative).
- **One leg per FX trade**: the notional is the leg you enter; choosing it
  when both legs are foreign is yours.
- **FX options use a fixed quote order** (EUR, GBP, AUD, NZD, USD, CAD, CHF,
  JPY; others alphabetically), which may differ from local market practice.
- Variable notionals and resetting trades: one notional and one maturity per
  row; averages, leverage and reset dates are entered by the user.
- Unrated single names under CRR: enter `CQS3`, or `CQS5` where Art. 128
  applies, or the mapped step.
- Client-clearing eligibility, the large-or-illiquid flag and legal netting.

### Workbook behaviour to keep in mind

- `INVALID` and `INCOMPLETE` netting sets have **no EAD**; the totals cover
  each regime's `VALID` sets only and are never added across regimes.
- The synchronizer changes code only; a template change needs a rebuild.
- A comparison with a bank's figures is not independent validation.

---

## 🗓️ Later milestones

Milestone assignment is planning, not delivery. The
[milestones](https://github.com/danielep71/VBA-SACCR-Toolkit/milestones)
hold the current scope; issues below were open on 2026-10-18.

| Milestone | Scope | Issues |
| --- | --- | --- |
| **v1.0.2** | Clearing coverage and CCP completeness | [#358](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/358) coverage matrix and regulatory contract · [#359](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/359) listed futures and options across client-clearing roles · [#360](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/360) settlement and reset inputs · [#112](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/112) CCP exposures and default funds · [#361](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/361) reconciliation evidence and published perimeter |
| **v1.1.0** | CSV import and staging for Trades and NettingSets | [#206](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/206) CSV contracts and templates · [#207](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/207) deterministic CSV parsing · [#208](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/208) staging worksheets · [#209](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/209) validation linked to Checks · [#210](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/210) corrections and repeatable Validate/Commit · [#211](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/211) atomic commit with rollback · [#212](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/212) regressions, evidence and docs |
| **v1.2.0** | Excel Ribbon interface | [#213](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/213) RibbonX tab contract · [#214](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/214) RibbonX XML in the build · [#215](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/215) callbacks · [#216](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/216) command availability · [#217](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/217) remove the sheet buttons after parity · [#218](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/218) certification |
| **v1.3.0** | Diagnostics and independent validation | [#220](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/220) engine separated from Excel I/O · [#81](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/81) stable Checks codes · [#100](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/100) independent second-source cross-check · [#165](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/165) randomised FormulaTest inputs · [#259](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/259) formatted run report (XLSX or PDF) next to the CSV evidence |
| **v1.4.0** | Advanced products and FX provenance | [#120](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/120) digital options · [#157](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/157) FX quote import with provenance |
| **v1.5.0** | Simplified SA-CCR | [#107](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/107) |
| **v1.6.0** | Original exposure method | [#111](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/111) |
| **v1.8.0** | Securities financing transactions | [#113](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/113) |
| **v1.9.0** | Regulatory CVA risk | [#114](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/114) |
| **v1.10.0** | Risk-weighted assets and capital | [#115](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/115) |

---

## 🔗 Related

- [Validation Approach](Validation-Approach) — what is and is not validated
- [Test Catalogue](Test-Catalogue) — T01–T28 and the suites
- [Basel vs CRR](Basel-vs-CRR) · [Regulatory Basis](Regulatory-Basis)
- [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Home](Home)
