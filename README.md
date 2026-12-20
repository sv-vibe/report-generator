# digital-report-generator

**English** · [Русский](./README.ru.md) · [Latviešu](./README.lv.md)

Compare a candidate model against production using two Excel workbooks. Use `dev` for per-model metrics, comparisons and exclusions. Use `business` for targets and the release decision. Supply the candidate first.

## Python ≥ 3.12

```bash
pip install digital-report-generator
# или в проект на uv
uv add digital-report-generator

generate-report dev model_new.xlsx model_prod.xlsx report_dev.xlsx
generate-report business model_new.xlsx model_prod.xlsx report_business.xlsx
python -m report_generator.cli dev model_new.xlsx model_prod.xlsx out.xlsx
```

Choose the sheet by name (`name:1`) or zero-based position (`index:0`). Use `--config` for partial overrides. **Use `--force` only to replace an existing report.**

```bash
# Имя листа, включая числовое имя; индекс начинается с нуля
 generate-report dev new.xlsx prod.xlsx out.xlsx --sheet1 name:1 --sheet2 index:0
# Частичное переопределение конфигурации
 generate-report --config custom.yaml business new.xlsx prod.xlsx out.xlsx
# Явное разрешение заменить существующий отчёт
 generate-report dev new.xlsx prod.xlsx out.xlsx --force
# Детерминированные примеры в выбранных файлах
 python create_test_data.py samples/new.xlsx samples/prod.xlsx
```

## Input and diagnostics

Put class names in the first column. Names must be unique after trimming whitespace. Blank and numeric names, including numeric strings, are treated as thresholds and dropped. If classes are missing, check both sheets and the exclusion list. The business report includes counts, confidence, precision, recall and F1. Review the class totals before using the decision.

```python
from report_generator.config import Config
from report_generator.v2 import DevReportBuilder, PresentationOptions, read_metrics_table

new = read_metrics_table('model_new.xlsx')
prod = read_metrics_table('model_prod.xlsx')
DevReportBuilder(
    new,
    prod,
    Config.load(),
    presentation=PresentationOptions(counts='below_table'),
).build('report_dev.xlsx')
```

## Read the comparison

Each model is filtered independently. The training count column must contain both `train` and `пример` in its name and hold nonnegative integers. Without that column the tool warns and skips this filter. A class with exactly `min_train_count` examples qualifies. If it qualifies for either model, it appears in both sheets. Missing results are shown as `NA`.

The row `Среднее` is the unweighted mean of available finite values. In `dev`, coverage shows how many eligible classes contributed. Differences are candidate minus production, using only eligible classes with both values. Check the exclusions sheet before comparing averages.

The verdict uses macro F1, the share of classes meeting both targets and the share with a major violation. Missing required data gives `Недостаточно данных`. A decline scores 0, equality or a small improvement scores 1, and an improvement meeting the threshold scores 2. Release requires at least one 2 and no 0 across the three criteria.

| Setting | Default |
|---|---|
| `min_train_count` | `20` |
| `degradation_threshold` | `0.05` |
| `business.target_perebrak` | `0.3` |
| `business.target_nedobrak` | `0.2` |
| `business.comparison_pct_threshold` | `5.0` |
| `business.verdict_score_threshold` | `0.05` |
| `sheet_names.verdict` | `Вердикт` |

## Python API v2

When migrating from 0.7.x, replace `compact_report_counts` with `PresentationOptions(counts='below_table')` in `DevReportBuilder`.

```python
from pathlib import Path

from report_generator.v2 import build_report_pair

issues = build_report_pair(
    Path('model_new.xlsx'),
    Path('model_prod.xlsx'),
    Path('report_dev.xlsx'),
    Path('report_business.xlsx'),
)
```

```python
from pathlib import Path
from shutil import copyfile

from report_generator.v2 import staged_outputs

outputs = [Path('report_dev.xlsx'), Path('report_business.xlsx')]
with staged_outputs(outputs, inputs=['model_new.xlsx', 'model_prod.xlsx']) as staged:
    for path, stage in zip(outputs, staged, strict=True):
        copyfile(Path('scratch') / path.name, stage)
```

## Development

```bash
unset UV_PROJECT_ENVIRONMENT
uv sync --locked
```

```bash
prek run --all-files                     # применить все исправления и проверки коммита
prek run --stage pre-push --all-files    # все проверки и тесты, без изменения файлов
```
