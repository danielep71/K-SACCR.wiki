# 🚀 Getting Started

![platform: Excel desktop · Windows / Mac](https://img.shields.io/badge/platform-Excel%20desktop%20%C2%B7%20Windows%20%2F%20Mac-217346?style=flat-square) ![macros: required](https://img.shields.io/badge/macros-required-e3a008?style=flat-square) ![references: none](https://img.shields.io/badge/references-none-2ea44f?style=flat-square) ![setup time: ≈ 2 minutes](https://img.shields.io/badge/setup%20time-%E2%89%88%202%20minutes-0969da?style=flat-square)

## 1 · Requirements

| Item | Requirement |
|---|---|
| 💻 Excel | Desktop Excel with VBA (Windows or Mac). No add-ins, no library references. |
| 🔐 Macros | Must be enabled for the workbook. |
| 🧩 Dependencies | None — no `Scripting.Dictionary`, no `WorksheetFunction`; normal CDF is implemented in VBA. |

## 2 · Open the workbook

1. Download `SACCR_Calculator.xlsm` from the [Releases](../releases) page.
2. If Excel shows **“Microsoft has blocked macros from running”**: close the file → right-click it → **Properties** → tick **Unblock** → **OK** → reopen.
3. Click **Enable Content**.
4. Optional: press <kbd>Alt</kbd>+<kbd>F11</kbd> → **Debug ▸ Compile VBAProject**. It should complete without messages.

> [!TIP]
> The project is stored as source code only, so Excel compiles it on first open. If your environment strips or blocks it, import the five `.bas` files from `SACCR_VBA_source.zip` (VBA editor → **File ▸ Import File…**). The buttons call macros by name and keep working.

## 3 · First run

| Step | Where | Action |
|:-:|---|---|
| ① | `Params` | Set **AsOfDate**, **ReportingCcy** and the default **Regime** (`CRR` or `BCBS`). |
| ② | `NettingSets` | One row per legally enforceable netting set: margin flags, MPOR drivers, VM, NICA, TH, MTA, optional regime override. |
| ③ | `Trades` | One row per trade (row 5 onwards). Dropdowns guide asset class, sub-class, instrument, direction and nature. |
| ④ | any sheet | Click **▶ Run SA-CCR** (macro `RunSACCR`). |
| ⑤ | `Results` → `Checks` | Read the EAD per netting set, then review excluded trades and warnings. |
| ⑥ | `TestCatalogue` | Confirm **28 passed, 0 failed** after any change to the engine. |

## 4 · Input conventions

| Field | Convention |
|---|---|
| ↕️ **Direction** | Long / Short in the primary risk driver. IR: long = pay fixed. FX: long the first currency of the pair. CR: long = protection **bought**. EQ / CO / OT: long the underlying. Options: long = bought. |
| 🏷️ **Sub-class** | Blank for IR, FX, OT. CR: `AAA`…`CCC` or `CQS1`…`CQS6`, `IG_INDEX`, `SG_INDEX`. EQ: `SINGLE`, `INDEX`. CO: `ELECTRICITY`, `OIL_GAS`, `METALS`, `AGRICULTURAL`, `OTHER`, `CLIMATIC` (CRR only). |
| 🎯 **Risk factor** | IR: currency. FX: pair (`EUR/USD`; order normalised, sign adjusted). CR / EQ: reference name. CO: commodity type. OT: primary risk driver. |
| 💶 **Notional** | Positive; sign from Direction. IR / CR: trade notional. FX: foreign leg (larger converted leg if both are foreign). EQ / CO: price × units. |
| 📅 **Dates** | Start *S* (IR/CR), End *E* (IR/CR, defines the IR bucket), Maturity *M* (maturity factor), Expiry *T* (options). Year fraction = days / `DaysPerYear`. |
| 🧷 **Nature** | `Standard`, `Basis` (own hedging set, SF × 0.5) or `Volatility` (own hedging set, SF × 5). |
| λ **Lambda** | **CRR:** computed for IR and commodity options (input ignored, warning). **BCBS:** taken from the trade. |
| 🛡️ **Collateral** | VM and NICA per netting set, after haircuts, in reporting currency; **+ held / − posted**. Unmargined sets: put collateral in NICA. |

## 5 · Choosing the regime

```mermaid
flowchart LR
    P["Params ▸ Regime<br/>(default)"] --> D{"NettingSets ▸<br/>Regime override?"}
    D -- blank --> R1["use default"]
    D -- "CRR / BCBS" --> R2["use override"]
    R1 --> E["Engine applies<br/>regime rules per netting set"]
    R2 --> E
```

Basel and EU fixtures can therefore run **side by side in one pass** — this is how the [Test Catalogue](Test-Catalogue) keeps both sets of expectations.

## 6 · Troubleshooting

<details>
<summary>🔒 <b>“Project is unviewable” in the VBA editor</b></summary>

Fixed in v1.1.0. The project-protection fields of the VBA project are encrypted with a key derived from the project ID; an early build reused fields from another project. Download the current release.
</details>

<details>
<summary>⛔ <b>“Compile error: Sub or Function not defined” on <code>NormalizePair</code></b></summary>

Fixed in v1.1.0. A parameter named `sgn` clashed with the reserved VBA name `Sgn`. All modules are now scanned for reserved identifiers before release.
</details>

<details>
<summary>⚠️ <b>A trade is missing from the results</b></summary>

Open `Checks`: every excluded trade is listed with the reason (unknown netting set, missing sub-class, matured trade, option with non-positive price after λ, asset class not available in the regime, …). The run continues with the other trades.
</details>

<details>
<summary>🔁 <b>Results differ after changing a parameter</b></summary>

Expected — `TestCatalogue` is calibrated on the default parameters. Restore `IRBucketOffset = TRUE`, `SDFloorBD = 10` and the MPOR floors to get 28/28 again.
</details>


---

<table width="100%"><tr><td align="left"><a href="Home">◀ Home</a></td><td align="center"><a href="Home">🏠 Home</a></td><td align="right"><a href="Regulatory-Sources">Regulatory Sources ▶</a></td></tr></table>
