# Apply report eligibility to each model’s own training population

A new model and a production model can have different classes and evidence. Filter each model against its own minimum training count, display the union of eligible classes and calculate paired differences where both models have a value. Developer coverage uses finite values from that model’s eligible classes. In paired reports an unknown training count produces a diagnostic and preserves the original row for inspection. An observed zero can be evaluated against the minimum.

The business workbook evaluates macro F1, the share meeting both defect-rate targets and the share with a gross violation. Missing required class evidence yields an insufficient-data verdict. Counts, rates, percentage-point differences and relative verdict changes retain distinct units. The exclusion sheets explain missing or filtered classes so a changed population remains visible to reviewers.

[Eligibility and arithmetic](../../report_generator/core/calculator.py) · [Developer workbook](../../report_generator/reports/dev/builder.py) · [Business workbook](../../report_generator/reports/business/builder.py) · [Population evidence and issues](../../report_generator/v2/counts.py) · [Union cases](../../tests/test_union_reports.py) · [Verdict and business layout](../../tests/test_business_golden.py)
