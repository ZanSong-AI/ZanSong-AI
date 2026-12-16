# Mortality prediction using the first 24 hours of an ICU stay

**MIMIC-IV** · 65K first ICU stays among adults · Five models · Best ROC-AUC of 0.92

How well can measurements from the first day in intensive care distinguish patients at higher and lower risk of death? I used the first 24 hours as the observation window and defined the outcome separately.

## Building one record per stay

I used admission and event tables to define each stay's starting point and observation window. I summarized physiological measurements, lab results, neurological assessments, and patterns of missing data into one feature record per stay.

I split the data by patient and used cross-validation to compare five models, including a multilayer perceptron. Keeping patients separate across splits helped prevent information about the same person from leaking into evaluation.

## Interpreting the result

The strongest ROC-AUC was **0.92**. I also evaluated calibration because the two measures answer different questions.

| Measure | Question |
| --- | --- |
| Ranking | Does the model generally assign higher scores to patients who experience the outcome? |
| Calibration | Among patients assigned a similar probability, how often does the outcome actually occur? |

The models showed a trade-off between ranking and calibration. That distinction matters when deciding whether to use a score to order cases by risk or to estimate an absolute probability.
