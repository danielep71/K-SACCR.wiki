# 🗺️ Python Engine Roadmap

<p align="center">

![Section](https://img.shields.io/badge/Section-Python_Interface-3776ab?style=flat-square&logo=python&logoColor=white)
![Milestone](https://img.shields.io/badge/Milestone-v2.0.0-6f42c1?style=flat-square)
![Window](https://img.shields.io/badge/Plan-2027--01--04_to_2027--03--31-d97706?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [v2.0.0 milestone](https://github.com/danielep71/K-SACCR/milestone/15) and its
> issues govern; dates are planning targets, not commitments or evidence.

**v2.0.0, *Python Desktop Application and Standalone Python Engine*** adds a
Python SA-CCR engine beside the VBA engine, and a Windows desktop application
that can run either engine.

- **Planned window:** 2027-01-04 to 2027-03-31.
- **Deadline:** 2027-03-31.
- **Packaging and final evidence:** 2027-03-15 to 2027-03-28 are reserved for packaging, documentation, final Excel/Python evidence and corrections.

---

## 🧮 Standalone Python engine (#450 to #459)

| Issue | Workstream |
| --- | --- |
| [#450](https://github.com/danielep71/K-SACCR/issues/450) | Scope and versioned calculation contracts; the frozen VBA baseline and the coverage matrix |
| [#451](https://github.com/danielep71/K-SACCR/issues/451) | An installable Python package with a pure calculation API |
| [#452](https://github.com/danielep71/K-SACCR/issues/452) | Input validation, parameter provenance and stable diagnostics |
| [#453](https://github.com/danielep71/K-SACCR/issues/453) | Trade-level calculations for Basel and CRR |
| [#454](https://github.com/danielep71/K-SACCR/issues/454) | Aggregation, collateral, margining and netting-set EAD |
| [#455](https://github.com/danielep71/K-SACCR/issues/455) | An offline CSV batch interface and reproducible run evidence |
| [#456](https://github.com/danielep71/K-SACCR/issues/456) | Independent reference and boundary tests |
| [#457](https://github.com/danielep71/K-SACCR/issues/457) | Reconciliation of VBA and Python intermediates, statuses and EAD against the frozen baseline |
| [#458](https://github.com/danielep71/K-SACCR/issues/458) | CI gates and reproducible performance benchmarks |
| [#459](https://github.com/danielep71/K-SACCR/issues/459) | Documentation, packaging and release evidence |

**Principles.**

- **No Excel.** The engine runs without Excel, COM, VBA execution or workbook-calculated values, and offline.
- **Shared specifications.** It shares the versioned specifications, input contracts, parameters and synthetic fixtures with VBA. Its calculation code stays separate.
- **Traceability.** It exposes the trade, bucket, hedging-set, asset-class and netting-set intermediates.
- **Agreement is not validation.** Agreement between the engines is not independent regulatory validation. Published references, independently derived expectations and cross-engine reconciliation are kept apart in the evidence.

## 🖥️ Desktop application (#694 to #700)

| Issue | Workstream |
| --- | --- |
| [#694](https://github.com/danielep71/K-SACCR/issues/694) | Architecture and a versioned engine adapter; the [desktop preview](Desktop-Preview) is its design input |
| [#695](https://github.com/danielep71/K-SACCR/issues/695) | Windows shell, navigation and visual design system |
| [#696](https://github.com/danielep71/K-SACCR/issues/696) | An isolated Excel/VBA engine adapter for hidden workbook execution |
| [#697](https://github.com/danielep71/K-SACCR/issues/697) | Guided counterparty, netting-set and trade input screens |
| [#698](https://github.com/danielep71/K-SACCR/issues/698) | Calculation workflow, EAD dashboard and traceable results |
| [#699](https://github.com/danielep71/K-SACCR/issues/699) | A Windows executable and its install lifecycle |
| [#700](https://github.com/danielep71/K-SACCR/issues/700) | The Python engine adapter and desktop/VBA/Python parity acceptance |

Related issues of the milestone:

| Issue | Status | What it covers |
| --- | --- | --- |
| [#861](https://github.com/danielep71/K-SACCR/issues/861) | Done | Opening the preview from the Ribbon |
| [#871](https://github.com/danielep71/K-SACCR/issues/871) | Done | The Settings pages |
| [#875](https://github.com/danielep71/K-SACCR/issues/875) | In review | The currency list |
| [#865](https://github.com/danielep71/K-SACCR/issues/865) | Open | Storing the application's portfolios in SQLite with enforced foreign keys |

## 🏁 Exit criteria (summary)

- **Baseline and scope.** The frozen VBA baseline, the scope, the coverage matrix, the contracts and the regulatory source versions are recorded.
- **Package.** It installs and runs without Excel on the documented hosts.
- **Interfaces.** The API and the CSV command line work offline and give machine-readable outputs and diagnostics.
- **Tests.** Both regimes pass published or independently derived reference cases, plus negative and boundary tests.
- **Reconciliation.** VBA and Python are reconciled on intermediates, statuses and EAD. Every discrepancy is explained against documented rules and tolerances.
- **VBA unchanged.** The existing VBA behaviour and public interfaces stay supported and regression-tested.

## 🚫 Not in scope

- **Other methods.** Simplified SA-CCR and the Original Exposure Method.
- **Other risks.** SFT exposures, CVA, RWA, and CCP default-fund capital.
- **Hosted services.** A web portal or a hosted API.
- **Excel at run time.** Runtime integration of Excel into the Python engine.
- **Online data.** Mandatory online services or live market data.
- **Retiring VBA.** Retiring the VBA engine or breaking its public interfaces.
