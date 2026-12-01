# Indian Liver Patient Classification (PRCP-1007)

An educational tabular-classification project using the Indian Liver Patient Dataset (ILPD). The notebook performs exploratory data analysis, data validation, preprocessing, model comparison, hyperparameter tuning, and independent test-set evaluation.

> **Important healthcare disclaimer:** This project is for learning and experimentation only. It is not a medical device, diagnostic tool, or substitute for professional medical advice. Do not use its predictions to make clinical decisions.

## Project objectives

1. Prepare a complete exploratory data analysis (EDA) report.
2. Train and compare multiple classification algorithms.
3. Explain the modelling choices and feature contributions.
4. Compare models and recommend a candidate based on measured results.
5. Document data challenges and the techniques used to address them.

## Dataset

The supplied dataset contains 583 records and 11 columns: 10 predictor variables and one target variable. The CSV has no header row; the notebook assigns the column names.

| Column | Description |
|---|---|
| Age | Patient age |
| Gender | Patient gender |
| Total_Bilirubin | Total bilirubin |
| Direct_Bilirubin | Direct bilirubin |
| Alkaline_Phosphotase | Alkaline phosphatase |
| Alamine_Aminotransferase | Alanine aminotransferase |
| Aspartate_Aminotransferase | Aspartate aminotransferase |
| Total_Proteins | Total proteins |
| Albumin | Albumin |
| Albumin_and_Globulin_Ratio | Albumin/globulin ratio |
| Target | Class label |

**Target mapping used in the project brief:** `1 = liver disease`, `2 = no liver disease`.

The project brief reports 416 class-1 records, 167 class-2 records, 441 male records, and 142 female records. The notebook verifies counts from the CSV.

## Models

The notebook compares traditional classification algorithms and an ANN (feed-forward MLP):

- Logistic Regression
- Decision Tree
- Random Forest
- Extra Trees
- Support Vector Machine (RBF)
- K-Nearest Neighbors
- Gaussian Naive Bayes
- Gradient Boosting
- HistGradientBoosting
- Artificial Neural Network (MLPClassifier)

No CNN or image-classification architecture is used. This is a tabular dataset.

## Repository contents

```text
ILPD-Liver-Patient-Classification/
├── ILPD_Liver_Patient_Classification.ipynb
├── Indian_Liver_Patient_Dataset_ILPD.csv
├── README.md
├── requirements.txt
├── .gitignore
└── outputs/
    └── .gitkeep
```

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/ILPD-Liver-Patient-Classification.git
cd ILPD-Liver-Patient-Classification
```

### 2. Create and activate a virtual environment (recommended)

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `ILPD_Liver_Patient_Classification.ipynb` and run all cells from top to bottom. Keep the CSV in the same directory as the notebook. If the notebook refers to a different CSV filename, update `DATA_PATH` in the configuration cell to `Indian_Liver_Patient_Dataset_ILPD.csv`.

## Methodology and evaluation

- Data integrity checks include missing values, duplicate rows, data types, and target values.
- EDA includes class counts, feature distributions, boxplots, gender composition, and numeric correlations.
- Data is split into stratified training, validation, and test partitions.
- Imputation, encoding, and scaling are contained in scikit-learn pipelines to reduce data leakage.
- Hyperparameter search and repeated stratified cross-validation use training data only.
- Validation data is used for model selection.
- The held-out test partition is reserved for final evaluation.
- Metrics include accuracy, macro precision, macro recall, macro F1, weighted F1, class-wise metrics, and confusion matrices.

**Do not claim a model is best until you have run the notebook and reviewed the actual validation and test results.** Test results from a single small split are uncertain; cross-validation does not replace external validation.

## Results

Add your measured results after executing the notebook. A suggested summary:

| Model | Test accuracy | Macro precision | Macro recall | Macro F1 |
|---|---:|---:|---:|---:|
| Add measured result | | | | |

Do not enter estimated or invented scores.

## Limitations

- This is a relatively small historical dataset.
- The target classes are imbalanced.
- Exact duplicate rows can be identified, but there is no patient identifier to verify patient-level independence or repeated visits.
- Performance may vary across random splits and may not generalize to other populations or clinical settings.
- The dataset does not establish causal relationships between attributes and disease.

## Reproducibility

The notebook fixes random seeds for major split and model operations. Record your Python and package versions, and rerun the full notebook if dependencies change.

## Acknowledgements and source

The project brief identifies the dataset as the Indian Liver Patient Dataset and supplies this project archive link:

https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1007-LiverPatientPred.zip

Please verify the dataset's original source and applicable terms before redistributing it publicly.

## Author

Add your name, course/institution (if appropriate), and GitHub profile here.
