# PhishGuard Training and Evaluation

Run date: 2026-12-01 14:31 UTC

## Dataset audit

Loaded the UCI PhiUSIIL CSV with pandas. The source CSV had **235,795 rows and 56 columns**. UCI describes 54 features; the CSV has those 54 non-target features plus `FILENAME` and `label` (56 total columns).

- Rows before dropping missing URL/label values: 235,795
- Rows after dropping missing URL/label values: 235,795
- Exact duplicate URL rows removed before splitting: 425
- Legitimate (`label=1`) rows checked: 134,850
- Legitimate URLs starting with `http(s)://www.`: 100.00%
- Legitimate URLs with an empty parsed path: 100.00%
- Legitimate URLs with only `/` as path: 0.00%
- Legitimate URLs with a non-root path: 0.00%

The raw legitimate URLs in this dataset all start with `www.` and have an empty path. The path/`www` augmentation is therefore applied **only to the training partition**; the test URLs remain unchanged. This addresses those dataset artifacts for training, but does not make the test set an external or future-time sample.

## Protocol

- Data source: UCI PhiUSIIL CSV at `PhiUSIIL_Phishing_URL_Dataset.csv`.
- Label convention: 0 = phishing; 1 = legitimate.
- Exact URL duplicates are dropped before the split; 235,370 unique labeled rows remain.
- Stratified split: 188,296 train / 47,074 test (20% test), random_state=42.
- URL feature vectors are built from the same raw URL-only extractor used by the app. No page content or live destination requests are used.
- Logistic Regression is standardized; Decision Tree and Random Forest use their stated defaults/configuration in `train_model.py`.
- All models use the same split, with training-only URL augmentation. Precision/recall/F1 and confusion matrices use test rows unchanged.

Class counts after split:

- Train: phishing 80,416; legitimate 107,880.
- Test: phishing 20,104; legitimate 26,970.

## Model comparison

| Model | Accuracy | ROC AUC | Macro F1 | Weighted F1 |
|---|---:|---:|---:|---:|
| Random Forest | 0.9763 | 0.9940 | 0.9757 | 0.9762 |
| Logistic Regression | 0.9675 | 0.9940 | 0.9664 | 0.9673 |
| Decision Tree | 0.9817 | 0.9825 | 0.9812 | 0.9816 |
| Random Forest without IsHTTPS | 0.8661 | 0.9160 | 0.8641 | 0.8665 |

Per-class test metrics:

### Random Forest

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| phishing | 0.9974 | 0.9471 | 0.9716 | 20,104 |
| legitimate | 0.9620 | 0.9981 | 0.9797 | 26,970 |

Confusion matrix (rows = actual, columns = predicted; order `[phishing, legitimate]`):

```text
[[19040, 1064], [50, 26920]]
```

### Logistic Regression

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| phishing | 0.9971 | 0.9266 | 0.9605 | 20,104 |
| legitimate | 0.9480 | 0.9980 | 0.9723 | 26,970 |

Confusion matrix (rows = actual, columns = predicted; order `[phishing, legitimate]`):

```text
[[18628, 1476], [55, 26915]]
```

### Decision Tree

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| phishing | 0.9955 | 0.9615 | 0.9782 | 20,104 |
| legitimate | 0.9720 | 0.9968 | 0.9842 | 26,970 |

Confusion matrix (rows = actual, columns = predicted; order `[phishing, legitimate]`):

```text
[[19329, 775], [87, 26883]]
```

### Random Forest without IsHTTPS

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| phishing | 0.8249 | 0.8715 | 0.8476 | 20,104 |
| legitimate | 0.9000 | 0.8621 | 0.8807 | 26,970 |

Confusion matrix (rows = actual, columns = predicted; order `[phishing, legitimate]`):

```text
[[17520, 2584], [3718, 23252]]
```

## IsHTTPS ablation

The Random Forest was retrained on the same split and same augmented training URLs after removing only `IsHTTPS`. This is an ablation, not a causal claim about HTTPS or a feature-selection procedure.

- Full-feature Random Forest accuracy: 0.9763; ROC AUC: 0.9940.
- Without `IsHTTPS` accuracy: 0.8661; ROC AUC: 0.9160.

Random Forest feature importances (full feature model):

| Rank | Feature | Importance |
|---:|---|---:|
| 1 | `IsHTTPS` | 0.3638 |
| 2 | `CharContinuationRate` | 0.1162 |
| 3 | `NoOfDegitsInURL` | 0.0745 |
| 4 | `PathLength` | 0.0726 |
| 5 | `DegitRatioInURL` | 0.0651 |
| 6 | `DomainLength` | 0.0520 |
| 7 | `NoOfSubDomain` | 0.0451 |
| 8 | `NoOfDots` | 0.0422 |
| 9 | `URLLength` | 0.0404 |
| 10 | `NoOfPathSegments` | 0.0324 |

## Small unseen raw-URL challenge sample

A deterministic stratified sample of 40 URLs (20 per class) was drawn from the untouched held-out test partition. Exact URL strings were removed from the training partition before fitting, and the sampled predictions are recorded in `UNSEEN_URL_EVALUATION.csv`. These are real URL strings from the UCI dataset, but this sample is nested in the same source and split as the main test results; it is **not** a newly collected external or time-separated benchmark. A fresh labeled external set is still needed to support real-world generalization claims.

- Challenge sample correct: 40/40 (100.00%).
- Challenge confusion matrix (rows = actual, columns = predicted; order `[phishing, legitimate]`):

```text
[[20, 0], [0, 20]]
```

## Holistic scoring behavior checks

The holistic layer combines fixed source weights (ML 55%, VirusTotal 30%, WHOIS 10%, DNS 5%), renormalizes available sources, and has escalation overrides. There is no labeled historical scan dataset to validate those weights as predictive. The following controlled scenarios check implementation behavior only; they are not a holistic accuracy estimate or empirical validation.

| Scenario | Expected | Result | Score | Sources used | Check |
|---|---|---|---:|---|---|
| All sources available; low risk | legitimate | legitimate | 6.50% | ml, virustotal, whois, dns | PASS |
| Only ML available; elevated risk | phishing | phishing | 80.00% | ml | PASS |
| Three malicious VT engines trigger escalation | phishing | phishing | 95.00% | ml, virustotal, whois, dns | PASS |
| Unavailable enrichment is excluded | legitimate | legitimate | 34.62% | ml, whois | PASS |
| Typosquat rule triggers escalation | phishing | phishing | 90.00% | ml | PASS |

## Scope and limitations

`/api/scan` computes lexical features from the submitted string and does not fetch the destination. That claim does **not** apply to `/api/enrich`: it performs DNS lookups, WHOIS requests, and VirusTotal API calls; the VirusTotal helper submits a URL when no report exists. Those actions disclose the queried domain/URL to the relevant infrastructure. The browser also triggers enrichment separately from the instant model scan.

This evaluation does not establish safety, calibration, or performance on current phishing campaigns. Metrics describe the specified random, source-dataset split only. Future evaluation should use a time-separated, externally labeled URL set and validated holistic outcomes.

Dataset citation: Prasad, A. & Chandra, S. (2024). *PhiUSIIL Phishing URL (Website)*. UCI Machine Learning Repository. https://doi.org/10.1016/j.cose.2023.103545. CC BY 4.0.
