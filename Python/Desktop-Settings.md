# ⚙️ Desktop Settings

<p align="center">

![Section](https://img.shields.io/badge/Section-Python_Interface-3776ab?style=flat-square&logo=python&logoColor=white)
![Source](https://img.shields.io/badge/Values-Params_of_the_template-217346?style=flat-square)
![Saved](https://img.shields.io/badge/Saved-per_user-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** [desktop/preview/README.md](https://github.com/danielep71/K-SACCR/blob/main/desktop/preview/README.md)
> governs; where this page differs, the repository wins.

The workbook keeps every setting of a run on its **Params** sheet. The desktop
preview splits that sheet into three pages, as the owner designed it (#871),
and keeps the application's own settings on a fourth page.

> ℹ️ This page describes the **preview** (`desktop/preview`). The desktop
> application in development (`desktop/ksaccr_desktop`, #950) has its own
> Settings page, with Run Settings and Application only (Supervisory
> Parameters and FX Rates say they are planned), saved in
> `%APPDATA%\K-SACCR\settings.json`.

---

## 🗂️ The pages

| Page | What it shows | Workbook counterpart |
| --- | --- | --- |
| **Run Settings** | The user's choices for a run: reporting date, reporting currency, default regime, day-count numerator, days of the year, bank holidays. Each offers the values the workbook allows. Below them, side by side, are the table of closing days and a read-only calendar. | The yellow cells of Params and the holiday table |
| **Supervisory Parameters** | The regulatory parameters of CRE52 and CRR (alpha, floors, MPOR, basis and volatility multipliers, IR correlations, lambda thresholds) and the supervisory-factor table, with their references | The grey cells of Params and the SF table |
| **FX Rates** | The FX table, quoted the market way (units per 1 unit of the reporting currency): each currency pair, its description and its rate, with the source and the price date | The FX table of Params |
| **Application** | Theme, amount units, data folder and engine workbook; where the settings are saved; **Reset all settings to template** | None: these settings belong to the application |

### Run Settings

- **Reporting currency.** It is chosen from the **currency list** of the
  workbook (#875). The list has the euro first, then the 29 currencies of the
  ECB reference rates in order of their code, shown as `EUR - Euro`. The
  workbook's drop-down in Params offers the same list, from its hidden
  `Lists` sheet. The FX table holds the same currencies (#887).
- **Days of the year** (#885). The denominator of the day count: 366, 365,
  364, 360, 252, 250 or **ACTUAL**. With ACTUAL the note under the field reads
  **ACT/ACT ISDA convention**, as the note beside the cell on Params does:

  - Each calendar year counts its own days over the days the bank holidays
    count in that whole year, and the years are summed.
  - The years are split on 1 January, as ISDA does, and a year wholly inside
    the period counts 1.
  - With NO HOLIDAYS, or TABLE and an empty table, each year has 365 or 366
    days: this is ACT/ACT ISDA exactly. For example, 1 November 2003 to
    1 May 2004 is 61/365 + 121/366 = 0.497724380567.
  - With a business-day calendar each year has its own business days, about
    261 with WEEKENDS and 256 with TARGET.
- **Bank holidays** (#877, #884). Which closing days count, under neutral
  names. Together with the named calendar of the Calendar panel it makes the
  workbook's code of Params `Calendar`, which is what is saved:

  | Bank holidays | Calendar | Saved (Params `Calendar`) | Days that count |
  | --- | --- | --- | --- |
  | `NO HOLIDAYS` | – | `NONE` | Every calendar day; the table is ignored, even when it holds days |
  | `TABLE` | – | `TABLE` | Every day but those of the table (weekends count) |
  | `CALENDAR` | `TARGET` | `TARGET` | Monday to Friday, less the TARGET holidays |
  | `CALENDAR` | `WEEKENDS` | `WEEKENDS` | Monday to Friday |
  | `CALENDAR+TABLE` | `TARGET` | `TARGET+TABLE` | Monday to Friday, less TARGET and the table |
  | `CALENDAR+TABLE` | `WEEKENDS` | `WEEKENDS+TABLE` | Monday to Friday, less the table: the table holds only the bank's own holidays |

  The names are on the page only: the workbook, the VBA and the run evidence
  keep the codes, so saved settings stay valid.
- **Weekend** (#892). Seven checkboxes, Monday to Sunday, for the days the
  business-day calendars close every week. Saturday and Sunday are checked by
  default; a country with a Friday and Saturday weekend checks those two.

  - **What is saved.** The workbook's number of Params `WeekendMask`, with the
    convention of K-PRICING: Monday 1, Tuesday 2, Wednesday 4, Thursday 8,
    Friday 16, Saturday 32, Sunday 64, added up. Saturday and Sunday are 96,
    the default; Friday and Saturday are 48.
  - **At least one day of each kind.** The last open day cannot be checked,
    since a weekend of every day would leave no business day, and the last day
    of the weekend cannot be unchecked, since 0 means the default, 96.
  - **When it counts.** Only with Bank holidays `CALENDAR` or `CALENDAR+TABLE`,
    on TARGET and WEEKENDS. With `NO HOLIDAYS` or `TABLE` every weekday counts
    by definition, so the boxes are grey.
  - **In the workbook.** The cell `WeekendMask` on Params takes the same
    number, and the note beside it names the closed days. A run records it as
    `weekend_mask`, and a mask the workbook cannot read stops the run with
    `PRM-WEEKEND`.
- **Two panels.** The **Table of closing days** (left) and the **Calendar**
  (right) sit side by side. They stack when the window is narrow.
- **Table of closing days.**
  - **Picking a date.** Use the calendar: double-click, F2 or type in the cell. A day picked in the popup, or **Enter**, confirms it.
  - **Order and duplicates.** The days stay sorted. A date already in the table is refused with a message.
  - **New day.** It takes the first free weekday after the last one, or after the reporting date when the table is empty.
  - **Buttons.** **Remove all** and **Reset to template** ask first. Reset restores the template's days, not the saved ones.
  - **Marked days.** With `CALENDAR+TABLE`, a day of the table that the calendar also closes is marked, not refused: it counts once. With WEEKENDS, that is a day of the weekend.
  - **When it is not used.** With `NO HOLIDAYS` or `CALENDAR` the table says it is ignored. It is kept, and counts again with `TABLE` or `CALENDAR+TABLE`.
- **Calendar** (read-only).
  - **Choice.** A named calendar (#884):
    - **TARGET**, the calendar of the EUR payment system: the days of the Weekend and its holidays;
    - **WEEKENDS**: the days of the Weekend only, with no holiday and no first year.
  - **Closing days.** Those from the reporting date for 50 years, with date, description and weekday. They follow a change of the reporting date and of the Weekend. TARGET lists its holidays; WEEKENDS lists every day of the weekend, as TARGET lists its holidays, and the note under the list names the days.
  - **Source.** They come from the Python reference [`tools/business_calendar.py`](https://github.com/danielep71/K-SACCR/blob/main/tools/business_calendar.py), the same rule as the workbook (#721). The preview does not repeat the rule.
  - **Rule and weekends.** The TARGET rule holds from 1999, and later years assume it does not change. A holiday on a day of the weekend is grey, because weekends never count.
  - **When it is not used.** With Bank holidays `NO HOLIDAYS` or `TABLE`, the panel is grey and says so.
  - **Copy to table.** It adds the calendar's days to the table, after asking. Each date appears once, and a day already in the table keeps its own description. The table shows the copied days at once (#882). It is off for WEEKENDS, which has no holiday to copy.
- **CSV files of the table** (#882).
  - **Export CSV...** writes the table to a file you choose:

    ```text
    date;description
    2026-12-24;Christmas Eve
    2026-12-25;Christmas Day
    ```

    The format follows the repository's CSV convention: `;` between fields,
    UTF-8 with a byte-order mark so that Excel opens it, date order, and
    descriptions without spaces around them.
  - **Import CSV...** reads such a file and asks:

    | Choice | Effect |
    | --- | --- |
    | **Replace** | The file's days replace those of the table |
    | **Add to table** | The file's days are added; a day already in the table keeps its own description |
    | **Cancel** | Nothing changes |

  - **What is accepted.** The header may be in any case, a description may be
    empty, and empty lines are ignored.
  - **A bad file is refused whole.** Nothing is imported in part. The message
    names the line of each problem, up to the first ten:

    | Problem | Example |
    | --- | --- |
    | Another delimiter or header | `date,description` |
    | A line with another number of fields | `2026-12-25;Christmas;extra` |
    | A date that is not `yyyy-mm-dd` | `25/12/2026` |
    | The same date twice | `2026-12-25` on two lines |
    | Text that starts like a formula | `=1+1`, `@SUM(A1)` |
    | Not UTF-8 text, a NUL character, or a file larger than 1 MB | |

    A description that starts like a formula is also refused at export, so an
    exported file always imports back.

### Supervisory Parameters

- **Read-only by default.** **Edit** makes the values editable.
- **WHAT-IF.** A value other than the regulatory one shows a WHAT-IF banner. It also marks the parameter set WHAT-IF on the Dashboard and Calculation pages, as a run of the workbook would.
- **Undo.** **Restore regulatory values** puts the regulatory values back.

### FX Rates

- **The template's table** (#887). The euro and the 29 currencies of the ECB
  reference rates, in the order of the currency list, at the ECB fixings of
  the template's reporting date. TWD is not in it: the ECB does not publish
  it, so Download ECB rates could not fill it.
- **The columns** (owner, 2026-12-01):

  | Column | What it shows |
  | --- | --- |
  | **Currency Pair** | The reporting currency over the code, `EUR/USD`. On Params, column F shows the same pair as a label. |
  | **Description** | The currency's name. It takes the free width of the page. |
  | **Closing** or **Fixing** | The rate, units per 1 unit of the reporting currency. The column is named after the source: **Closing** for closing prices, **Fixing** for the ECB reference rates. |

- **Editing.** Every rate can be edited, except that of the reporting currency, which is 1. A rate keeps the 15 significant digits a cell holds.
- **Add currency.** It adds a row. Typing `XYZ` or `EUR/XYZ` in its pair gives the code `XYZ`, which is what is saved.
- **Download ECB rates.** Disabled: the preview makes no network call. In the workbook, the same command on Params fetches the ECB reference rates (#745).

## 💾 Where the values come from and where they go

- **Starting values.** They are those of the workbook template.
  [`tools/preview_params.py`](https://github.com/danielep71/K-SACCR/blob/main/tools/preview_params.py) extracts them from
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
  | `closing_days` | The table of closing days: dates as yyyy-mm-dd, sorted, each once, with their description |
  | `application` | The Application page |

- **Anything not saved** takes the template's value.
- **Invalid entries.** An entry that is unknown or invalid, or a file that cannot be read, is ignored with a note on the settings pages. The preview never crashes on it, and the next change writes a clean file. One example is a reporting currency outside the list.

The reading, checking and writing, the CSV files of the closing days included,
live in
[`preview_support.py`](https://github.com/danielep71/K-SACCR/blob/main/desktop/preview/preview_support.py), which needs no
PySide6. `tools/test_desktop_preview.py` tests them.
