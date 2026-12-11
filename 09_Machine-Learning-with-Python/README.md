# 🌧️ Rainfall Prediction Classifier (Australian Weather)

A machine learning classification project built in Python using `scikit-learn` to predict whether it will rain today in the Melbourne region (`Melbourne`, `MelbourneAirport`, and `Watsonia`) based on historical weather observations from the Australian Bureau of Meteorology.

## 📌 Overview

This project walks through an end-to-end supervised learning workflow:

* **Data Cleaning & Leakage Prevention:** Handling missing values and reframing the target variable (`RainTomorrow` → `RainToday`, `RainToday` → `RainYesterday`) so the model predicts today's rainfall using observations up to and including yesterday.

* **Regional Filtering & Feature Engineering:** Narrowing the dataset to three nearby Melbourne-area weather stations (`7,557` observations) and engineering a `Season` feature (`Summer`, `Autumn`, `Winter`, `Spring`) from `Date`.

* **Preprocessing Pipeline:** Scaling numerical features with `StandardScaler` and encoding categorical features with `OneHotEncoder` inside a `ColumnTransformer`.

* **Model Training & Tuning:** Optimizing both a `RandomForestClassifier` and a `LogisticRegression` classifier using `GridSearchCV` with 5-fold `StratifiedKFold` cross-validation.

* **Evaluation:** Comparing model performance using accuracy, precision, recall, F1-score, confusion matrices, and feature importances.

## 📊 Dataset

* **Source:** Australian Government Bureau of Meteorology (via Kaggle's *Weather Dataset Rattle Package* / IBM Skills Network `weatherAUS-2.csv`)

* **Timeframe:** 2008 – 2017

* **Raw Size:** `145,460` rows × `23` columns

* **After Dropping Missing Values:** `56,420` rows

* **After Filtering to Melbourne Region:** `7,557` rows (`Melbourne`, `MelbourneAirport`, `Watsonia`)

* **Class Distribution (`RainToday`):**

  * `No`: `5,766` (~76.3%)

  * `Yes`: `1,791` (~23.7%)

## 🛠️ Tech Stack

* **Python 3**

* `pandas` & `numpy` — data manipulation

* `scikit-learn` — preprocessing (`StandardScaler`, `OneHotEncoder`, `ColumnTransformer`), pipelines, `StratifiedKFold`, `GridSearchCV`, `RandomForestClassifier`, `LogisticRegression`, and evaluation metrics

* `matplotlib` & `seaborn` — confusion matrices and feature importance visualizations

## 📈 Results Summary

Both models were evaluated on a stratified 20% test split (`1,512` samples: `1,154` `No`, `358` `Yes`):

| Model | Test Accuracy | Precision (`Yes`) | Recall / TPR (`Yes`) | F1-Score (`Yes`) |
| ----- | ----- | ----- | ----- | ----- |
| **Random Forest Classifier** | 0.84 (84%) | 0.74 | 0.51 (51.1%) | 0.60 |
| **Logistic Regression** | 0.83 (83%) | 0.69 | 0.51 (51.4%) | 0.59 |

* **Best Random Forest Parameters:** `n_estimators=100`, `max_depth=None`, `min_samples_split=5` (5-fold CV score: `0.85`)

* **Top Predictive Features (Random Forest):** `Humidity3pm`, `Pressure3pm`, `Pressure9am`, and `Sunshine`

* **Key Takeaway:** While both models reach 83–84% overall accuracy, the class imbalance (~24% rainy days) keeps the True Positive Rate around 51% for predicting rain.

## 🚀 Getting Started

1. Clone or download this repository containing `FinalProject_AUSWeather.ipynb`.

2. Install the required dependencies:

   ```bash
   pip install numpy pandas matplotlib scikit-learn seaborn
   ```

3. Open `FinalProject_AUSWeather.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run all cells.

## 📁 Project Structure

```text
├── FinalProject_AUSWeather.ipynb   # Main analysis, preprocessing, modeling, and evaluation notebook
└── README.md                       # Project documentation
```

## 🎓 Course Context

**IBM Data Science Professional Certificate**  
**Course:** Machine Learning with Python (`ML0101EN`)  
**Final Project:** Building a Rainfall Prediction Classifier

* Data Exploration, Leakage Prevention & Feature Engineering

* Classifier Pipelines & Hyperparameter Optimization with `GridSearchCV`

* Model Evaluation & Comparison (`RandomForestClassifier` vs. `LogisticRegression`)

## 📚 Data Source

The Australian weather dataset (`weatherAUS-2.csv`) is loaded from the IBM Skills Network course environment:

* **Dataset:** [Australian Weather Dataset (IBM Skills Network)](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/_0eYOqji3unP1tDNKWZMjg/weatherAUS-2.csv)

* **Original Sources:** [Australian Bureau of Meteorology](http://www.bom.gov.au/climate/dwo/) and [Kaggle Weather Dataset Rattle Package](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package/)

The project and learning materials are provided as part of the IBM Skills Network course.

## 👤 Author

**Mohtashim Usmani**  
BS FinTech Student | Data Science & Machine Learning Learner

* **GitHub:** [@MohtashimUsmani](https://github.com/MohtashimUsmani)

* **LinkedIn:** [@Mohtashim Usmani](https://www.linkedin.com/in/mohtashim-usmani/)

* **LinkedIn:** Mohtashim Usmani

## 🙏 Acknowledgments

Originally developed as part of the IBM Machine Learning curriculum (authored by Jeff Grossman and Abhishek Gagneja).
