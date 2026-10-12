# Review notes

## Coverage

Read every published page: Home, Getting-Started, Regulatory-Sources, Basel-vs-CRR, How-It-Works, Worked-Examples, Test-Catalogue, Open-Items-and-Limitations; also inspected the live sidebar and footer. Compared them with all five versioned guide pages, the catalogue, current methodology, installation policy, test inventory, relevant expected JSON files, open issues, and publication tooling.

## Main corrections

- Removed prototype v1.1.0/release-download and universal PASS badges.
- Replaced Mac support with the recorded Windows 64-bit target.
- Corrected module names and documented remaining worksheet coupling.
- Replaced the obsolete cap divergence: the current BCBS and CRR posted-VM expected JSON files both contain 40,774,849.34860364 EUR.
- Distinguished published Basel targets from illustrative cases and future independent comparison.
- Corrected T02 to -0.2694 and the Example 3 fixture convention to 270/360.
- Added economic-trade IDs, one-MtM-leg ownership, and the limits of identity-based validation.
- Updated FormulaTest, E4 tolerance, rows 7–28, and the exact normalized-difference definition.
- Distinguished calibration classification from run validity and certification.
- Added current release limitations and the separate future milestones.
- Preserved all existing page slugs, removing obsolete content rather than leaving broken inbound links.
- Added the four source-guide pages and a consistent sidebar/footer.

## Source-document follow-ups

The existing tests/README.md still lists the pre-#39 T16 value 376592788.3471456 EUR. The revised wiki uses the current expected JSON and explicitly discloses this difference; the README itself is not overwritten by this package.

README.md and INSTALLATION.md contain historical prototype/scaffold wording; GOVERNANCE.md's historical settings table still says no wiki pages are published. These should be reconciled in a separate repository documentation change. This package does not silently rewrite policy or manufacture new evidence.

## Verification

Seven offline publication tests passed, including optional footer validation/export/manifest coverage. Catalogue, generated sidebar, and local target paths were checked for every supplied page. The normal full-repository checks must be run after applying the overlay to a complete checkout.

No Excel execution, new independent numerical validation, or comprehensive fresh legal verification was performed. Numerical tables are transcribed from the repository's documented/registered targets, with T16 taken from the current machine-readable expected file. The rewritten regime comparison describes the repository's accepted implementation decisions.

No remote edits, commits, pushes, PRs, or publication were performed.

