# Excess bed-days: healthcare problem one-pager

**Fictional data only. A demonstration of a method, not a finding about any real hospital.**

## The problem
A hospital's *average* length of stay cannot say whether a stay is longer than expected for **that patient's condition**: a cardiac ward may simply be treating sicker patients. Health services therefore compare observed with expected stay. NSW Health's Relative Stay Index tool, for example, "is expressed as excess or saved bed days", with an expected length of stay worked out for each individual record from five years of data, adjusted for casemix, age, sex and other factors. The Victorian Auditor-General's Office used the same kind of index to compare hospitals. (Both pages were read directly; see `references.md`.)

From the author's experience as a student nurse, the Queensland ieMR shows an individual patient's length of stay and an estimated date of discharge, but not whether the stay is longer than expected for the condition. That gap is what this project explores. (This is the author's observation, not a published finding.)

## Why I did it
To practise health data analytics end to end on fictional data, to test whether a simple benchmarking method can be trusted (not just displayed), and to design a dashboard a busy clinician could read on one screen.

## What I built
- **8,000 synthetic patients** (Synthea, seed 42), re-labelled with Australian terms and assigned to **10 fictional hospitals**; 2,182 stays from 2021 onward.
- For every stay, an **expected length of stay** from its peers (same diagnosis group and age band, leave-one-out mean) and an **O/E ratio** (observed / expected); hospital O/E = total observed days / total expected days.
- **30-day readmission** flags (excluding same-day continuations, deaths and incomplete follow-up).
- A **planted-excess self-test**: a known excess is added to one hospital, and the index is scored on how often it notices.
- SQL and Python for the analysis; **one Tableau Public dashboard** of five charts.

## What was measured
- **No fictional hospital is flagged** (highest O/E 1.15, flag line 1.18). Expected, because patients were assigned to hospitals at random.
- **Detection power:** an excess of +20% across a whole hospital was flagged in **48%** of simulations, +30% in **88%**, +10% in only **10%**. An excess confined to one diagnosis group was flagged at hospital level in only **3%** of simulations even at +40%. So "no flag" does **not** mean "no problem".
- **Readmissions:** 9.6% of eligible stays (204 of 2,130); **86%** of them were cancer patients, whose repeat admissions are likely planned treatment cycles.
- **Sensitivity checks:** excluding stays that ended in death changed a hospital's O/E by at most 0.015; excluding the longest 1% of stays by at most 0.067 (rank correlation with the main ranking 0.82, so the middle of the ranking shuffles). No version flagged any hospital.
- **Length-of-stay convention** checked against the Queensland Health admitted patient data manual (2026-27): same-day stays count as one patient day.

## What this does not show
Peers use diagnosis and age only (no severity, comorbidity or sex), so this is a **simplified** version of methods such as NSW's RSI. Synthea is US-modelled, so the clinical content is not Australian; only the labels and structure are. With 2,182 stays, many hospital-by-diagnosis cells are small. Nothing here is validated on real hospital data.

## Data and ethics
All data is synthetic. No real patient data, staff or hospital is used or included, and raw data is not committed. Names, addresses and race/ethnicity were not carried into the analysis.
