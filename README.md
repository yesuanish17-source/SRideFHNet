# SRideFHNet — Reproducibility Repository

This repository contains a Colab-ready implementation based on the user's supplied SRideFHNet notebook and the supplied 252,000-row dataset schema.

## Published-paper reference results

The file `published_results_reference.csv` records the values supplied for Table 1 of the paper. These are **reported reference values**, not values hard-coded into the training/evaluation pipeline.

| Model | Accuracy (%) | Precision (%) | Recall (%) | F1-score (%) | ROC-AUC (%) | PR-AUC (%) |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 59.61 | 16.85 | 58.08 | 26.13 | 62.29 | 18.42 |
| Random Forest | 62.98 | 19.54 | 64.49 | 29.99 | 68.42 | 25.98 |
| Decision Tree | 26.02 | 13.53 | 93.07 | 23.63 | 58.61 | 17.28 |
| **SRideFHNet** | **88.14** | **51.18** | **77.67** | **61.71** | **88.58** | **53.10** |

## Repository contents

- `SRideFHNet_reproducibility.ipynb` — notebook with data loading, preprocessing, SRideFHNet training, baseline training, validation-threshold selection, and test evaluation.
- `published_results_reference.csv` — published Table 1 reference values supplied by the author.
- `requirements.txt` — Python dependencies.

## Dataset

The notebook expects a CSV file containing these columns:

`Id, income, age, experience, married, house_ownership, car_ownership, profession, city, state, current_job_years, current_house_years, risk_flag`

The supplied dataset was inspected as 252,000 rows × 13 columns, with 221,004 records for class 0 and 30,996 records for class 1, and no missing values in the inspected copy.

**Do not upload the dataset publicly unless its licence and redistribution permissions allow it.** In Google Colab, run the notebook and upload your authorized CSV when prompted.

## Run in Google Colab

1. Open `SRideFHNet_reproducibility.ipynb` in GitHub.
2. Select **Open in Colab** (or upload the notebook to Colab).
3. Run cells from top to bottom.
4. When prompted, upload the original CSV.
5. The notebook prints computed baseline and SRideFHNet test metrics and saves result files.

## Experimental protocol implemented

- Random seed: 42
- Split: stratified 70% training, 15% validation, 15% test
- Preprocessing: median imputation + standard scaling for numeric variables; most-frequent imputation + one-hot encoding for categorical variables
- Reference-based normalization and Mahalanobis distance
- LeNet feature extraction and adaptive fusion
- SMOTE applied to the training representation only
- RideNN and Siamese branches
- Final classifier trained with AdamW and validation-loss early stopping
- ROA-style parameter refinement and validation-only threshold selection
- Metrics computed from test predictions: Accuracy, Precision, Recall, F1-score, ROC-AUC, and PR-AUC

## Important reproducibility note

The notebook computes metrics from the current run. It does **not** force the model to output the published table values. Differences can occur because of software versions, hardware, nondeterministic GPU operations, and implementation/runtime differences. Do not describe the published values as reproduced until a clean run produces matching values under the same split and evaluation protocol.

The baseline models are trained and evaluated in the notebook using the same train/validation/test partitions. Their newly computed values are saved separately from the published reference table.

## Code availability statement for the manuscript

After creating the public repository, replace the placeholder with its actual URL:

> **Code Availability:** The implementation of the SRideFHNet framework and the scripts used for the experimental evaluation are available at: [INSERT PUBLIC GITHUB REPOSITORY URL].
