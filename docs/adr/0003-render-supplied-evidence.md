# Render supplied scientific evidence and preserve the original workbook

A consumer owns model identity, statistical tests and significance. The v2 writers accept candidate, evaluation and comparison tables, render literal labels such as `=part` and emit CSV sidecars for exclusions or methodology. Producers and spreadsheet readers can exchange results without a detector, ClearML or a metric engine inside the reporting package.

The OOXML layer adds display aliases, banners, links, metadata and an integrity fingerprint while retaining the original bytes. A caller supplies the metadata schema and may authenticate multiple layers from the outside in. Recovery checks the package before exposing the original, so a presentation change or edited worksheet cannot silently alter a replayed input.

[Evaluation writers](../../report_generator/v2/evaluation.py) · [Comparison writer](../../report_generator/v2/comparison.py) · [Literal table writer](../../report_generator/v2/tables.py) · [Annotation and recovery](../../report_generator/v2/workbook.py) · [Package integrity cases](../../tests/test_v2_workbook.py) · [Dependency boundary](../../tests/test_shared_boundaries.py)
