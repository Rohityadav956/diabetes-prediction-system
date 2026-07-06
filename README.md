# 🩺 Diabetes Prediction System

A machine learning project that predicts whether a patient is likely diabetic based on 8 key health parameters. Built and compared three classification models to find the best-performing approach.

## 📌 Overview

This project uses a dataset structured like the well-known **Pima Indians Diabetes Dataset** to train and evaluate multiple ML models for diabetes risk prediction. It includes full EDA, model comparison, and a real-time prediction interface.

## 🚀 Features

- 📊 Exploratory Data Analysis with correlation heatmaps
- 🤖 Trained & compared 3 models: Logistic Regression, Random Forest, SVM
- 📈 Evaluated using Accuracy, Precision, Recall, F1-Score, and ROC-AUC
- 🔮 Real-time prediction on new patient input
- 💾 Model persistence with saved `.pkl` files for reuse

## 🛠️ Tech Stack

- **Language:** Python 3
- **Libraries:** scikit-learn, pandas, numpy, matplotlib, seaborn, joblib
- **Environment:** Google Colab / Jupyter Notebook

## 📂 Project Structure

```
diabetes-prediction-system/
│
├── Diabetes_Prediction_System.ipynb   # Main notebook (all steps, run top to bottom)
├── diabetes.csv                        # Dataset
├── best_model.pkl                      # Saved trained model
├── scaler.pkl                          # Saved feature scaler
├── feature_names.pkl                   # Saved feature column order
├── correlation_heatmap.png             # EDA visualization
├── confusion_matrix.png                # Model evaluation visualization
├── model_comparison.csv                # Metrics for all 3 models
└── README.md
```

## 📊 Input Features

| Feature | Description |
|---|---|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose concentration (mg/dL) |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skinfold thickness (mm) |
| Insulin | 2-hour serum insulin (mu U/ml) |
| BMI | Body mass index |
| DiabetesPedigreeFunction | Genetic/family history risk score |
| Age | Age in years |

**Target:** `Outcome` (0 = No Diabetes, 1 = Diabetes)

## 📈 Results

| Model | Accuracy | F1-Score | ROC-AUC |
|---|---|---|---|
| **Logistic Regression** | **~82%** | **~0.77** | **~0.86** |
| SVM (RBF) | ~75% | ~0.69 | ~0.82 |
| Random Forest | ~75% | ~0.68 | ~0.81 |

Logistic Regression performed best, suggesting the underlying relationship between health metrics and diabetes risk is largely linear.

## ▶️ How to Run

1. Clone this repository or open `Diabetes_Prediction_System.ipynb` in Google Colab
2. Run all cells top to bottom:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn joblib
   ```
3. The notebook will generate the dataset, train models, and let you test predictions on new patient data by editing the `patient` dictionary in the final cell

## 🔮 Future Improvements

- Hyperparameter tuning with GridSearchCV
- Deploy as a Streamlit/Flask web app
- Handle missing/zero values in real clinical data
- Add k-fold cross-validation

## 📎 Note on Dataset

This project uses a synthetically generated dataset that mirrors the structure, ranges, and correlations of the real Pima Indians Diabetes Dataset — allowing the project to run fully offline. It can be swapped with the real Kaggle dataset (same column names) with no code changes.

## 👤 Author

**Rohit Yadav**
B.Tech AI & Data Science | GITM Gurugram
GitHub: [Rohityadav956](https://github.com/Rohityadav956)
