# Maintenance and verification plan

Baseline `1b0edc353da7001e437883ecc9072e072e0b51aa`. [Current architecture decisions](../adr/README.md)

1. For a reader or configuration change, exercise the CLI's `dev` and `business` commands and both legacy builders before exercising v2. Use the same input with a numeric-looking text class, a numeric threshold row and a named input sheet. Compare stored legacy behavior and literal v2 behavior with the respective [characterization](../../tests/test_legacy_characterization.py) and [structured tests](../../tests/test_v2.py).
2. For eligibility and business logic, check candidate-only and baseline-only classes, unknown and observed-zero training counts, missing metrics and a zero comparison base. Compare the [business golden workbook](../../tests/test_business_golden.py) and [paired report cases](../../tests/test_v2_evaluation_reports.py), including coverage and the insufficient-data verdict.
3. For spreadsheet or filesystem changes, reopen the published workbook in both formula and data-only modes. Exercise comparisons, literal labels, sidecars, metadata tampering, recoverable original bytes, destination aliases and interrupted paired publication with the [v2 tests](../../tests). A successfully opened XLSX alone cannot establish scientific or byte-level equivalence.
4. Follow the [repository development commands](../../README.md) for the full suite, coverage, lint, formatting, types, Markdown and wheel smoke checks. Build and install the released API in isolation when packaging changes.

This replaces the [ordered extraction plan](shared-extraction/plan.md) and its [architecture snapshot](shared-extraction/architecture.json). The [extraction evidence](shared-extraction/evidence-20261012.md) and [remediation ledger](../remediation-20261004.md) retain their dated results. The [v2 reference](shared-extraction/api.md) remains the detailed API guide.

At this baseline, both file readers can coerce text IDs such as `001`, even though the v2 class column preserves text. Nesting one paired output path below the other can leave a newly created directory after failure. Verify these cases separately from ordinary sibling outputs and literal class labels. [Text ID issue #62](https://github.com/sv-vibe/report-generator/issues/62) · [Nested destination issue #63](https://github.com/sv-vibe/report-generator/issues/63)
