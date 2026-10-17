# 🚧 Open Items and Limitations

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Status](https://img.shields.io/badge/Status-pre--release_1.0.0-6e7781?style=flat-square)
![Released](https://img.shields.io/badge/Released-none-d73a49?style=flat-square)
![Snapshot](https://img.shields.io/badge/Snapshot-2026--10--16-1f3a5f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [CHANGELOG](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/CHANGELOG.md), the [support matrix](https://github.com/danielep71/VBA-SACCR-Toolkit/blob/main/docs/methodology/README.md#support-matrix) and the linked issues govern; issue state can change after this snapshot, and where this page differs, the repository wins.

---

## 📍 Status as of 2026-10-16 (main `0a6138c`)

- **Nothing has been released.** There is no tag and no published workbook.
  Everything is listed under *Unreleased* in the CHANGELOG, as the first
  release, planned as `1.0.0` from `release/1.0.0`.
- `main` and `release/1.0.0` are at `0a6138c` (merge of #266). Integration
  into `main` is not a release.
- The engine implements EU CRR and Basel CRE52; only Basel rules covered by a
  published CRE99 output are **validated** (T01–T14). CRR is implemented and
  tested against illustrative values, not validated.
- The latest recorded Excel run, `Test_RunAll` 8/8 PASS, was made by the
  owner on 2026-10-16 on the source of #254 at `357a693`: development
  evidence, not release certification.
- Of the v1.0.0 milestone, only
  [#46](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/46) is open.
  Reconciliation and evidence export
  ([#45](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/45)), the
  stale-results fingerprint over relocated Params (#152) and the synchronizer
  fixes (#159, #160) are **closed**.

---

## 🧾 Remaining v1.0.0 work — #46 *Certify and package the first usable Excel release*

| Item | What it needs |
| --- | --- |
| Final package and source parity | Build the workbook from the final accepted candidate with the current manifest (24 production components: 7 standard + 17 document; 34 development: 17 + 17); keep clean-build logs, normalized export comparisons and exact source, template and workbook hashes |
| Full lifecycle run | Fresh open, import, compile, run, validate, clear, save and reopen, plus the UI and export checks — manual **Export evidence** and `ExportEvidence_Silent`, including its refusal paths and unchanged-run reproducibility — on the owner's Windows Excel 64-bit host |
| Full regression evidence | All eight suites' complete logs, counts, outcomes and restoration, bound to the candidate by the evidence record and validator; exact host build, bitness and references |
| ~~Supported-size measurements~~ | **Done** ([#291](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/291)): 1,000 to 500,000 legs measured on the Windows 64-bit host, with an inflated UsedRange scenario; see [Getting Started › Portfolio size](Getting-Started#-portfolio-size) |
| **Release report** | A one-off formatted report (XLSX or PDF) of the release: candidate commit, host, hashes, `Test_RunAll` and per-suite results, the demonstration run, the size measurements, the limitations, and where the logs are kept. It summarises the evidence; it does not replace it |
| Documentation and publication | Final documentation, then tag and publish **only after the owner's authorisation** |

Until then, behaviour on the release branch can still change.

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
hold the current scope; issues below were open on 2026-10-16.

| Milestone | Scope | Issues |
| --- | --- | --- |
| **v1.1.0** | CSV import and staging for Trades and NettingSets | [#206](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/206) CSV contracts and templates · [#207](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/207) deterministic CSV parsing · [#208](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/208) staging worksheets · [#209](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/209) validation linked to Checks · [#210](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/210) corrections and repeatable Validate/Commit · [#211](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/211) atomic commit with rollback · [#212](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/212) regressions, evidence and docs |
| **v1.2.0** | Excel Ribbon interface | [#213](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/213) RibbonX tab contract · [#214](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/214) RibbonX XML in the build · [#215](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/215) callbacks · [#216](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/216) command availability · [#217](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/217) remove the sheet buttons after parity · [#218](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/218) certification |
| **v1.3.0** | Diagnostics and independent validation | [#220](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/220) engine separated from Excel I/O · [#81](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/81) stable Checks codes · [#100](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/100) independent second-source cross-check · [#165](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/165) randomised FormulaTest inputs · [#259](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/259) formatted run report (XLSX or PDF) next to the CSV evidence |
| **v1.4.0** | Advanced products and FX provenance | [#120](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/120) digital options · [#157](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/157) FX quote import with provenance |
| **v1.5.0** | Simplified SA-CCR | [#107](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/107) |
| **v1.6.0** | Original exposure method | [#111](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/111) |
| **v1.7.0** | CCP exposures and default funds | [#112](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/112) |
| **v1.8.0** | Securities financing transactions | [#113](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/113) |
| **v1.9.0** | Regulatory CVA risk | [#114](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/114) |
| **v1.10.0** | Risk-weighted assets and capital | [#115](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/115) |

The workbook-exported run report (#259) is a separate feature from the
one-off release report of #46.

---

## 🔗 Related

- [Validation Approach](Validation-Approach) — what is and is not validated
- [Test Catalogue](Test-Catalogue) — T01–T28 and the suites
- [Basel vs CRR](Basel-vs-CRR) · [Regulatory Basis](Regulatory-Basis)
- [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Home](Home)
