# 🐍 Python Interface

<p align="center">

![Section](https://img.shields.io/badge/Section-Python_Interface-3776ab?style=flat-square&logo=python&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776ab?style=flat-square)
![Status](https://img.shields.io/badge/Status-Preview_%C2%B7_planned_for_v2.0.0-d97706?style=flat-square)
![Milestone](https://img.shields.io/badge/Milestones-v2.0.0_%C2%B7_v2.1.0-6f42c1?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [desktop preview README](https://github.com/danielep71/K-SACCR/blob/main/desktop/preview/README.md)
> and the [v2.0.0 milestone](https://github.com/danielep71/K-SACCR/milestone/15) govern; where this page
> differs, the repository wins.

K-SACCR is an Excel workbook with reviewable VBA source. Next to it, the
repository holds the beginnings of a **Python interface**. Three parts are
meant for a user:

| Part | Status | What it is |
| --- | --- | --- |
| 🖥️ Desktop application ([`desktop/ksaccr_desktop`](https://github.com/danielep71/K-SACCR/tree/main/desktop/ksaccr_desktop)) | In development for v2.0.0; its first parts are in the 1.3.5 source | The window of the planned application (#695): eight sections, input screens (#697), a run on the workbook's Excel/VBA engine through the adapter `desktop/ksaccr_engine` (#696), Results and Reports (#698) and Settings (#950). Started with `python -m ksaccr_desktop --demo`; `python -m ksaccr_app.run_cli` runs the engine from a terminal. It calculates nothing itself. |
| 🖥️ [Desktop Preview](Desktop-Preview) | Mock-up | A Windows desktop window (PySide6) that shows the screens planned for v2.0.0 on demo data. It calculates nothing. |
| ⚙️ [Desktop Settings](Desktop-Settings) | Working, in the preview | The workbook's Params sheet split into Run Settings, Supervisory Parameters and FX Rates, with the template's values, saved per user. |
| 🧰 [Python Tools](Python-Tools) | In use | The command-line tools of the repository: the portable checks, the offline CSV validator, the example portfolio and the generators. They need no Excel. |

A fourth page describes what is planned:

| Page | What it covers |
| --- | --- |
| 🗺️ [Python Engine Roadmap](Python-Engine-Roadmap) | The v2.0.0 milestone (the desktop application) and the v2.1.0 milestone (the standalone Python SA-CCR engine): their workstreams, exit criteria and dates |

---

## 🎯 Where it is going

The README roadmap at `v1.3.5` plans two milestones (planning targets, not
release commitments):

- **v2.0.0, Python desktop application** on the certified Excel/VBA engine,
  from 2026-12-14 to 2027-06-30: the architecture and the versioned engine
  contract (#694), a hidden, dedicated Excel instance that runs the workbook
  (#696), the shell with the workbook's style (#695), runs with the dashboard
  and results (#698), input screens (#697), a database (#865) and a Windows
  package (#699). It calculates nothing itself.
- **v2.1.0, standalone Python engine**, from 2027-02-01 to 2027-06-30: the
  full SA-CCR without Excel, with its own reference tests and a reconciliation
  of its intermediates and EAD with the workbook's (#450 to #459), and the
  switch of the desktop application to it (#700).

The desktop preview is the design input of #694. Its screens are where
the application's design is agreed before the architecture is fixed.

## 🧱 What stays the same

- **The VBA engine stays.** It keeps its public interfaces and its regression
  tests. Python is added beside it and does not replace it.
- **Shared, versioned specifications.** Both engines use the same specifications, input contracts
  ([CSV contract](https://github.com/danielep71/K-SACCR/blob/main/docs/csv/CSV_CONTRACT.md)), parameter definitions
  and synthetic fixtures. Each engine keeps its own calculation code.
- **No real portfolio data in the repository.** This applies to the Python side as well.

## ⚠️ Not yet

- **The preview calculates nothing.** Its Dashboard, Calculation and Results
  pages show the figures CRE99 prints for the five worked examples.
- **No Python engine yet.** The standalone Python engine is planned for
  v2.1.0. The desktop application and `python -m ksaccr_app.run_cli` in the
  1.3.5 source run the workbook's Excel/VBA engine in a hidden Excel of their
  own, or the invented figures of a demonstration engine; they calculate
  nothing themselves, and the application is not a released product.
- **Not validated.** Nothing on the Python side is validation evidence: see
  [Validation Approach](Validation-Approach).
