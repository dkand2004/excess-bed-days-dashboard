# Excess Bed-Days Dashboard

**Is this patient's hospital stay longer than expected for patients like them?**
A dashboard built on fictional data, and a test of whether its method can actually spot a problem.

> **Fictional data only.** This project demonstrates a *method*. It says nothing about real hospitals, patients or clinicians. Patients are assigned to 10 invented hospitals at random, so differences between hospitals are noise by design. One-page summary: [`docs/one_page_summary.md`](docs/one_page_summary.md).

**New to terms like "O/E ratio", "excess bed-days" or "separation"? Start with the [Glossary](#glossary).** Jump to: [In plain words](#in-plain-words) · [Dashboard](#the-dashboard) · [What I found](#what-i-found) · [Glossary](#glossary) · [How to run](#how-to-run)

**Live dashboard:** [Tableau Public](https://public.tableau.com/app/profile/dreshti.kandpal/viz/ExcessBed-DaysDashboardsyntheticdata/Dashboard1)

[![Excess Bed-Days Dashboard (synthetic data)](tableau/dashboard.png)](https://public.tableau.com/app/profile/dreshti.kandpal/viz/ExcessBed-DaysDashboardsyntheticdata/Dashboard1)

*Click the image to open the live dashboard.*

## Why I built this
As a student nurse who has used a hospital electronic medical record, I noticed that it shows how long a patient has stayed but not whether that is long for their condition. This project is my attempt to explore that gap. I had three aims:
1. **Practise the whole workflow of health data analytics** (from raw records to a published dashboard) in SQL, Python and Tableau, using fictional data so that no real patient is ever at risk.
2. **Find out whether a simple benchmarking method can be trusted,** by testing it, not just displaying it.
3. **Design a dashboard a busy clinician could read on one screen,** with few controls and one accent colour, because dense clinical screens full of tabs, buttons and colour codes are hard to use.

## In plain words
Hospitals keep track of how long patients stay. But an average length of stay can mislead: a cardiac ward may stay longer simply because its patients are sicker. A fairer question is **"is this stay longer than expected for patients like this one?"**

I built a dashboard that answers it. For every stay it works out how long similar patients (same type of diagnosis, same age group) usually stay, and compares. The extra days add up to **"excess bed-days"** for each hospital. Then I did something just as important: I **tested whether the method can really find a problem**, by deliberately making one fictional hospital keep patients longer and counting how often the dashboard noticed.

**The short answer:** it reliably notices a large, hospital-wide problem, but it misses smaller ones, and it almost never notices a problem confined to one type of patient. So a quiet dashboard does **not** prove that everything is fine.

## Why this matters
Australian health services compare actual with expected stay. NSW Health's Relative Stay Index tool, for example, "is expressed as excess or saved bed days", with an expected stay worked out for each individual record from five years of data, adjusted for casemix, age, sex and other factors. The Victorian Auditor-General's Office used the same kind of index to compare hospitals. (Both pages were read directly; see [`docs/references.md`](docs/references.md).) From my experience as a student nurse, Queensland's ieMR shows a patient's length of stay and an estimated date of discharge, but not whether the stay is longer than expected for their condition. That is my observation, not a published finding, and it is the gap I explored.

## What I did
1. **Generated fictional patients** with Synthea (an open-source generator): 8,000 patients, seed 42, and kept the 2,182 hospital stays from 2021 onward.
2. **Gave them an Australian layer:** 10 invented hospitals across states and remoteness types, Australian terms such as "separation".
3. **Worked out an expected stay** for each stay from its peers, and an **O/E ratio** (observed days ÷ expected days).
4. **Flagged 30-day readmissions** (a return to hospital within 1 to 30 days).
5. **Built one dashboard** of five charts in Tableau Public.
6. **Tested the method** by planting a known excess in one hospital, 2,000 times for each setting.
7. **Checked the method's choices** (for example, what happens if deaths or the very longest stays are left out).

### How the number works (made-up example)
Four similar patients stayed 2, 3, 4 and 7 days. For the 7-day patient, the *other three* averaged 3 days, so the **expected stay is 3 days**, the **excess is 4 days** and the **O/E ratio is 2.33**. For the 3-day patient the others averaged 4.33 days, so the excess is -1.33. Each stay is compared only with its peers, never with itself, and the excess days add up to zero within every peer group. A hospital's O/E is its total observed days divided by its total expected days: 1.00 means "as expected", 1.20 means "20% longer than expected".

## The dashboard
| Chart | The question it answers |
|---|---|
| 1. Hospital O/E dot plot | Is any hospital well above what its mix of patients predicts? |
| 2. Hospital × diagnosis heatmap | Where within a hospital do stays run longer than expected? |
| 3. Monthly admissions and separations | How busy is each month? |
| 4. Readmissions by diagnosis group | Where do 30-day readmissions come from? |
| 5. Planted-excess detection | How big a problem can this dashboard actually catch? |

Design rules: one screen, no tabs, few controls, one accent colour, and every number shows how many stays it rests on.

## What I found
*(All on fictional data, so these are demonstrations of the method, not findings about hospitals.)*
1. **No hospital stood out.** The highest hospital O/E was 1.15; the flag line was 1.18. That is what you expect when patients are assigned to hospitals at random.
2. **How big a problem can it catch?** When one hospital's stays were lengthened across the board, the dashboard noticed a **+10%** excess **10%** of the time, **+20%** about **48%**, **+30%** about **88%** and **+40%** about **99%**. Put simply, a hospital-wide excess needs to be roughly 25 to 30% before it is reliably caught.
3. **Problems in one patient group are almost invisible.** An excess confined to cardiovascular patients was flagged at hospital level only **3%** of the time even at **+40%**, and about **24%** of the time when looking at hospital × diagnosis. Each of those cells holds few stays.
4. **Readmissions:** 9.6% of eligible stays (204 of 2,130) were followed by a readmission within 30 days. **86%** of those were cancer patients, whose repeat admissions are likely planned treatment cycles. There was no consistent link between a longer stay and a readmission.
5. **The choices did not change the main picture.** Leaving out stays that ended in death (33 stays) moved a hospital's O/E by at most 0.015. Leaving out the longest 1% (17 stays over 26 days) moved it by at most 0.067 and shuffled the middle of the ranking a little (rank correlation 0.82). No version flagged any hospital.
6. **The length-of-stay rule matches the Queensland manual:** the day of separation is not counted, and a same-day stay counts as one patient day (QHAPDC Manual 2026-27, section 3.8.1).

## What this does and does not tell you
- It shows **how an excess-bed-days method works and how big a problem it can catch**. It does not tell you anything about a real hospital.
- It uses only **diagnosis group and age** to define peers. Real methods such as NSW's adjust for many more factors (severity, other conditions, sex, urgency and more), so mine is a **simplified version**.
- Synthea models US patients, so the clinical content is not Australian. Only the labels and structure are.
- There are only 2,182 stays, so many hospital × diagnosis cells are small, and planned and unplanned readmissions cannot be separated in synthetic data.
- Nothing here has been validated on real hospital data.

## Glossary
| Term | Meaning |
|---|---|
| **Length of stay (LOS)** | Days in hospital: separation date minus admission date. A same-day stay counts as one day |
| **Separation** | The end of a hospital stay (discharge, transfer or death) |
| **Expected length of stay** | The average stay of similar patients (same diagnosis group and age band), leaving the patient in question out |
| **Peer group** | Patients with the same diagnosis group and age band. A group needs at least 10 stays to be used |
| **O/E ratio** | Observed ÷ expected. 1.00 = as expected; 1.20 = 20% longer than expected |
| **Excess bed-days** | Actual days minus expected days, added up per hospital. Positive means longer than expected |
| **Leave-one-out** | A stay is not allowed to help set its own benchmark |
| **30-day readmission** | A return to hospital 1 to 30 days after leaving. Same-day continuations, deaths and incomplete follow-up are excluded |
| **Planned pathway** | Repeat admissions for treatment cycles (here, cancer). They are kept in the data but flagged |
| **Flag line** | The O/E value above which a hospital is flagged: 1.18 for hospitals, 1.47 for hospital × diagnosis cells. Set so that a false alarm anywhere has a 5% chance when nothing is wrong |
| **Planted-excess test** | Deliberately lengthening one hospital's stays by a known amount to count how often the index notices |
| **Case mix** | The mix of conditions (and ages) a hospital treats |
| **Synthetic data / Synthea** | Invented patients made by an open-source generator. No real person |
| **ieMR** | Queensland's integrated electronic medical record |
| **Tableau Public** | A free tool for publishing interactive charts online |

## Data, privacy and ethics
- **All data is synthetic** ([Synthea](https://synthetichealth.github.io/synthea/)) with a fictional hospital layer. No real patient, clinician or hospital data is used or included. See [`docs/data_ethics.md`](docs/data_ethics.md).
- Names, SSN, addresses and race/ethnicity were not carried into the analysis. Race categories follow US census groups and cannot honestly be translated to Aboriginal and Torres Strait Islander status.
- Raw data is not committed; small processed tables in `data/processed/` are.
- **How it was built:** I used Claude (Anthropic's AI) as a coding and drafting assistant. I made the design decisions and checked the results.

---
## For technical readers

### Method choices (and why)
Details in [`docs/metric_definitions.md`](docs/metric_definitions.md), [`docs/how_it_works.md`](docs/how_it_works.md) and [`docs/planted_excess_test.md`](docs/planted_excess_test.md).
- **Mean, not median,** as the benchmark: stay lengths are skewed, and a median makes almost every group look as if it has excess days.
- **Leave-one-out** expected stay; **O/E** (observed/expected) as a standard benchmarking form; hospital O/E = sum observed ÷ sum expected.
- **Minimum 10 stays per peer group** (20 per hospital × diagnosis cell), otherwise not scored.
- **Planted-excess test** (seed 42, 2,000 repeats per setting) calibrates the flag lines: the flag is the 95th percentile of the highest hospital O/E when nothing is planted.
- SQL and pandas calculations of O/E agree to within 0.0005.

### How to run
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
Checked on a fresh clone on 3 December 2026: step 3 reproduced every committed table (one cell differs only in the sign of a zero, `-0.0` against `0.0`). Synthea's latest release is used, so exact numbers could differ from the published dashboard if Synthea changes.

### Repo structure
| Folder | Purpose |
|---|---|
| `sql/` | Numbered SQL: expected length of stay, readmissions |
| `src/` | Data build, SQL runner, export, planted-excess test and sensitivity checks |
| `data/processed/` | Small cleaned tables used by Tableau |
| `data/mappings/` | Fictional hospitals and diagnosis groups |
| `tableau/` | Dashboard screenshot |
| `docs/` | One-page summary, clinical context, metric definitions, ethics, references, teaching guide, build plan |

## Licence
MIT, see [LICENSE](LICENSE).
