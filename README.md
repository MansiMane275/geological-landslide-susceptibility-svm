# Geological Landslide Susceptibility Classification Using Support Vector Machine (SVM)

## Project Overview

This project applies Machine Learning techniques to geological landslide susceptibility classification using a Support Vector Machine (SVM) algorithm.

The objective is to analyse geological observations and classify them into two categories using the target variable `class`:

- **0:** Non-landslide
- **1:** Landslide

The project follows a complete machine learning workflow, including data inspection, exploratory data analysis, preprocessing, model development, hyperparameter tuning, evaluation, and model interpretation.

## Project Objectives

- Analyse geological data and identify patterns associated with landslide classes.
- Perform Exploratory Data Analysis (EDA) using statistical and visual techniques.
- Prepare numerical and categorical features for machine learning.
- Develop an SVM classification pipeline.
- Evaluate model performance using classification metrics.
- Optimise SVM hyperparameters using RandomizedSearchCV.
- Understand feature contributions using permutation importance and SHAP.

## Dataset Information

| Description | Details |
|---|---|
| Dataset | `landslide_modelling_dataset_12409.csv` |
| Total records | 12,409 |
| Input predictors | 29 |
| Target column | `class` |
| Problem type | Binary Classification |
| Target classes | 0 and 1 |

The notebook loads the dataset from Google Colab:

`/content/landslide_modelling_dataset_12409.csv`

**Note:** The dataset file should be added separately to the repository if you have permission to redistribute it.

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- SHAP
- Joblib
- Jupyter Notebook / Google Colab

## Project Workflow

### 1. Data Loading and Inspection
- Load the geological dataset.
- Inspect dataset dimensions and data types.
- Generate descriptive statistics.
- Check missing values and duplicate records.
- Identify the target variable.

### 2. Exploratory Data Analysis

The notebook includes the following visual analysis:

1. Landslide class distribution
2. ECDF feature distribution comparison
3. Individual observation distribution using swarm plots
4. Geological feature density using hexbin plots
5. Violin plots
6. PCA-based two-dimensional projection
7. Spearman correlation ranking
8. KDE distribution analysis
9. Landslide rate across feature quantiles
10. Geological feature scatter plots

These visualisations help examine feature distributions, class separation, correlations, and potential predictive patterns.

### 3. Data Preprocessing

The project uses a Scikit-learn preprocessing pipeline.

**Numerical features**
- Missing value imputation using median.
- Feature scaling using StandardScaler.

**Categorical features**
- Missing value imputation using the most frequent value.
- One-hot encoding using OneHotEncoder.

A ColumnTransformer combines both preprocessing workflows.

### 4. Model Development

**Algorithm:** Support Vector Machine (SVM)

**Kernel:** Radial Basis Function (RBF)

The baseline model uses:

- C = 1.0
- gamma = scale
- random_state = 42

The model is integrated with preprocessing through a Scikit-learn Pipeline.

To manage training time, the notebook uses a maximum SVM training sample of 5,000 records while retaining the full held-out test set.

### 5. Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report
- ROC Curve
- ROC-AUC Score

The recorded ROC-AUC score in the notebook is:

**ROC-AUC: 0.9979**

This is the recorded result for the notebook's evaluation run, not a guarantee of performance on new geographical areas or unseen real-world data.

### 6. Cross-Validation and Hyperparameter Tuning

The project includes:

- StratifiedKFold
- Cross-validation
- Linear SVM and RBF SVM comparison
- RandomizedSearchCV
- Hyperparameter optimisation using C and gamma

The hyperparameter search uses a training subset and a lightweight two-fold cross-validation setup.

### 7. Model Interpretation

Two feature interpretation approaches are included:

- **Permutation Importance:** Measures the change in model performance when individual features are shuffled.
- **SHAP (Kernel SHAP):** Provides approximate feature contribution explanations for selected predictions.

SHAP is included as an optional computationally expensive analysis.

### 8. Model Saving and Prediction

The final tuned preprocessing-and-SVM pipeline is saved using Joblib:

`landslide_svm_pipeline.joblib`

The notebook also demonstrates predictions on five held-out observations.

## Model Performance

| Evaluation Metric | Recorded Result |
|---|---|
| ROC-AUC | 0.9979 |
| Accuracy | Refer to notebook output |
| Precision | Refer to notebook output |
| Recall | Refer to notebook output |
| F1-score | Refer to notebook output |

## Project Structure

```text
Geological-Landslide-SVM/
│
├── Geological_Landslide_SVM__Project.ipynb
├── landslide_modelling_dataset_12409.csv
├── landslide_svm_pipeline.joblib
├── README.md
└── requirements.txt
```

The dataset and saved model should be included only if available and suitable for redistribution.

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/MansiMane275/Geological-Landslide-SVM.git
```

### 2. Navigate to the project folder

```bash
cd Geological-Landslide-SVM
```

### 3. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy joblib jupyter shap
```

### 4. Run the notebook

```bash
jupyter notebook
```

Open `Geological_Landslide_SVM__Project.ipynb` and execute the cells.

Make sure the dataset path in the notebook matches the location of your CSV file. The optional SHAP section may require additional computation time.

## Key Learning Outcomes

- Practical implementation of Support Vector Machine classification.
- Handling numerical and categorical geological data.
- Building reusable machine learning pipelines.
- Applying dimensionality reduction using PCA.
- Performing model validation and hyperparameter tuning.
- Evaluating classification models using ROC-AUC and other metrics.
- Interpreting model behaviour using permutation importance and SHAP.
- Saving trained machine learning pipelines for future predictions.

## Future Scope

1. Integrate GIS technology for landslide susceptibility mapping.
2. Incorporate satellite imagery and remote sensing data.
3. Explore deep learning approaches for geological hazard classification.
4. Integrate IoT sensors for environmental monitoring.
5. Develop an interactive web-based landslide prediction dashboard.
6. Compare SVM with Random Forest and XGBoost.
7. Apply geographical and temporal validation to evaluate generalisation.

## Conclusion

This project demonstrates how Support Vector Machine classification can be applied to geological landslide susceptibility analysis.

The workflow combines exploratory data analysis, data preprocessing, machine learning, hyperparameter optimisation, performance evaluation, and model interpretation.

The project provides a foundation for further research into machine learning-based geological hazard assessment and potential disaster management applications.

**Disclaimer:** This project is intended for educational and research purposes. Its predictions should not be used as a substitute for professional geological surveys, official hazard assessments, or emergency management decisions.

---


Machine Learning | Data Science | Python | Geological Risk Analysis
