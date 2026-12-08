# Explainable Phishing URL Detection Using Machine Learning

**Dataset-bias audit · Domain-disjoint evaluation · URL-scheme normalization**

**Authors:** Sagnik Maiti · Nit Parmar

## Executive Summary

The headline of this study is **not** "high accuracy"—it is the sharp gap between **same-source performance** and **cross-source generalization**.

| Diagnostic / Model | Metric | Score | Context | 
| ----- | ----- | ----- | ----- | 
| **PhiUSIIL Shortcut Rule** | Accuracy | **99.56%** | One-rule diagnostic (`bare HTTPS www homepage`); *not* a trained detector | 
| **Exp 2: Character SGD (Full URL)** | External F1 | **69.59%** | Primary validation-selected model (Val F1: `97.22%`, threshold: `0.2116`) | 
| **Exp 2: Character SGD (No Scheme)** | External F1 | **89.75%** | Highest observed external F1 (**exploratory**; Val F1: `95.32%`, threshold: `0.3874`) | 

> **Important Methodological Note:** The `89.75%` external F1 result is **exploratory** because six model/representation configurations were compared on the same external PhishTank cohort. Confirmatory claims require evaluation on a third, untouched dataset.

## Motivation & Research Questions

URL strings contain useful lexical signals, but dataset collection patterns can easily be mistaken for general phishing behavior. A model can achieve near-perfect scores on one benchmark and fail when deployed on URLs from a different source.

This project investigates four core research questions:

* **RQ1:** What dataset-format shortcut can explain unusually high same-source scores?

* **RQ2:** How well do URL-only models transfer to unseen registered domains and a separate source?

* **RQ3:** Does removing the leading URL scheme (`http://`, `https://`) change cross-source performance?

* **RQ4:** What types of false alarms and missed phishing URLs remain?

## Datasets

Three datasets serve three strictly separated roles. Raw dataset CSVs are **not** redistributed in this repository.

| Dataset | Role | Raw Rows | Class Breakdown | Label Convention | Deduplicated Rows | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **PhiUSIIL (UCI)** \[1\] | Bias audit only | `235,795` | `134,850` legitimate · `100,945` phishing | `0` = phishing, `1` = legitimate | — | 
| **PhishFusion** \[2\] | Train / Val / Internal Test | `105,752` | `52,995` benign · `52,757` phishing | `0` = benign, `1` = phishing | `105,588` | 
| **PhishTank** \[2\] | External Test Cohort | `93,788` | `51,453` benign · `42,335` phishing | `0` = benign, `1` = phishing | `93,781` | 

After removing all registered domains overlapping with PhishFusion, the final **unseen external PhishTank cohort** consists of **`42,200` URLs across `30,073` registered domains**.

## Dataset Bias Audit (PhiUSIIL)

On the PhiUSIIL dataset, legitimate URLs follow an unusually uniform bare-homepage format:

* **Legitimate URLs matching bare `https://www.<domain>` homepage:** `100.00%`

* **Phishing URLs matching bare `https://www.<domain>` homepage:** `1.029%`

Applying a single deterministic heuristic (*"bare HTTPS www homepage = legitimate; otherwise = phishing"*) yields:

* **Accuracy:** `99.56%`

* **Phishing Precision:** `100.00%`

* **Phishing Recall:** `98.97%`

* **Phishing F1:** `99.48%`

This confirms why near-perfect same-source accuracy can reflect source formatting artifacts rather than generalizable phishing detection \[1\]\[3\].

## Methodology & Leakage Prevention

```
[01 Clean URLs] ──▶ [02 Group Domains] ──▶ [03 Split Data] ──▶ [04 Freeze Threshold] ──▶ [05 Evaluate]
 Normalize &         Extract registered     Domain-disjoint     Maximize phishing F1      Internal Test +
 deduplicate         domain locally         Train/Val/Test      on Validation ONLY        Unseen PhishTank

```

* **Zero Leakage Guarantee:** `0` registered-domain overlap between Train, Validation, and Internal Test; `0` registered-domain overlap between PhishFusion and the final PhishTank external cohort.

* **No External Tuning:** Decision thresholds are frozen strictly on the validation split prior to internal and external evaluation.

### Features & Candidate Models

All models operate strictly on the **URL string** (excluding webpage HTML, page title, DNS, WHOIS, IP reputation, TLS certificates, and browser behavior).

* **40 Engineered Lexical Features:**

  * *URL structure:* length, path segments, query count, fragments

  * *Host structure:* hostname length, labels, subdomains, TLD length

  * *Character patterns:* digits, dots, hyphens, `@`, `%`, Shannon entropy

  * *Risk indicators:* suspicious keywords, IP host, punycode, URL shorteners

  * *Protocol signals:* HTTP/HTTPS flags, port, user-info

* **Model Families:**

  1. **Logistic Regression** — Linear classifier on numeric lexical features

  2. **Random Forest** — Nonlinear tree ensemble on numeric lexical features

  3. **Character n-gram SGD** — TF-IDF character n-grams with logistic loss

## Experimental Results

### Experiment 1: Initial Cross-Source Transfer Gap

*PhishFusion split: `69,652` train · `15,633` validation · `20,303` internal test.*

| Model | External Phishing F1 | Notes | 
| ----- | ----- | ----- | 
| Logistic Regression | `36.60%` | Lexical features | 
| Random Forest | `59.03%` | Lexical features | 
| **Character n-gram SGD** | **`51.98%`** | Validation-selected (`98.03%` Val F1 → `51.98%` External F1) | 

