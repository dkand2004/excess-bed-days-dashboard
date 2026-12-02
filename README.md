# Excess Bed-Days Dashboard: EMR Analytics

A plain average length of stay cannot say whether a patient's hospital stay is longer than expected for patients like them. This project answers that question with a method and then tests the method. Using 2,182 **synthetic** hospital stays (Synthea patients, re-labelled with Australian terms across 10 fictional hospitals), I compute an **expected length of stay** from each stay's peers (same diagnosis group and age band), an **observed/expected ratio** and **excess bed-days** in SQL and Python, show them on a Tableau Public dashboard, and check by planting a known excess in one hospital how big a problem the index can actually detect. It is a demonstration of a method on fictional data and says nothing about real hospitals. One-page summary: [`docs/one_page_summary.md`](docs/one_page_summary.md).

**Live dashboard:** [Tableau Public](https://public.tableau.com/app/profile/dreshti.kandpal/viz/ExcessBed-DaysDashboardsyntheticdata/Dashboard1)

> **Synthetic data.** This project demonstrates a *method*. It says nothing about real hospitals. Patients are assigned to 10 fictional hospitals at random, so differences between hospitals are noise by design.

## The healthcare problem
An average length of stay hides a lot: a cardiac ward may stay longer simply because its patients are sicker. A fairer question is **"is this stay longer than expected for patients like this one?"** In an electronic medical record such as Queensland's ieMR, a patient's length of stay is visible, but whether it is longer than expected for their condition is not. This project adds that comparison and, importantly, tests whether the comparison can actually detect a problem. See [`docs/clinical_context.md`](docs/clinical_context.md).

## What it does
1. Generates synthetic patients (Synthea) and re-labels them with Australian hospital terms (fictional hospitals, separation, remoteness).
2. Computes, for every stay, the **expected length of stay** from its peers (same diagnosis group and age band, leave-one-out) and the **O/E ratio** (observed / expected).
3. Flags 30-day readmissions (excluding same-day continuations, deaths and incomplete follow-up).
4. **Validates itself:** plants a known excess in one hospital and measures how often the index detects it.
5. Presents five charts on one Tableau Public dashboard.

## Key results (synthetic data, so a demonstration, not findings)
- **2,182 stays** (2021 onward), 10 fictional hospitals. No hospital exceeds the flag line (highest O/E 1.15, flag at 1.18), as expected when assignment is random.
- **Detection power:** a hospital-wide excess needs roughly **+25 to 30%** to be caught reliably (+20% was caught in 48% of simulations, +30% in 88%); an excess confined to one diagnosis group is almost never caught at hospital level (3% at +40%). So "no flag" does not mean "no problem".
- **Readmissions:** about 9.6% overall, 86% of them in cancer (likely planned treatment cycles). No consistent link between stay length and readmission.

## The dashboard
[![Excess Bed-Days Dashboard (synthetic data)](tableau/dashboard.png)](https://public.tableau.com/app/profile/dreshti.kandpal/viz/ExcessBed-DaysDashboardsyntheticdata/Dashboard1)

*Click the image to open the live dashboard on Tableau Public.*

| Chart | Question |
|---|---|
| 1. Hospital O/E dot plot | Is any hospital well above what its case-mix predicts? |
| 2. Hospital x diagnosis heatmap | Where within hospitals do stays run longer than expected? |
| 3. Monthly admissions and separations | How busy is each month? |
| 4. Readmissions by diagnosis group | Where do 30-day readmissions come from? |
| 5. Planted-excess detection | How big a problem can this dashboard catch? |

Design rules: one screen, no tabs, few controls, one accent colour, and every number shows how many stays it rests on.

## Method choices (and why)
Details in [`docs/metric_definitions.md`](docs/metric_definitions.md) and [`docs/how_it_works.md`](docs/how_it_works.md).
- **Mean, not median**, as the benchmark (stay lengths are skewed; a median makes almost every group look like it has excess days).
- **Leave-one-out**: a stay does not help set its own benchmark.
- **O/E ratio** (observed / expected), a standard benchmarking form.
- **Minimum 10 stays per peer group** (20 per hospital x diagnosis cell), otherwise not scored.
- **Planted-excess test** to calibrate the flag lines (1.18 for hospitals, 1.47 for cells).

## Data, privacy and ethics
- **All data is synthetic** ([Synthea](https://synthetichealth.github.io/synthea/)) with a fictional hospital layer. No real patient data is used or included.
- Names, SSN, addresses and race/ethnicity are not carried into the analysis. Race categories follow US census groups and cannot honestly be translated to Aboriginal and Torres Strait Islander status.
- Synthea is US-modelled, so the clinical content is not Australian. Only the labels and structure are.
- Raw data is not committed; small processed tables in `data/processed/` are.

## Limitations
- Peers use diagnosis group and age only (no severity, comorbidity or sex).
- Hospital differences are random by design.
- Planned and unplanned readmissions cannot be separated in synthetic data.
- Only 2,182 stays, so cells are small.
- The method is a **simplified version** of approaches used in practice (for example NSW Health's Relative Stay Index, which adjusts for many more variables). Some sources were read; the official AIHW/METEOR length-of-stay definition is still to be confirmed. See [`docs/references.md`](docs/references.md).

## Repo structure
| Folder | Purpose |
|---|---|
| `sql/` | Numbered SQL: expected length of stay, readmissions |
| `src/` | Data build, SQL runner, export and the planted-excess test |
| `data/processed/` | Small cleaned tables used by Tableau |
| `data/mappings/` | Fictional hospitals and diagnosis groups |
| `tableau/` | Dashboard screenshot and link |
| `docs/` | Clinical context, metric definitions, ethics, teaching guide, build plan |

## How to run
**Quick check (about 1 minute, no Java, no Synthea).** The small processed tables are committed, so you can re-run the sensitivity analysis on them:
```bash
pip install -r requirements.txt
python src/sensitivity_checks.py     # recomputes every hospital's O/E from data/processed/stay_level.csv and checks the base case matches hospital_summary.csv
```

**Full rebuild from raw synthetic data.** Needs Python 3.10+ and Java (for Synthea).
```bash
pip install -r requirements.txt
cp .env.example .env                 # only local paths; this project needs no API keys
```
1. Generate synthetic data (seed 42, 8,000 patients; download the Synthea jar from its GitHub releases):
```bash
java -jar synthea-with-dependencies.jar -s 42 -p 8000 --exporter.csv.export=true --exporter.fhir.export=false --exporter.csv.included_files=patients.csv,encounters.csv,conditions.csv,organizations.csv,providers.csv --exporter.baseDirectory=./synthea_out
```
2. Copy the five CSVs from `synthea_out/csv/` into `data/raw/` (raw data is not committed).
3. Run the pipeline (about 10 seconds):
```bash
python src/australianise.py
python src/run_sql.py sql/01_expected_los.sql
python src/run_sql.py sql/02_readmissions.sql
python src/export_tables.py          # writes data/processed/*.csv and runs sanity checks
python src/planted_excess_test.py    # the planted-excess self-test
python src/sensitivity_checks.py
```
Checked on a fresh clone on 3 December 2026: steps 3 reproduced every committed table (one cell differs only in the sign of a zero, `-0.0` against `0.0`). Synthea's latest release is used, so exact numbers could differ from the published dashboard if Synthea changes.

## Licence
MIT, see [LICENSE](LICENSE).
