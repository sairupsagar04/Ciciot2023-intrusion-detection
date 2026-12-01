# CICIoT2023 Intrusion Detection

Binary classification of IoT network traffic — **Benign vs Attack** — using the
[CICIoT2023](https://www.unb.ca/cic/datasets/iotdataset-2023.html) dataset
(Canadian Institute for Cybersecurity, University of New Brunswick).

Four supervised machine-learning models are trained, tuned and compared:
**Decision Tree, Random Forest, SVM, and XGBoost**.

## Notebook

`CICIoT2023_Intrusion_Detection.ipynb` (Google Colab notebook) contains the
complete workflow:

1. **Exploratory data analysis** — dataset shape, column types, missing values
   (1 missing value, in `Srate`), duplicate check (0 found), feature
   distributions, Benign/Attack class distribution, and a correlation heatmap
   of the network flow features.
2. **Preprocessing** — the fine-grained attack labels (DDoS, DoS, Mirai,
   Recon, Spoofing, Web-based, BruteForce, BenignTraffic) are grouped into a
   binary target (`Benign` / `Attack`); constant features are dropped,
   infinities are converted to missing values, and a stratified 70/30
   train–test split is used. Each model is wrapped in a pipeline with median
   imputation and standard scaling.
3. **Baseline models** — Decision Tree, Random Forest, SVM and XGBoost,
   evaluated with accuracy, precision, recall, F1-score, macro F1,
   false-positive rate and ROC-AUC, plus an ROC curve comparison.
4. **Hyperparameter tuning** — `GridSearchCV` with 5-fold stratified
   cross-validation, scored on macro F1.
5. **Final model** — the model with the best cross-validation macro F1 is
   selected, saved with `joblib` as `final_intrusion_detection_model.pkl`,
   reloaded, and demonstrated on a single test record.

## Results (tuned models, held-out test set of 300 flows)

| Model         | Accuracy | Macro F1 | ROC-AUC |
|---------------|----------|----------|---------|
| Decision Tree | 0.98     | 0.7449   | 0.7449  |
| Random Forest | 0.99     | 0.8611   | 0.9918  |
| SVM           | 0.96     | 0.7396   | 0.9887  |
| XGBoost       | 0.99     | 0.8308   | 0.9915  |

The final model selected by best cross-validation macro F1 (0.8237) was the
**Decision Tree**.

## Dataset

The notebook was run on a 1,000-row sample of CICIoT2023 (47 columns: 46 flow
features + label). The CSV is **not included** in this repository — when the
first cell runs in Colab it prompts you to upload the dataset file
(the sample used was named `real_cic_iot_1000.csv`).

Note: the sample is heavily imbalanced — the 300-row test split contains only
6 benign flows against 294 attack flows — which is why macro F1, rather than
accuracy alone, is used as the primary metric. See the notebook's
*Limitations and Future Improvements* section.

## Requirements

```
pip install -r requirements.txt
```

- pandas, numpy, matplotlib, seaborn
- scikit-learn, xgboost, joblib

## How to run

Open the notebook in Google Colab (or Jupyter), run the cells in order, and
upload the CICIoT2023 CSV when prompted by the first cell.
