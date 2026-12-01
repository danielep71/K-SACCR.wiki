# 🐍 Python Interface

<p align="center">

![Section](https://img.shields.io/badge/Section-Python_Interface-3776ab?style=flat-square&logo=python&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776ab?style=flat-square)
![Status](https://img.shields.io/badge/Status-Preview_%C2%B7_planned_for_v2.0.0-d97706?style=flat-square)
![Milestone](https://img.shields.io/badge/Milestone-v2.0.0-6f42c1?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [desktop preview README](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/desktop/preview/README.md)
> and the [v2.0.0 milestone](https://github.com/danielep71/K-SACCR/milestone/15) govern; where this page
> differs, the repository wins.

K-SACCR is an Excel workbook with reviewable VBA source. Next to it, the
repository holds the beginnings of a **Python interface**. Three parts are
meant for a user:

| Part | Status | What it is |
| --- | --- | --- |
| 🖥️ [Desktop Preview](Desktop-Preview) | Mock-up, on the active release branch | A Windows desktop window (PySide6) that shows the screens planned for v2.0.0 on demo data. It calculates nothing. |
| ⚙️ [Desktop Settings](Desktop-Settings) | Working, in the preview | The workbook's Params sheet split into Run Settings, Supervisory Parameters and FX Rates, with the template's values, saved per user. |
| 🧰 [Python Tools](Python-Tools) | In use | The command-line tools of the repository: the portable checks, the offline CSV validator, the example portfolio and the generators. They need no Excel. |

A fourth page describes what is planned:

| Page | What it covers |
| --- | --- |
| 🗺️ [Python Engine Roadmap](Python-Engine-Roadmap) | The v2.0.0 milestone: a standalone Python SA-CCR engine and a desktop application, their workstreams, exit criteria and dates |

---

## 🎯 Where it is going

The [v2.0.0 milestone](https://github.com/danielep71/K-SACCR/milestone/15), *Python Desktop Application and
Standalone Python Engine* (deadline 2027-03-31), has two goals:

- **A standalone Python SA-CCR engine** (#450 to #459). It runs without
  Excel, COM, VBA or workbook-calculated values, with traceability from trade
  to EAD, and is reconciled with the VBA engine.
- **A Windows desktop application** (#694 to #700). It covers input screens,
  the calculation workflow, the EAD dashboard and packaging, and runs the
  calculation through an adapter for either engine.

The desktop preview is the design input of #694. Its screens are where
the application's design is agreed before the architecture is fixed.

## 🧱 What stays the same

- **The VBA engine stays.** It keeps its public interfaces and its regression
  tests. Python is added beside it and does not replace it.
- **Shared, versioned specifications.** Both engines use the same specifications, input contracts
  ([CSV contract](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/docs/csv/CSV_CONTRACT.md)), parameter definitions
  and synthetic fixtures. Each engine keeps its own calculation code.
- **No real portfolio data in the repository.** This applies to the Python side as well.

## ⚠️ Not yet

- **The preview calculates nothing.** Its Dashboard, Calculation and Results
  pages show the figures CRE99 prints for the five worked examples.
- **No Python engine yet.** No Python package or command-line engine exists for now.
- **Not validated.** Nothing on the Python side is validation evidence: see
  [Validation Approach](Validation-Approach).
