# Clinical context

## What is missing from a plain "average stay" number
An average length of stay (LOS) hides a lot. A cardiac ward with a long average stay may simply be treating sicker patients. The useful question is: **is this stay longer than expected for patients like this one?** This project answers it by comparing each stay with its peers (same diagnosis category and age band) and summing the difference as **excess bed-days**.

Health services use the same idea. NSW Health's Relative Stay Index tool expresses a hospital's stay as "excess or saved bed days", with an expected stay for each record adjusted for casemix, age, sex and other factors; the Victorian Auditor-General's Office used a relative stay index to compare hospitals. Both pages were read directly; see [`references.md`](references.md) for what each says and how this project differs.

## Where communication fits in (author's observation)
From the author's experience as a student nurse, Queensland's ieMR shows an individual patient's length of stay and an estimated date of discharge, but not whether the stay is longer than expected for the patient's condition. This is an observation, not a published finding, and it is the gap that motivated the project.

## What this dashboard is, and is not
- **Is:** a demonstration of a benchmarking method on synthetic data, with design choices explained (leave-one-out mean, O/E ratio, minimum peer-group size) and a self-test that shows how large a problem it can detect.
- **Is not:** a finding about real hospitals. Patients in this dataset were assigned to fictional hospitals at random, so differences between hospitals are noise by design.
- Cancer readmissions are retained but flagged as likely planned treatment cycles.

## Design principles
One screen, no tabs, few controls, colour reserved for what needs attention (informed by the author's experience of dense clinical systems).
