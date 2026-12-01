# 🖥️ Desktop Preview

<p align="center">

![Section](https://img.shields.io/badge/Section-Python_Interface-3776ab?style=flat-square&logo=python&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-PySide6-41cd52?style=flat-square&logo=qt&logoColor=white)
![Host](https://img.shields.io/badge/Host-Windows-0078d4?style=flat-square)
![Status](https://img.shields.io/badge/Status-Mock--up-d97706?style=flat-square)

</p>

> 📌 **Guide, not policy.** [desktop/preview/README.md](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/desktop/preview/README.md)
> governs; where this page differs, the repository wins.

The desktop preview is a mock-up of the desktop application planned for
v2.0.0 (#694 to #700). It is kept as design input for the architecture
decision of #694. It is a single Python program,
[`ksaccr_desktop_preview.py`](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/desktop/preview/ksaccr_desktop_preview.py),
built with PySide6 (Qt for Python).

---

## 🧭 What it shows

| Section | Pages |
| --- | --- |
| Main pages | Dashboard, Counterparties, Trades, Netting Sets, Calculation, Results, Reports |
| ⚙️ Settings | Run Settings, Supervisory Parameters, FX Rates, Application: see [Desktop Settings](Desktop-Settings) |

**Demo data.**

- **Portfolio.** The five CRE99 worked examples of `tests/fixtures`.
- **Figures.** Those CRE99 prints, from `tests/expected`.
- **Counterparties.** Invented.
- **Settings.** The workbook template's values, from `desktop/preview/demo_params.json`.

**What it does not do.**

- It calculates nothing and opens no workbook.
- It writes no file except the user's settings and a log of start-up errors.
- The engine choice, the exports and the editing buttons are placeholders.
- **Download ECB rates** is disabled, because the preview makes no network call.

Navigation groups such as SETTINGS fold with a click. A folded group that holds
the page on screen shows a dot. The settings pages scroll when the window is
small, and they fit 125% and 150% display scaling.

## 🔧 Setup

You need Windows, Python 3.10 or later and a checkout of the repository on the
active release branch. Do this once, from the repository root:

```powershell
cd C:\Dev\RISK\COUNTERPARTY\SACCR\K-SACCR
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install PySide6
```

## ▶️ Start

There are two ways to start it.

**From File Explorer.** Double-click `desktop\preview\Start-Desktop-Preview.cmd`.

**From a terminal:**

```powershell
cd C:\Dev\RISK\COUNTERPARTY\SACCR\K-SACCR
.\desktop\preview\Start-Desktop-Preview.cmd
```

**What the launcher does.**

1. It finds the checkout from its own folder, so it works from any current
   folder and in a path with spaces.
2. It runs the preview's `--check` with the checkout's `.venv`.
3. If something is missing, it says what to install and waits for a key.
4. Otherwise it starts the preview with `pythonw.exe`, without a console.

**Options of the script:**

| Option | What it does |
| --- | --- |
| `--check` | Imports PySide6 and looks for the demo data and the parameters, then exits: **0** ready, **2** PySide6 missing, **3** demo data missing |
| `--screenshots FOLDER` | Saves one PNG per page, plus WHAT-IF, the folded Settings group, the date picker, the closing days and the calendar beside them, then exits. Its settings go to a fresh file in FOLDER, never yours. |
| `--size WxH` | The window size for `--screenshots` |
| `--settings FILE` | Another settings file instead of the user's |

## 📊 From the workbook

The **Desktop preview** group, the last of the workbook's **K-SACCR** Ribbon
tab (#861), copies the launcher's full path to the clipboard and tells you
where to paste it:

1. Paste it in the File Explorer address bar, or in Run (**Windows+R**).
2. Press **Enter**.

The workbook starts no program itself, because managed endpoints block Office
macros that do. Excel copies the path as it copies a cell, so pressing **Esc**
or editing a cell before you paste empties the clipboard.

The workbook looks for the checkout in this order:

1. the folder in the environment variable `KSACCR_HOME`;
2. the folder chosen earlier, stored in the workbook;
3. the workbook's folder or a folder above it;
4. a folder you pick, after a message that explains which one. The workbook then stores it.

For a workbook saved outside the checkout, set the variable once, then
restart Excel:

```powershell
cd C:\Dev\RISK\COUNTERPARTY\SACCR\K-SACCR
[Environment]::SetEnvironmentVariable("KSACCR_HOME", (Get-Location).Path, "User")
```

## 🛠️ Troubleshooting

| The launcher says | What to do |
| --- | --- |
| The checkout has no Python environment | Run the two setup commands in the checkout it names |
| PySide6 is missing | `.venv\Scripts\python.exe -m pip install PySide6` in the checkout |
| The demo data is missing | Restore `tests` and `desktop\preview\demo_params.json`, for example `git checkout -- tests desktop` |
| The check ended with another code | Read the lines above it, or run `.venv\Scripts\python.exe desktop\preview\ksaccr_desktop_preview.py --check` |

An error while the preview starts goes to
`%TEMP%\K-SACCR_desktop_preview.log`. When Qt can show a message box, the
error is shown there too.
