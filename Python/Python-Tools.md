# 🧰 Python Tools

<p align="center">

![Section](https://img.shields.io/badge/Section-Python_Interface-3776ab?style=flat-square&logo=python&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776ab?style=flat-square)
![Office](https://img.shields.io/badge/Office-not_needed-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** [INSTALLATION.md](https://github.com/danielep71/K-SACCR/blob/main/INSTALLATION.md)
> and [tools/README.md](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/tools/README.md) govern; where this page differs,
> the repository wins.

The `tools` folder holds the Python side of the repository today. These
scripts check, generate and validate, and none of them needs Excel. They use
the standard library unless noted. Run them from the repository root with
Python 3.10 or later.

---

## ✅ The portable checks

```powershell
cd C:\Dev\RISK\COUNTERPARTY\SACCR\K-SACCR
python tools\check.py
```

This is the same run as CI's *Repository integrity* job. It runs the unit tests of the
tools and every static gate:

- **Source:** source rules, VBA jumps, conditionals, public API, identifiers and dependencies.
- **Contracts:** the CSV contract and its fixtures, the workbook protection matrix and the sheet style.
- **Documentation:** links, diagnostics, derivations and accuracy contracts.
- **Generated files:** the generated VBA, Ribbon and preview files must be up to date.

It prints PASS or FAIL per gate, and `static-checks` at the end. It runs no
Excel: a PASS is not Excel evidence.

## 📥 Validating a CSV offline

[`tools/csv_contract.py`](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/tools/csv_contract.py) is the reference
implementation of the [CSV contract](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/docs/csv/CSV_CONTRACT.md). It reads a
file exactly as the workbook's importer does:

```powershell
python tools\csv_contract.py --kind Trades C:\path\to\trades.csv
```

`--kind` takes `Trades`, `NettingSets`, `Counterparties`,
`BankNettingSets` or `BankTrades`.

**Output.** One line per finding: physical line, record number, column, stable
code and message. Then a last line, `ACCEPTED` or `REJECTED`, with the
counts. The exit code is 0 when the file is accepted.

**Use it before the import.** A file can be checked before it reaches the
workbook. The file stays on your machine: keep real portfolio data out of the
repository.

## 🧪 The example portfolio

[`tools/example_portfolio.py`](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/tools/example_portfolio.py) (#847) builds a
pseudo-real portfolio from a bank's own Trades and NettingSets files. It
sanitizes, modifies and adds trades, and writes a bank file for the
reconciliation, with deliberate errors listed in a key file.

The files it built are in
[`examples/pseudo-real`](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/examples/pseudo-real/README.md): 728 netting
sets, 18,091 trade legs and 613 counterparties. The real files, any mapping and
the seed are never in the repository.

## 🔁 Generators

| Script | What it writes | Gate |
| --- | --- | --- |
| `tools/preview_params.py` | `desktop/preview/demo_params.json`, the template's Params for the [desktop preview](Desktop-Settings) | `--check` |
| `tools/generate_csv_vba.py` | The VBA schema modules generated from the CSV contract | `--check` |
| `tools/import_spec.py` | The standalone HTML [import specification](https://github.com/danielep71/K-SACCR/blob/release/1.3.5/docs/csv/K-SACCR_Import_Specification.html) | Part of the CSV contract gate |
| `tools/csv_contract.py --write-templates` | The blank CSV templates and the field tables of `CSV_CONTRACT.md` | Part of the CSV contract gate |

A generator is run after its source changes. Its gate fails when a generated
file was not regenerated.
