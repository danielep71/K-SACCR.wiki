# 🚧 Open Items and Limitations

> **Guide, not policy:** Methodology (`docs/methodology/README.md`) owns supported scope; linked GitHub issues own current delivery status.

## Snapshot: October 15, 2026

`release/1.0.0` is at commit `75aa5d9ee159d45100baf529d5b46d3b130f4ad3` (#226); the last integration into `main` is `275dff66f62e8a9887b21dd32547735b8dda1309` (#219). This page is a dated guide; issue state can change after publication.

### Current release work

| Issue | Remaining work |
| --- | --- |
| [#228](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/228) | Separate the original scope decision from the revised milestone schedule in the methodology |
| [#227](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/227) | Correct regime-specific collateral, MPOR and OT guidance in the EAD reference card |
| [#204](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/204) | Invalidate prior results when pre-run recalculation raises an error |
| [#198](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/198) | Document the per-regime TOTAL rows and their coverage in the methodology (totals delivered in #200) |
| [#196](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/196) | Add the Accounting-format regression case (`.Value2` reads delivered in #199) |
| [#60](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/60) | Split `ProcessTrades` into per-step procedures (#223, awaiting Excel verification); full engine/Excel separation deferred to #220 (v1.3.0) |
| [#46](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/46) | Certify and package the first usable Excel release |
| [#45](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/45) | Add reproducible run evidence and bank-result reconciliation |
| [#34](https://github.com/danielep71/VBA-SACCR-Toolkit/issues/34) | Integrate the prototype as reviewable VBA source and a reproducible workbook |

Randomised FormulaTest inputs (#165) moved to v1.3.0.

### Delivered since the October 12 snapshot

Collateral, margined EAD cap and MPOR by regime (#39); safe UDF domains and error contracts (#42); Params named ranges in the input fingerprint (#152); input fingerprint covering value types, error codes, headers and the date system (#197); date, FX-notional and option conventions, including the IR/credit option start date and the FX option market quote order (#40); CRR IR bucket boundary at exactly one year (#191); Excel errors in optional text inputs rejected (#194); stale formula inputs under manual calculation (#195); one TOTAL row per regime over VALID netting sets only (#200); fixture business-day alignment (#161); synchronizer and source-check fixes (#144, #145, #159, #160, #188); narrowed run-info error handling and an advisory VBA call checker (#221, #222, both for #60); a one-page EAD reference card (#224, corrections tracked in #227). Remaining follow-up issues are not waived by closing these baselines.

## Operational and product limits

- Windows 64-bit Excel is the supported target; Mac and web Excel are unsupported.
- CRR numerical validation and independent second-source evidence are not claimed for v1.0.0.
- User mapping, input completeness, collateral eligibility/haircuts, supplied FX rates, and the applicable legal netting arrangements remain external responsibilities.
- Multiple/shared margin agreements are unsupported under the declared input contract.
- Digital options are not supported (#120, v1.4.0): option legs of one economic trade are calculated as an ordinary option combination, without the CRR payoff-sized collar or the BCBS effective-notional cap.
- Optional sold-option and sold-protection reductions are not automatically applied.
- Module synchronization does not migrate workbook layouts.
- Invalid or incomplete netting sets have withheld results. Results report `TOTAL CRR` and `TOTAL BCBS` over VALID netting sets only, never a cross-regime total.

## Later milestones

| Milestone | Planned work |
| --- | --- |
| v1.1.0 | CSV import and staging for Trades and NettingSets (#206–#212) |
| v1.2.0 | Excel Ribbon interface (#213–#218) |
| v1.3.0 | Diagnostics and independent validation: engine separated from Excel I/O (#220), stable Checks codes (#81), independent cross-check (#100), randomised FormulaTest inputs (#165) |
| v1.4.0 | Advanced products and FX provenance: digital options (#120), FX quote import (#157) |
| v1.5.0 | Simplified SA-CCR (#107) |
| v1.6.0 | Original Exposure Method (#111) |
| v1.7.0 | CCP exposures and default funds (#112) |
| v1.8.0 | SFT exposures (#113) |
| v1.9.0 | Regulatory CVA risk (#114) |
| v1.10.0 | RWA and capital (#115) |

Milestone assignment is planning, not implementation, release publication, or authorization for a new branch.
