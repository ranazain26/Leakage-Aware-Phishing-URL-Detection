# Leakage-Aware Phishing URL Detection with HMAC-SHA256 Protection

This repository contains the executed notebook and outputs for an IEEE-paper study of phishing URL classification under domain leakage. The pipeline compares random URL splitting with domain-grouped splitting, evaluates four classifiers, measures the contribution of selected features, and uses purpose-separated HMAC-SHA256 keys for domain pseudonymization and model-artifact integrity checks.

## Study overview

The experiments use the balanced Kaggle [Phishing URL Detection Dataset](https://www.kaggle.com/datasets/prakashpugazhandhi/phishing-url-detection-dataset). The full dataset has **242,056 URLs** and 18 columns, with 121,028 samples per class and no duplicate rows. The audit reports 131,141 distinct domains and 24,084 repeated domains; URLs from repeated domains make up 55.77% of the dataset. There are 236 missing `tld` values and four missing `domain` values; the four rows without domains are omitted from domain-based processing.

The split audit illustrates why URL-level random splits can overstate generalization: **53.43%** of random-split test URLs have a domain represented in training, while the domain-grouped split has **0 shared domains (0%)**. Reported domain-split results therefore measure performance on websites not seen during training.

## Experimental results

### Domain-grouped cross-validation

Table 2 reports mean ± standard deviation across cross-validation folds:

| Model | F1 | Recall | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 0.8708 ± 0.0173 | 0.8469 ± 0.0351 | 0.9415 ± 0.0168 |
| Random Forest | 0.9420 ± 0.0080 | 0.9274 ± 0.0179 | 0.9825 ± 0.0103 |
| XGBoost | 0.9482 ± 0.0098 | 0.9336 ± 0.0208 | 0.9862 ± 0.0080 |
| Deep NN (MLP) | 0.9370 ± 0.0090 | 0.9214 ± 0.0175 | 0.9798 ± 0.0097 |

### Held-out test results

The following table compares the random and domain-grouped held-out test results from Table 3. Values are from the saved results (not recomputed from rounded scores).

| Model | Split | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---:|---:|---:|---:|---:|
| Logistic Regression | Random | 0.8812 | 0.9002 | 0.8576 | 0.8783 | 0.9451 |
| Logistic Regression | Domain | 0.8794 | 0.8969 | 0.8739 | 0.8852 | 0.9441 |
| Random Forest | Random | 0.9568 | 0.9633 | 0.9498 | 0.9565 | 0.9917 |
| Random Forest | Domain | 0.9494 | 0.9580 | 0.9464 | 0.9521 | 0.9874 |
| XGBoost | Random | 0.9622 | 0.9685 | 0.9555 | 0.9620 | 0.9935 |
| XGBoost | Domain | 0.9550 | 0.9643 | 0.9506 | 0.9574 | 0.9900 |
| Deep NN (MLP) | Random | 0.9495 | 0.9589 | 0.9391 | 0.9489 | 0.9888 |
| Deep NN (MLP) | Domain | 0.9377 | 0.9501 | 0.9318 | 0.9409 | 0.9828 |

### Feature ablations

Table 4 reports the change in domain-split F1 relative to each model's full-feature baseline. Removing `https_flag` reduced F1 by **4.3560, 3.2297, 2.9280, and 3.7938 percentage points** for Logistic Regression, Random Forest, XGBoost, and MLP, respectively. Removing `tld` reduced F1 by **0.4364, 0.9224, 1.1643, and 0.3691 points**, respectively.

| Model | Full F1 | F1 without `https_flag` | F1 drop (pp) | F1 without `tld` | F1 drop (pp) |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8852 | 0.8417 | 4.3560 | 0.8809 | 0.4364 |
| Random Forest | 0.9521 | 0.9198 | 3.2297 | 0.9429 | 0.9224 |
| XGBoost | 0.9574 | 0.9281 | 2.9280 | 0.9458 | 1.1643 |
| Deep NN (MLP) | 0.9409 | 0.9029 | 3.7938 | 0.9372 | 0.3691 |

### HMAC-SHA256 and artifact integrity

The recorded run pseudonymized 242,052 non-missing domains at **145,993 domains/second**. Signing all 11 generated artifacts took **364.7 ms** in total. The notebook reports all 11 clean artifacts verified before inference. A one-byte change to an XGBoost artifact was detected and blocked in **8.98 ms**; a modified manifest entry was also detected and blocked by the manifest signature check.

The HMAC master key is not stored in this repository. HMAC is a shared-secret integrity mechanism: validating the signature requires the same secret used to create it. The manifest is committed for provenance, but ignored model and dataset files must first be regenerated before their entries can be checked.

## Reproduction

1. Open the notebook in Google Colab using [this link](https://colab.research.google.com/github/ranazain26/Leakage-Aware-Phishing-URL-Detection/blob/main/Phishing_URL_Pipeline_Full_Run.ipynb).
2. In Colab, open **Secrets** (the key icon), add a long random secret named `HMAC_MASTER_KEY`, and enable notebook access. Keep the value private; do not put it in the notebook or Git.
3. Use a Colab runtime with a GPU for the notebook's full experiment. The executed notebook records Python 3.13.18 and TensorFlow 2.21.0. Its setup cell installs `kagglehub` and `xgboost`; the dataset is downloaded from Kaggle by `kagglehub`.
4. Confirm `QUICK_MODE = False` in the configuration cell, then choose **Runtime -> Restart and run all**. `QUICK_MODE = True` samples 30,000 rows and is only a quick dry run; its results will not match the tables in this repository.
5. The notebook writes the results to `outputs/`. Large model `.pkl`/`.keras` files and the `.csv.gz` snapshot are intentionally excluded from Git and are regenerated during a full run. The signed manifest is retained at `outputs/artifacts/manifest.hmac.json`.

For a compatible local environment, install the declared Python dependencies with:

```bash
python -m pip install -r requirements.txt
```

## Repository structure

```text
.
├── Phishing_URL_Pipeline_Full_Run.ipynb
├── requirements.txt
├── outputs/
│   ├── artifacts/
│   │   └── manifest.hmac.json
│   ├── figures/
│   └── tables/
└── .gitignore
```

`outputs/tables/` contains the CSV and LaTeX experiment tables, including the dataset audit, split-leakage check, cross-validation results, held-out test metrics, ablations, and cryptographic verification log. `outputs/figures/` contains the notebook's generated figures.

## Main result files

- `outputs/tables/dataset_audit.json`
- `outputs/tables/leakage_check.json`
- `outputs/tables/table2_cv.csv`
- `outputs/tables/table3_test.csv`
- `outputs/tables/table4_ablation.csv`
- `outputs/tables/table5_crypto.csv`
- `outputs/artifacts/manifest.hmac.json`
