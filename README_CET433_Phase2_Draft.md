# Insider Threat and User Behavior Analytics from Logs

**Course:** CET433\
**Project:** Project 8\
**Phase:** Phase 2\
**Dataset:** CERT Insider Threat Dataset, release r4.2

## Project Overview

This project explores daily user-behavior features for insider-threat
triage. It prepares user-day records, evaluates supervised and
anomaly-detection models, explains model predictions, checks
feature-distribution drift, and produces an analyst-oriented watchlist.

The system is a decision-support prototype. An alert is a request for
human review, not proof of misconduct.

## Scope and Data Restrictions

-   Use CERT Insider Threat **r4.2 only**.
-   `psychometric.csv` is excluded.
-   LDAP-derived predictors are excluded.
-   URLs contained in `http.csv` are not visited.
-   Phase 1 is submitted and frozen; Phase 2 work is kept separate.
-   No LSTM or stretch implementation is included.

## Features

The models use these four daily features:

1.  `after_hours_logons`
2.  `usb_connections`
3.  `file_copies`
4.  `email_volume`

User and date identifiers are retained for grouping, auditing, and
reporting, but are excluded from the model predictor matrix.

## Methodology

1.  Prepare daily user-behavior features and construct a complete
    user-day panel.
2.  Create chronological Train, Validation, and Test partitions with
    purging.
3.  Fit preprocessing steps using training data only.
4.  Compare:
    -   Random Forest
    -   Isolation Forest
    -   Local Outlier Factor (LOF) in novelty mode
5.  Select operating thresholds using Validation only.
6.  Evaluate the selected operating points on the held-out Test
    partition.
7.  Apply SHAP to explain Random Forest predictions.
8.  Calculate PSI to assess marginal feature-distribution drift.
9.  Audit positive days with all four features equal to zero.
10. Generate ranked analyst watchlists and a demonstration prediction.

## Data Split

  Partition         Rows   Positive labels   Negative labels
  ------------ --------- ----------------- -----------------
  Train          291,811             1,073           290,738
  Validation      82,381               270            82,111
  Test            90,152               239            89,913

The split is chronological:

-   Train: 2010-01-02 to 2010-10-31
-   Validation: 2010-11-01 to 2011-01-31
-   Test: 2011-02-01 to 2011-05-17

Purging removed 310 positive days. These records were excluded from the
split rather than relabelled as negative.

## Model Results

### Validation

  Model                Precision     Recall         F1
  ------------------ ----------- ---------- ----------
  Random Forest         0.151515   0.092593   0.114943
  Isolation Forest             0          0          0
  LOF                   1.000000   0.003704   0.007380

LOF's validation precision is based on a single alert and should not be
interpreted as robust performance.

### Held-out Test

  Model                Precision     Recall         F1   Alerts
  ------------------ ----------- ---------- ---------- --------
  Random Forest         0.138889   0.104603   0.119332      180
  Isolation Forest             0          0          0        0
  LOF                          0          0          0        0

Random Forest was selected for the demonstration. On Test, it detected
25 of 239 positive days and missed 214. Its results are weak and must be
presented transparently.

Under the stated relative cost assumption (false-positive cost = 1,
false-negative cost = 10), Random Forest's Test cost was 2,295 compared
with 2,390 for the no-alert baseline.

## Explainability and Drift

Mean absolute SHAP importance on the balanced explanation sample:

  Feature                Mean absolute SHAP
  -------------------- --------------------
  usb_connections                   0.19883
  email_volume                      0.14243
  file_copies                       0.05728
  after_hours_logons                0.01199

Train-versus-Test PSI:

  Feature                     PSI
  -------------------- ----------
  after_hours_logons     0.000000
  usb_connections        0.001369
  file_copies            0.000677
  email_volume           0.000439

SHAP describes model behavior; it does not establish causality or
intent. Low PSI does not guarantee future model performance.

## Important Limitations and Ethical Use

-   A label of `0` means the day was not labelled as an insider incident
    day; it does not prove benign behavior.
-   Alerts are triage indicators, not evidence of misconduct.
-   Human review and corroboration are required before any consequential
    decision.
-   The Random Forest has low recall and misses most positive Test days.
-   False positives can create unnecessary investigation burden and
    reputational harm.
-   The four-feature representation cannot distinguish all zero-activity
    positive days from zero-activity negative days.

## Reproducibility

The executed Phase 2 notebook and its saved outputs are part of the
project work. The corrected split archive contains `train.csv`,
`validation.csv`, and `test.csv`. The output archive contains model
artifacts, comparison tables, watchlists, PSI, cost-sensitivity results,
and a run summary.

**Before publishing this repository, complete these repository-specific
items:**

-   [ ] Confirm the final directory tree and update this README with the
    actual paths.
-   [ ] Add the exact dataset access/licence note required by the
    course.
-   [ ] Add verified setup and execution instructions for the notebook.
-   [ ] Confirm that no restricted or unnecessary raw data is committed.
-   [ ] Add team member names/IDs and contribution information if
    required.
-   [ ] Add the final report and approved demo evidence if required by
    the rubric.

## Repository Structure

> Replace this section with the verified repository tree before
> submission. Do not publish guessed paths.

``` text
<repository-root>/
├── <verified notebook path>
├── <verified source/scripts path>
├── <verified outputs path>
├── <verified reports path>
└── README.md
```