### Experiment 2A: Balanced Domain-Disjoint Split

Twenty candidate splits were compared strictly on target partition sizes and class prevalence (never on model performance):

* **Train:** `66,824` URLs (`50.64%` phishing)

* **Validation:** `17,876` URLs (`48.79%` phishing)

* **Internal Test:** `20,888` URLs (`48.11%` phishing)

### Experiment 2B: URL-Scheme Normalization Ablation

| Model Configuration | Internal Test F1 | External F1 | Transfer Gap | Role | 
| ----- | ----- | ----- | ----- | ----- | 
| Logistic Regression — Full URL | `96.7%` | `48.9%` | `-47.8 pts` | Ablation | 
| Logistic Regression — Scheme Removed | `86.9%` | `59.6%` | `-27.3 pts` | Ablation | 
| Random Forest — Full URL | `96.0%` | `74.2%` | `-21.8 pts` | Ablation | 
| Random Forest — Scheme Removed | `93.4%` | `71.1%` | `-22.3 pts` | Ablation | 
| **Character SGD — Full URL** | **`96.6%`** | **`69.6%`** (`69.59%`) | **`-27.0 pts`** | **Primary (Val-Selected)** | 
| **Character SGD — Scheme Removed** | **`95.8%`** | **`89.8%`** (`89.75%`) | **`-6.0 pts`** | **Exploratory (Peak)** | 

## Error Analysis & Baseline Comparison

Evaluated on the `42,200` external PhishTank URLs for the exploratory **Scheme-Removed Character SGD** model (counted against dataset labels, not live website verification):

### Confusion Matrix

| Actual \\ Predicted | Predicted Benign | Predicted Phishing | 
| ----- | ----- | ----- | 
| **Actual Benign** | `14,383` (TN) | `4,463` (FP) | 
| **Actual Phishing** | `708` (FN) | `22,646` (TP) | 

* **Accuracy:** `87.75%` · **Phishing Recall:** `96.97%` · **Phishing Precision:** `83.54%`

### Majority-Class Baseline vs. Exploratory Model

Because phishing is the majority class in the external cohort (`55.34%`), an always-phishing baseline achieves `100%` recall with zero discriminative power:

| Metric | Majority-Class Baseline | Scheme-Removed SGD (Exploratory) | 
| ----- | ----- | ----- | 
| **Accuracy** | `55.34%` | **`87.75%`** | 
| **Phishing Recall** | `100.00%` | `96.97%` | 
| **Balanced Accuracy** | `50.00%` | **`86.64%`** | 
| **ROC-AUC** | `0.5000` | **`0.9519`** | 
| **Matthews Correlation (MCC)** | `0.000` | **`0.760`** | 

## Explainability

Impurity-based feature importances (`feature_importances_`) from the Experiment 1 Random Forest show that **protocol indicators account for `49.2%` of total importance**:

| Feature | Importance | 
| ----- | ----- | 
| `is_http` | **`26.05%`** | 
| `is_https` | **`23.15%`** | 
| `url_length` | `5.12%` | 
| `path_segment_count` | `4.69%` | 
| `slash_count` | `4.61%` | 
| `url_special_count` | `4.12%` | 
| `url_entropy` | `3.86%` | 
| `dot_count` | `3.48%` | 

Strong protocol dependence likely encodes dataset collection differences rather than causal phishing signals. Note that removing the URL scheme alters URL length, character counts, and character n-grams in addition to protocol flags.

## Limitations & Next Research Steps

### Limitations

* **URL-only scope:** No webpage HTML, DNS, WHOIS, TLS certificates, or live browser behavior.

* **Benchmark vs. live traffic:** PhishTank is a benchmark cohort, not a random sample of live internet traffic.

* **Label staleness:** Live URL status changes over time; collection practices differ across sources.

* **Post-selection bias:** The `89.75%` external F1 emerged after inspecting six configurations on the same external cohort.

### Next Steps

1. Confirm URL-scheme normalization on a **third untouched dataset**.

2. Introduce **temporal validation** and independent live label verification.

3. **Calibrate probabilities** and tune decision thresholds using operational error costs.

4. Evaluate **DNS, page, and certificate signals** as separate feature families.

## Repository Structure

```
├── notebooks/
│   └── phishing_url_detection.ipynb        # Executed submission notebook (audit + Exp 1 & 2)
├── outputs/
│   ├── ablation_evaluation_results.csv     # Experiment 2B model & scheme-removal metrics
│   ├── majority_baseline_results.csv       # Majority-class baseline comparison
│   ├── external_predictions.csv            # External PhishTank predictions
│   └── external_misclassified_urls.csv     # False positives and false negatives
└── README.md

```

## References

1. **Prasad, A. & Chandra, S. (2024).** *PhiUSIIL Phishing URL (Website) Dataset.* UCI Machine Learning Repository. <https://doi.org/10.1016/j.cose.2023.103545>

2. **aI-area.** *PhishDetecting — Dataset Notes.* Raw-URL schema, label encoding, PhishFusion and PhishTank cohort documentation. <https://github.com/aI-area/PhishDetecting/blob/main/dataset/README.md>

3. **Sosa, M. (2026).** *Phishing Detector Adversarial Robustness.* Independent analysis of PhiUSIIL homepage shortcut and cross-dataset transfer. <https://github.com/mikedsosa/phishing-detector-adversarial-robustness>