# Water Quality and Anomaly Monitoring System

A Data Mining and Warehousing mini-project that screens water samples for predicted potability and statistically unusual measurements. It uses the Water Potability dataset, WEKA screenshots from the submitted report, and a reproducible Python workflow.

> **Important:** This is an educational screening project, not a drinking-water certification tool. A model prediction or statistical outlier does not establish that water is safe or unsafe. Use accredited laboratory testing and applicable BIS/WHO standards for real decisions.

## Project features
- Missing-value inspection and median imputation for numeric predictors.
- Exploratory plots for potability, pH, turbidity, and solids.
- J48-style Decision Tree, Naive Bayes, and Random Forest classification.
- Stratified 10-fold cross-validation with accuracy, precision, recall, F1, ROC-AUC, and confusion matrices.
- IQR-based anomaly flags for pH, Solids, Conductivity, and Turbidity.
- WEKA screenshots extracted from the submitted project report.

## Dataset
The project report identifies the Kaggle **Water Potability** dataset by Aditya Kadiwal (3,276 records, 9 input attributes, and `Potability`). Download `water_potability.csv` from:

- https://www.kaggle.com/datasets/adityakadiwal/water-potability

Place the downloaded CSV at `data/water_potability.csv`. The dataset is not bundled in this archive because the source file could not be retrieved in this build environment; the original source link is provided rather than fabricating or altering data. The report notes dataset versions can vary, so verify row and column counts after download.

Expected columns: `ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, `Turbidity`, `Potability`.

## Quick start
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python src/run_analysis.py
```

Or open `notebooks/water_quality_analysis.ipynb` in Jupyter and run all cells.

## Folder structure
```text
├── data/                  # Put water_potability.csv here
├── notebooks/             # End-to-end analysis notebook
├── reports/               # Original submitted DOCX report
├── results/               # Generated charts, metrics, anomaly flags
├── screenshots/weka/      # WEKA screenshots extracted from report
├── src/run_analysis.py    # Reproducible Python workflow
├── requirements.txt
└── README.md
```

## Results from the submitted report
The report records stratified 10-fold WEKA results: J48 accuracy 63.31%, Naive Bayes 62.33%, and Random Forest 66.88%. For the positive class (`Potability = 1`), the reported Random Forest precision is 0.638, recall 0.348, F-measure 0.451, and ROC area 0.687. IQR flagged-value counts in the report are pH 46, Solids 47, Conductivity 11, and Turbidity 19. These are report values, not guaranteed to be reproduced exactly by the Python pipeline.

## Citation / attribution
Dataset: Aditya Kadiwal, *Water Potability Dataset*, Kaggle. See the dataset page above. WEKA: University of Waikato, https://www.cs.waikato.ac.nz/ml/weka/.
