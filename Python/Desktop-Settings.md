# ⚙️ Desktop Settings

<p align="center">

![Section](https://img.shields.io/badge/Section-Python_Interface-3776ab?style=flat-square&logo=python&logoColor=white)
![Source](https://img.shields.io/badge/Values-Params_of_the_template-217346?style=flat-square)
![Saved](https://img.shields.io/badge/Saved-per_user-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** [desktop/preview/README.md](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/desktop/preview/README.md)
> governs; where this page differs, the repository wins.

The workbook keeps every setting of a run on its **Params** sheet. The desktop
preview splits that sheet into three pages, as the owner designed it (#871),
and keeps the application's own settings on a fourth page.

---

## 🗂️ The pages

| Page | What it shows | Workbook counterpart |
| --- | --- | --- |
| **Run Settings** | The user's choices for a run: reporting date, reporting currency, default regime, day-count numerator, days of the year, calendar. Each offers the values the workbook allows. Below them are the closing days of the calendar. | The yellow cells of Params and the holiday table |
| **Supervisory Parameters** | The regulatory parameters of CRE52 and CRR (alpha, floors, MPOR, basis and volatility multipliers, IR correlations, lambda thresholds) and the supervisory-factor table, with their references | The grey cells of Params and the SF table |
| **FX Rates** | The FX table, quoted the market way (units per 1 unit of the reporting currency), with its source and price date | The FX table of Params |
| **Application** | Theme, amount units, data folder and engine workbook; where the settings are saved; **Reset all settings to template** | None: these settings belong to the application |

### Run Settings

- **Reporting currency.** It is chosen from the **currency list** of the
  workbook (#875). The list has the euro first, then the 29 currencies of the
  ECB reference rates in order of their code, shown as `EUR - Euro`. The
  workbook's drop-down in Params offers the same list, from its hidden
  `Lists` sheet. The FX table keeps its own rows.
- **Closing days.**
  - **Picking a date.** Use the calendar: double-click, F2 or type in the cell. A day picked in the popup, or **Enter**, confirms it.
  - **Order and duplicates.** The days stay sorted. A date already in the table is refused with a message.
  - **New day.** It takes the first free weekday after the last one, or after the reporting date when the table is empty.
  - **Buttons.** **Remove all** and **Reset to template** ask first.

### Supervisory Parameters

- **Read-only by default.** **Edit** makes the values editable.
- **WHAT-IF.** A value other than the regulatory one shows a WHAT-IF banner. It also marks the parameter set WHAT-IF on the Dashboard and Calculation pages, as a run of the workbook would.
- **Undo.** **Restore regulatory values** puts the regulatory values back.

### FX Rates

- **Editing.** Every rate can be edited, except that of the reporting currency, which is 1. **Add currency** adds a row.
- **Download ECB rates.** Disabled: the preview makes no network call. In the workbook, the same command on Params fetches the ECB reference rates (#745).

## 💾 Where the values come from and where they go

- **Starting values.** They are those of the workbook template.
  [`tools/preview_params.py`](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/tools/preview_params.py) extracts them from
  `src/workbook/SACCR_Template.xlsx` into `desktop/preview/demo_params.json`.
  It finds every cell by the workbook name that the VBA reads, never by row
  number. Its `--check`, part of `tools/check.py`, fails when the file is out
  of date.
- **Saved per user, outside the repository.** Every change is written at once
  to `%APPDATA%\K-SACCR\preview_settings.json` and comes back at the next start.
- **The file.** It is JSON with `"version": 1` and these entries:

  | Entry | What it holds |
  | --- | --- |
  | `run_settings` | The choices of Run Settings |
  | `parameters`, `supervisory_factors` | Only the values that differ from the regulatory set. A restart with one of them starts in WHAT-IF. |
  | `fx` | Source, price date and the table |
  | `closing_days` | Dates as yyyy-mm-dd, sorted, each once |
  | `application` | The Application page |

- **Anything not saved** takes the template's value.
- **Invalid entries.** An entry that is unknown or invalid, or a file that cannot be read, is ignored with a note on the settings pages. The preview never crashes on it, and the next change writes a clean file. One example is a reporting currency outside the list.

The reading, checking and writing live in
[`preview_support.py`](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/desktop/preview/preview_support.py), which needs no
PySide6. `tools/test_desktop_preview.py` tests them.
