# Evaluation plan

## Question

How much processing time can we save on a school computer by reducing the number of trees, and how many phishing links might we miss as a result?

## Evidence from 27 November 2026

The reference notebook classified 2,206 of 2,286 examples correctly (96.50%). The run did not record domain grouping or processing time. The notebook also flagged a genuine school portal. Some inputs were filled with zero when measurements were unavailable. We will check whether the feature values affected that prediction.

## Proposed comparison

1. Check labels, remove duplicates and keep all addresses from each registrable domain together. Aim for 60% development data and 40% held-out test data.
2. Use the same URL features in training and prediction. Fit forests of 100, 50 and 25 trees. Select a smaller candidate using only development data.
3. Freeze both models before testing. Compare recall and F1 on the held-out set and review false alarms and missed phishing links.
4. On one school computer, time the same 500 valid addresses over five rounds, alternating model order. Measure from parsing until the message is ready.
5. Keep the smaller model only if median time falls by at least 15% and the losses in phishing recall and F1 are each at most one percentage point. Otherwise keep the 100-tree baseline.

## Data and reference implementation

- [Web Page Phishing Detection v3](https://doi.org/10.17632/c2gw7fy2j4.3) is the proposed primary dataset.
- [PhiUSIIL](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+website) is a supplementary check, subject to compatible labels and removal of overlapping domains.
- [Reference notebook](https://github.com/aster-fung/kaggle_phishing_webpage_classifier) documents the earlier feature and evaluation workflow.
