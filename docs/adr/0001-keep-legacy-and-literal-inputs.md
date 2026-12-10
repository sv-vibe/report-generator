# Separate legacy dashboard parsing from literal class identities

Existing CLI users select input worksheets by name or index and rely on MetricsReader trimming names and dropping numeric threshold rows. A structured input can legitimately name a class `0001` or `NA`. The v2 reader therefore preserves literal text and snapshots a validated MetricsTable. Dev and business builders share their calculators across both entry points so differences in reader policy stay at the input boundary.

The `dev` and `business` commands merge YAML overrides into bundled defaults, validate sheet names, metric directions and column mappings, and protect input and existing output paths. V2 additionally lets the developer report lay out coverage in columns or below the table. The business layout stays fixed.

[CLI and worksheet selection](../../report_generator/cli.py) · [Configuration](../../report_generator/config.py) · [Legacy reader](../../report_generator/core/reader.py) · [Structured inputs](../../report_generator/v2/metrics.py) · [API and CLI characterization](../../tests/test_legacy_characterization.py) · [Layout and input parity](../../tests/test_v2.py)
