# 🚧 Open Items and Limitations

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Release](https://img.shields.io/badge/Release-1.2.0-2ea44f?style=flat-square)
![Tag](https://img.shields.io/badge/Tag-v1.2.0-2ea44f?style=flat-square)
![Snapshot](https://img.shields.io/badge/Snapshot-2026--11--07-1f3a5f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [CHANGELOG](https://github.com/danielep71/K-SACCR/blob/main/CHANGELOG.md), the [support matrix](https://github.com/danielep71/K-SACCR/blob/main/docs/methodology/README.md#support-matrix) and the linked issues govern; issue state can change after this snapshot, and where this page differs, the repository wins.

---

## 📍 Status at release 1.2.0 (`v1.2.0`, 2026-11-07)

- **Version 1.2.0 is released.** The annotated tag `v1.2.0` is on commit
  `45909ab`, the certified candidate, and the
  [GitHub Release](https://github.com/danielep71/K-SACCR/releases/tag/v1.2.0)
  carries the production workbook `K-SACCR_1.2.0.xlsm` (SHA-256
  `79d8e0c9293ecd672980bf9f4b0c019b385353c1a1e1acd9a7d3ec0c8cb3c991`), the
  user manual `K-SACCR_User_Manual_1.2.0.pdf` (SHA-256
  `5735b1676c267a55cea9182a38e528591f82fdbf07c544020214567412c4daf6`) and
  `SHA256SUMS.txt`. Check the hash before unblocking the workbook
  ([INSTALLATION.md › Released workbook](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md#released-workbook)).
- **What 1.2.0 adds** (Excel Ribbon interface): the workbook's own
  **K-SACCR** tab, with its contract
  ([#213](https://github.com/danielep71/K-SACCR/issues/213)), its embedding in
  the template ([#214](https://github.com/danielep71/K-SACCR/issues/214)) and
  its callbacks ([#215](https://github.com/danielep71/K-SACCR/issues/215)):
  six groups, Calculation, CSV import, Evidence, Parameters, Status and
  Navigate, keytips **Alt, K, S**; enabled states and three Status labels
  kept current, also after a VBA reset, through one Windows API declaration,
  `RtlMoveMemory` of `kernel32`, and a hidden name `ksRibbonPointer` removed
  before every save ([#216](https://github.com/danielep71/K-SACCR/issues/216));
  a **Go to** menu for every sheet, whose button opens Home
  ([#329](https://github.com/danielep71/K-SACCR/issues/329)); the 12
  calculation and export buttons removed from the sheets, the 8 staging
  buttons kept ([#217](https://github.com/danielep71/K-SACCR/issues/217));
  the **Home** sheet, on which the workbook opens and whose links work with
  macros disabled, with README moved to the last tab, 19 worksheets in all
  ([#330](https://github.com/danielep71/K-SACCR/issues/330)); **Restore
  parameters**, which writes the regulatory parameter set
  `CRE52-CRR-2026-10-09` back to Params after a confirmation
  ([#357](https://github.com/danielep71/K-SACCR/issues/357)); and a completed
  run that opens Results, while **Validate inputs** opens Checks
  ([#589](https://github.com/danielep71/K-SACCR/issues/589)). The integration
  and release evidence are recorded in
  [#218](https://github.com/danielep71/K-SACCR/issues/218).
- **Two input-contract corrections**, kept apart from the Ribbon: the
  NettingSets clearing-role header now reads `Client clearing role (N / CM /
  CLIENT / CCP; MULTI rejected)`, which changes the input fingerprint (the
  demonstration portfolio gives `inputs=119D94E2`)
  ([#560](https://github.com/danielep71/K-SACCR/issues/560)); and a zero
  notional is accepted on every path, a negative one still rejected
  ([#561](https://github.com/danielep71/K-SACCR/issues/561)). The methodology
  now describes an unlisted multi-name credit position as not supported
  ([#580](https://github.com/danielep71/K-SACCR/issues/580)). The SA-CCR
  calculation is unchanged: a portfolio entered as in 1.1.0 gives the same
  EAD (see
  [Getting Started › Moving inputs from 1.1.0](Getting-Started#-moving-inputs-from-110)).
- Development continues on the
  [active release branch](https://github.com/danielep71/K-SACCR/blob/main/docs/GOVERNANCE.md#branches);
  `release/1.1.0` is closed and takes no new work, and `release/1.0.0`,
  `release/1.0.1` and `release/1.0.2` are deleted; their tags and release
  assets keep the published history. Behaviour on the release branch can
  change until the next release; use the `v1.2.0` tag or its workbook for
  stable results.
- The engine implements EU CRR and Basel CRE52; only Basel rules covered by a
  published CRE99 output are **validated** (T01–T14). CRR rules, and the
  client-clearing, CCP and settled-to-market rules of both regimes, are
  implemented and tested against illustrative values, not validated. After
  1.2.0, on the active release branch, the CRR rules a real bank portfolio
  exercises are validated by a production reconciliation ([#667](https://github.com/danielep71/K-SACCR/issues/667)),
  and those that the outputs of six synthetic cases name by an independent
  implementation, the R package SACCR ([#100](https://github.com/danielep71/K-SACCR/issues/100)).

---

## 🧾 Release 1.2.0 certification — [#218](https://github.com/danielep71/K-SACCR/issues/218)

| Item | Result at `45909ab` |
| --- | --- |
| Host | Excel Version 16.0.20430.20180 (build 20430), 64-bit, Windows 11 Enterprise (build 26200) x64 |
| Method | One command, `tools/Certify-SACCR.ps1`, then the Ribbon walk-through of RELEASING.md by hand |
| Compile | **PASS** |
| Full regression | The harness and the nine suites **PASS**, each run on its own, then `Test_RunAll`: 10/10, 460 cases, 1,921 checks, 0 failures |
| Evidence validator | **PASS** |
| Workbook protection | The 14 protection checks on a production build, run by `tools/Check-SACCR-Protection.ps1`, now including the opening on Home and the Home links with macros disabled: 14/14 **PASS** |
| Ribbon walk-through | 9/9 |
| Production workbook source round trip | **PASS**: the production workbook holds exactly the source of the tag, 31 components, `binding=VERIFIED` |
| Development workbook source round trip | **PASS**: the certified development workbook holds exactly the source of the tag, 44 components, `binding=VERIFIED` |
| Deviation | None |

## 🧾 Release 1.1.0 certification — [#212](https://github.com/danielep71/K-SACCR/issues/212)

| Item | Result at `9cc3898` |
| --- | --- |
| Host | Excel Version 16.0.20430.20180 (build 20430), 64-bit, Windows 11 Enterprise (build 26200) x64 |
| Method | One command, `tools/Certify-SACCR.ps1` ([#535](https://github.com/danielep71/K-SACCR/issues/535)) |
| Compile | **PASS** |
| Full regression | The harness and the nine suites **PASS**, each run on its own, then `Test_RunAll`: 10/10, 453 cases, 1,855 checks |
| Evidence validator | **PASS** |
| Workbook protection | The 14 manual protection checks on a production build, run by `tools/Check-SACCR-Protection.ps1`: 14/14 **PASS** |
| Release workbook source round trip | **PASS**: `K-SACCR_1.1.0.xlsm` (production) holds exactly the source of the tag, 29 components, 0 differences, `binding=VERIFIED` |
| Development workbook source round trip | **PASS**: the certified development workbook holds exactly the source of the tag, 42 components, 0 differences, `binding=VERIFIED` |
| Deviation | The certification of an earlier candidate, `a8787c9`, failed: in `Test_RunAll`, `TEST_MainState` had two runs refused on one unfinished recalculation reading; that bundle is kept in the evidence. [#571](https://github.com/danielep71/K-SACCR/issues/571) retries the recalculation up to three times; the released candidate includes it and passed every gate |

## 🧾 Release 1.0.2 certification

| Item | Result at `cfb88e5` |
| --- | --- |
| Host | Excel for Microsoft 365, Version 2608 (Build 16.0.20326.20072), 64-bit, Windows 11 Enterprise 25H2 x64 |
| Compile | **PASS** |
| Full regression | All eight suites **PASS**, each run on its own: 288 cases, 1,283 checks |
| Evidence validator | **PASS** |
| Release workbook source round trip | **PASS**: `K-SACCR_1.0.2.xlsm` (production) holds exactly the source of the tag, 24 components, 0 differences, `binding=VERIFIED` |
| Development workbook source round trip | **PASS**: the certified development workbook holds exactly the source of the tag, 35 components, 0 differences, `binding=VERIFIED` |
| Deviation | A first attempt failed `TEST_MainState` on a recalculation interrupted in the Excel session; it is kept in the evidence. A second attempt on a fresh workbook from the template passed every suite; no code changed between the attempts |

## 🧾 Release 1.0.1 certification — [#308](https://github.com/danielep71/K-SACCR/issues/308)

| Item | Result at `31222d1` |
| --- | --- |
| Compile | **PASS** |
| Full regression | All eight suites **PASS**, each run on its own: 230 cases, 1,033 checks |
| Evidence validator | **PASS** with the candidate's own policy; no deviation |
| Release workbook source round trip | **PASS**: `K-SACCR_1.0.1.xlsm` holds exactly the source of the tag, 24 components, 0 differences, bound to the workbook |
| Development workbook source round trip | **PASS**: the certified development workbook holds exactly the source of the tag, 35 components, 0 differences, bound to the workbook |
| Published workbook | Downloaded from the release, hash checked, unblocked and used as a user would: Validate, Run, Clear, save and reopen, an evidence export, and a refused export after an edited output |

## 🧾 Release 1.0.0 certification — [#46](https://github.com/danielep71/K-SACCR/issues/46)

| Item | Result at `87194e8` |
| --- | --- |
| Compile | **PASS** |
| Full regression | All eight suites **PASS**, each run on its own: 228 cases, 1,001 checks |
| Release workbook source round trip | **PASS**: `K-SACCR_1.0.0.xlsm` holds exactly the source of the tag, 24 components (7 standard + 17 document), 0 differences |
| Evidence validator | **Declared deviation**: against the evidence policy at the tag, the validator rejects the record (`EVIDENCE_INVALID`) only because that policy names `TEST_InputValidation`'s first case without the `input-` prefix the suite prints. The same record validates **PASS** against the policy as corrected in [#305](https://github.com/danielep71/K-SACCR/issues/305), which ships in 1.0.1 |
| Supported-size measurements | **Done** ([#291](https://github.com/danielep71/K-SACCR/issues/291)): 1,000 to 500,000 legs measured on the Windows 64-bit host, with an inflated UsedRange scenario; see [Getting Started › Portfolio size](Getting-Started#-portfolio-size) |

The tag messages and the release notes record these certifications. A fix to a
released version is published as a new patch release; a published release is
never changed.

---

## ⚠️ Product limitations

From the CHANGELOG's *Known limitations*, the README and the methodology's
support matrix:

### Validation and hosts

- Only Basel rules covered by a published CRE99 output are validated; **no
  CRR rule is validated** in this release, and no client-clearing, CCP or
  settled-to-market rule in either regime: their values are `illustrative`,
  from the derivations in `tests/derivations/`. There are no `independent`
  expected values in this release; they can come only from an external
  implementation registered as a source. After 1.2.0 the R package SACCR is
  registered as `IMPL-R-SACCR`, with six `independent` CRR cases (#100).
- No automated check in CI compiles VBA or runs Excel. Excel evidence is
  recorded on one **64-bit Windows** host, by one command run by a person at
  that host (`tools/Certify-SACCR.ps1`) or by the manual procedure. 32-bit is
  best effort and untested; Excel for Mac and for the web are not supported.
- Portfolio size: 500,000 legs calculated in under two minutes on one host;
  the dropdowns and validation cover Trades rows 5 to 5,000 and NettingSets
  rows 7 to 206 only, and an inflated used range slows every run
  ([portfolio size](Getting-Started#-portfolio-size)).

### Not calculated

| Item | Treatment | Planned |
| --- | --- | --- |
| Digital options | No digital instrument; option legs of one economic trade are an ordinary combination — neither the CRR payoff-sized collar nor the BCBS cap of the effective notional is applied | [#120](https://github.com/danielep71/K-SACCR/issues/120) (v1.4.0) |
| Optional reductions for sold options and sold credit protection (CRR Art. 274(5), (7); CRE52.1 FAQ1–2) | Not applied, which gives an exposure **not lower** than with them (equal where they would not bind) | — |
| Several margin agreements in one netting set; one agreement over several netting sets | Declared as `MIXED` / `SHARED` and **rejected** | — |
| Settled-to-market trades in a margined netting set | The netting set is **rejected** (`INVALID: STM requires unmargined treatment; …`): an all-`STM` set is misclassified, a mixed set needs the CRE52.74 treatment, not implemented | — |
| Multi-level client structures | Declared with role `MULTI` and **rejected**; entered as `CM` or `CLIENT`, they cannot be detected | — |
| Risk weights of CCP trade exposures | **Stated** on Checks (2% for a QCCP; the standardised weight, to be determined outside K-SACCR, for a non-qualifying CCP), not applied | — |
| Default-fund contributions to a CCP, their own funds requirements and the cap of CRR Art. 303(2) / CRE54.40 | Cannot be entered | Outside K-SACCR |
| Simplified SA-CCR, original exposure method | Cannot be entered | [#107](https://github.com/danielep71/K-SACCR/issues/107) (v1.5.0), [#111](https://github.com/danielep71/K-SACCR/issues/111) (v1.6.0) |
| SFTs, CVA, RWA | Cannot be entered | Outside K-SACCR |
| The 1904 date system | The run stops | — |

### CSV import and protection

- **A commit replaces whole sheets.** **Commit import** replaces
  NettingSets, Trades or both with the staged rows of a `VALID` validation:
  there is no merge and no update by key, so a partial file removes every row
  it does not hold. An input sheet whose staging sheet holds no rows is left
  as it is. Rows with findings are never committed, a commit calculates
  nothing, and **Undo** cannot take it back.
- Only NettingSets and Trades are imported, from files of contract version
  1, unchanged in 1.2.0. Params, the bank figures and the reconciliation settings are entered on
  their sheets, and the workbook writes blank templates, not CSV files of the
  inputs it holds. Other CSV dialects, such as Excel's own CSV save with
  commas between fields, decimal commas or local dates, are rejected.
- An import holds at most 10,000 netting sets and 100,000 legs, in files of
  at most 128 MiB. Loading, validating and committing files at these limits
  has not been timed.
- Staged rows cannot be deleted on the protected staging sheets; a staging
  sheet is emptied by importing a header-only file. **Validate staging**
  leaves some rules to the calculation's own validation at the next run, so
  a committed portfolio can still have `INVALID` netting sets and excluded
  trades.
- The protection has no password and prevents accidental edits only. On a
  protected sheet, rows and columns cannot be deleted, and columns cannot be
  inserted, resized or formatted; filtering works only on Trades and
  Basel_vs_CRR, through their existing AutoFilter. A locked value, such as a
  reference parameter on Params, is changed only by a deliberate maintenance
  unlock; from 1.2.0 **Restore parameters** puts the regulatory set back
  without one.

### Ribbon and Restore parameters (from 1.2.0)

- The K-SACCR tab is shown only while the K-SACCR workbook is active, and
  needs macros enabled for every command, label, enabled state and **Go to**
  entry; with macros disabled, the Home links and the sheet tabs reach every
  sheet.
- The Results label follows Results C5, which checks the inputs only: it
  never shows `EDITED`, and **Export evidence** can be enabled for an export
  that will refuse. The enabled states are an aid; every command checks its
  own conditions.
- After a VBA error the tab may stop updating its labels and states until the
  workbook is reopened; its commands still work. The recovery uses one
  Windows function, `RtlMoveMemory`; nothing is installed.
- **Restore parameters** puts back the whole regulatory set at once, not a
  single value, and refuses while a factor row stands below the factor table.
  It leaves the alpha overrides, so a run with one stays `WHAT-IF`.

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
- Variable notionals: one notional and one maturity per row; averages and
  leverage are entered by the user. Settled-to-market trades are declared
  with `STM` and their next reset date; whether a contract qualifies is the
  user's (daily variation margin alone is not `STM`), and no exchange
  calendar is derived.
- Unrated single names under CRR: enter `CQS3`, or `CQS5` where Art. 128
  applies, or the mapped step.
- **Unlisted multi-name credit positions** (baskets that are not an index
  listed on a recognised exchange) are not supported and cannot be detected
  (#580): relabelling one as an index or a credit quality step gives a wrong
  add-on in a run still classified `REGULATORY`. A factor-table row with the
  notional-weighted factor and a correlation of 80%, added after a
  maintenance unlock, gives a `WHAT-IF` run.
- Client-clearing eligibility, the large-or-illiquid flag and legal netting.
- For a CCP: the role `CCP`, its QCCP status and whether it retains VM without
  protecting the collateral are the user's declarations. Client trades the
  clearing member need not reimburse on the CCP's default are not entered. A
  CCP entered with role `N` is calculated as bilateral and cannot be
  detected.

### Conservative choices

- One *large or illiquid* flag covers more than 5,000 trades and illiquid
  collateral, so it also sets 20 days where the trade-count floor does not
  apply, for example for a `CCP` netting set or a clearing member's eligible
  client netting set.
- Under BCBS a client facing its clearing member keeps the 10-day floor, a
  conservative interpretation of the Basel text.
- After margin disputes the engine doubles F + N − 1 in both regimes (see
  [Margining and MPOR](Margining-and-MPOR)).

### Workbook behaviour to keep in mind

- `INVALID` and `INCOMPLETE` netting sets have **no EAD** (their rows are
  highlighted in light red); the totals cover each regime's
  `VALID` sets only and are never added across regimes. CCP trade exposures
  stay in their regime's total; Checks gives their share.
- A workbook built from a 1.0.2 or earlier template has no staging sheets,
  no Origin column on Checks and no protection; one built from the 1.1.0
  template has no Home sheet, no Ribbon tab and the earlier clearing-role
  header, at which a run with the VBA of 1.2.0 stops. Rebuild it from the
  1.2.0 template ([moving inputs from 1.1.0](Getting-Started#-moving-inputs-from-110)).
- After **Validate staging**, Checks shows the staging findings, not the
  run's checks, and the evidence export refuses until the next **Run
  SA-CCR**. After **Commit import** or **Restore parameters**, Results reads
  `OUT OF DATE` until the next run.
- The synchronizer changes code only; a template change needs a rebuild.
- A comparison with a bank's figures is not independent validation. A
  production reconciliation, in which every difference is traced and explained,
  validates the rules its portfolio exercises (after 1.2.0, [#667](https://github.com/danielep71/K-SACCR/issues/667)).
  So does a registered external implementation for the rules its outputs name
  (after 1.2.0, the R package SACCR, #100).

---

## 🗓️ Later milestones

Milestone assignment is planning, not delivery. The
[milestones](https://github.com/danielep71/K-SACCR/milestones)
hold the current scope; the table follows the README roadmap at `v1.2.0`.
The v1.2.0 milestone, Excel Ribbon interface
([#213](https://github.com/danielep71/K-SACCR/issues/213)–[#218](https://github.com/danielep71/K-SACCR/issues/218),
[#329](https://github.com/danielep71/K-SACCR/issues/329),
[#330](https://github.com/danielep71/K-SACCR/issues/330),
[#357](https://github.com/danielep71/K-SACCR/issues/357)), was delivered with
this release; the next is v1.3.0. K-SACCR's milestones stay with the
derivatives exposure value and the workbook that produces it. Securities
financing transactions, risk-weighted assets and capital, default-fund
contributions to CCPs and CVA risk are outside K-SACCR and on no milestone of
its roadmap.

| Milestone | Scope | Issues |
| --- | --- | --- |
| **v1.3.0** | Diagnostics and independent validation | [#81](https://github.com/danielep71/K-SACCR/issues/81) stable Checks codes · [#100](https://github.com/danielep71/K-SACCR/issues/100), [#352](https://github.com/danielep71/K-SACCR/issues/352) independent second-source cross-check · [#165](https://github.com/danielep71/K-SACCR/issues/165) randomised FormulaTest inputs · [#259](https://github.com/danielep71/K-SACCR/issues/259) formatted run report (XLSX or PDF) next to the CSV evidence · [#674](https://github.com/danielep71/K-SACCR/issues/674) counterparty sector · [#675](https://github.com/danielep71/K-SACCR/issues/675) Dashboard sheet · [#686](https://github.com/danielep71/K-SACCR/issues/686) user manual |
| **v1.3.5** | COREP C 34 templates | [#666](https://github.com/danielep71/K-SACCR/issues/666) |
| **v1.4.0** | Advanced products and FX provenance | [#120](https://github.com/danielep71/K-SACCR/issues/120) digital options · [#157](https://github.com/danielep71/K-SACCR/issues/157) FX quote import with provenance · [#220](https://github.com/danielep71/K-SACCR/issues/220) engine separated from Excel I/O · [#328](https://github.com/danielep71/K-SACCR/issues/328) TARGET holiday calendar |
| **v1.5.0** | Simplified SA-CCR | [#107](https://github.com/danielep71/K-SACCR/issues/107) |
| **v1.6.0** | Original exposure method | [#111](https://github.com/danielep71/K-SACCR/issues/111) |
| **v1.7.0** | Standalone Python engine: the full SA-CCR without Excel, with its own reference tests, and a reconciliation of its intermediates and EAD with the workbook's | [#450](https://github.com/danielep71/K-SACCR/issues/450) to [#459](https://github.com/danielep71/K-SACCR/issues/459) |

---

## 🔗 Related

- [Validation Approach](Validation-Approach) — what is and is not validated
- [Test Catalogue](Test-Catalogue) — T01–T28 and the suites
- [Basel vs CRR](Basel-vs-CRR) · [Regulatory Basis](Regulatory-Basis)
- [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Home](Home)
