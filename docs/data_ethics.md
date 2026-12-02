# Data and ethics notes

## What data this project uses
- **Synthetic only.** Patients come from [Synthea](https://synthetichealth.github.io/synthea/), an open-source generator of fictional patient records (here: seed 42, 8,000 patients). No real patient, clinician or hospital data is used or included anywhere in this repository.
- **Fictional hospitals.** The 10 hospitals, their states and remoteness categories are invented (`data/mappings/hospitals.csv`) and assigned to patients by a hash of the patient ID. Any resemblance to a real hospital is coincidental. Because assignment is random, differences between hospitals in this dataset are noise by design.
- **Raw data is not committed**; only small processed summary tables are (`data/processed/`).

## What was deliberately left out
- Names, SSN, addresses and similar identifiers from the generator are not carried into the analysis.
- Race and ethnicity categories follow US census groups and cannot honestly be translated to Aboriginal and Torres Strait Islander status, so they are not used.
- **No screenshots or data from any real electronic medical record** are included. Mentions of Queensland's ieMR describe the author's own experience as a student nurse and are labelled as such.

## What the results can and cannot be used for
- The project demonstrates a benchmarking **method**; it makes no claim about any real hospital, clinician or patient group.
- Synthea models US (Massachusetts) clinical patterns, so the clinical content is not Australian. Only the labels and structure were adapted.
- A real implementation would need approval, de-identified or governed data, severity and comorbidity adjustment, and clinical interpretation of any flagged hospital. A flag would be a prompt for a conversation, never a judgement.

## Publication
The repository and the Tableau Public dashboard are public. Both contain synthetic data only.
