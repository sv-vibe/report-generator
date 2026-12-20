# digital-report-generator

[English](./README.md) · [Русский](./README.ru.md) · **Latviešu**

Salīdziniet jauno modeli ar pašreizējo, izmantojot divas Excel darbgrāmatas. Režīmā `dev` skatiet abu modeļu rādītājus, salīdzinājumu un izslēgtās klases. Režīmā `business` skatiet mērķus un lēmumu par ieviešanu. Vispirms norādiet jauno modeli.

## Python ≥ 3.12

```bash
pip install digital-report-generator
# или в проект на uv
uv add digital-report-generator

generate-report dev model_new.xlsx model_prod.xlsx report_dev.xlsx
generate-report business model_new.xlsx model_prod.xlsx report_business.xlsx
python -m report_generator.cli dev model_new.xlsx model_prod.xlsx out.xlsx
```

Atlasiet lapu pēc nosaukuma (`name:1`) vai pozīcijas, skaitot no nulles (`index:0`). Ar `--config` mainiet atsevišķus iestatījumus. **Izmantojiet `--force` tikai tad, ja vēlaties aizstāt esošo pārskatu.**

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

Ievaddati un diagnostika

Pirmajā kolonnā ievietojiet klašu nosaukumus. Pēc atstarpju noņemšanas malās tiem jābūt unikāliem. Tukšas un skaitliskas vērtības, arī skaitļus teksta formātā, rīks uzskata par sliekšņiem un atmet. Ja trūkst klašu, pārbaudiet abas lapas un izslēgto klašu sarakstu. Biznesa pārskatā redzams piemēru skaits, slieksnis, precizitāte, pilnīgums un F1. Pirms lēmuma pārbaudiet kopsummas.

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

## Salīdzinājuma interpretācija

Katru modeli filtrē atsevišķi. Apmācības piemēru skaita kolonnas nosaukumā jābūt gan `train`, gan `пример`, bet vērtībām jābūt nenegatīviem veseliem skaitļiem. Ja kolonnas nav, programma brīdina un izlaiž šo filtru. Klase ar tieši `min_train_count` piemēriem atbilst prasībām. Ja tā atbilst vismaz vienam modelim, tā redzama abās lapās. Trūkstošos rezultātus apzīmē ar `NA`.

Rindā `Среднее` redzams pieejamo galīgo vērtību aritmētiskais vidējais bez svēršanas. Režīmā `dev` pārklājums parāda, cik klašu izmantots aprēķinā. No jaunā modeļa vērtības atņem pašreizējā modeļa vērtību tikai klasēm ar abiem rezultātiem. Pirms vidējo vērtību salīdzināšanas pārbaudiet izņēmumu lapu.

Lēmumu nosaka makro F1, abu mērķu sasniegušo klašu īpatsvars un klašu īpatsvars ar būtisku pārkāpumu. Ja trūkst datu, redzams `Недостаточно данных`. Pasliktinājums dod 0 punktus, vienāds rezultāts vai neliels uzlabojums — 1, bet uzlabojums, kas sasniedz slieksni, — 2. Ieviešanai vismaz vienā no trim kritērijiem jābūt 2 un nevienā nedrīkst būt 0.

| Iestatījums | Noklusējums |
|---|---|
| `min_train_count` | `20` |
| `degradation_threshold` | `0.05` |
| `business.target_perebrak` | `0.3` |
| `business.target_nedobrak` | `0.2` |
| `business.comparison_pct_threshold` | `5.0` |
| `business.verdict_score_threshold` | `0.05` |
| `sheet_names.verdict` | `Вердикт` |

## Python API v2

Pārejot no 0.7.x, klasē `DevReportBuilder` aizstājiet `compact_report_counts` ar `PresentationOptions(counts='below_table')`.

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

Izstrāde

```bash
unset UV_PROJECT_ENVIRONMENT
uv sync --locked
```

```bash
prek run --all-files                     # применить все исправления и проверки коммита
prek run --stage pre-push --all-files    # все проверки и тесты, без изменения файлов
```
