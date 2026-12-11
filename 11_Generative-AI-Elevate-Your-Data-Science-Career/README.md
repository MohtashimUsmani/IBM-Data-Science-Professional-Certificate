# 🚗 Used Car Price Prediction Using Generative AI (Ford Cars)

A data science regression project using Generative AI-assisted Python workflows to clean used Ford car sales data, perform exploratory data analysis (EDA), visualize pricing patterns, and build regression models to predict optimum car quotation prices (`price` in USD).

## 📌 Overview

Acting as a Data Scientist for a used car dealer specializing in Ford vehicles, this project covers an end-to-end regression workflow tested in a JupyterLite environment:

* **Data Cleaning:** Replacing blank entries with `NaN`, imputing missing values in `tax` with the column mean, and removing duplicate rows.
* **Exploratory Data Analysis & Visualization:** Identifying top features correlated with `price`, counting vehicle sales by `fuelType`, analyzing price outliers across `transmission` types with box plots, and plotting `mpg` vs. `price` regression trends.
* **Model Development & Evaluation:** Comparing single-variable and multi-variable `LinearRegression`, 2nd-degree `PolynomialFeatures` pipelines, and `Ridge` regression models using $R^2$ and Mean Squared Error (MSE) on an 80/20 train-test split.
* **Hyperparameter Tuning (Lab Scope):** Performing 4-fold Grid Search cross-validation on `Ridge` regression across `alpha` values `{0.01, 0.1, 1, 10, 100}`.

## 📊 Dataset

* **Source:** Kaggle *Ford Car Pricing Dataset* (CC0: Public Domain), modified and hosted on IBM Skills Network (`used_car_price_analysis.csv`)
* **Target Variable:** `price` (Car price in USD)
* **Features (`9` columns):** `model`, `year`, `transmission` (`Automatic`, `Manual`, `Semi-Auto`), `mileage`, `fuelType` (`Petrol`, `Diesel`, `Hybrid`, `Electric`, `Other`), `tax` (USD), `mpg`, `engineSize`, `price`
* **Sales Count by `fuelType` (after cleaning):**
  * `Petrol`: `12,081`
  * `Diesel`: `5,706`
  * `Hybrid`: `22`
  * `Electric`: `2`
  * `Other`: `1`

## 🛠️ Tech Stack

* **Python 3** (JupyterLite / Pyodide)
* `pandas` & `numpy` — data cleaning, imputation, and correlation analysis
* `matplotlib` & `seaborn` — box plots and regression plots
* `scikit-learn` — `train_test_split`, `StandardScaler`, `PolynomialFeatures`, `Pipeline`, `LinearRegression`, `Ridge`, `r2_score`, and `mean_squared_error`
* **Generative AI:** IBM watsonx AI Classroom (`GPT-5.6 Luna`) for code generation

## 📈 Key Findings & Results

### Top 5 Features Correlated with `price` (Absolute Correlation)

| Feature | Absolute Correlation with `price` |
| :--- | :---: |
| `year` | `0.6357` |
| `mileage` | `0.5305` |
| `engineSize` | `0.4115` |
| `tax` | `0.4060` |
| `mpg` | `0.3463` (`-0.3463` raw) |

### Regression Model Performance (80/20 Split, `random_state=42`)

| Model | Features | $R^2$ Score | MSE |
| :--- | :--- | :---: | :---: |
| **Linear Regression** | `mpg` | `0.1504` | `19,049,855.14` |
| **Linear Regression** | `year`, `mileage`, `tax`, `mpg`, `engineSize` | `0.6917` | `6,912,744.91` |
| **Polynomial (deg=2) + StandardScaler + Linear Regression** | `mpg` | `0.1848` | `18,279,301.22` |
| **Polynomial (deg=2) + StandardScaler + Linear Regression** | `year`, `mileage`, `tax`, `mpg`, `engineSize` | `0.1212` | `19,704,749.61` |
| **Ridge Regression (`alpha=0.1`)** | `year`, `mileage`, `tax`, `mpg`, `engineSize` | `0.6917` | — |
| **Polynomial (deg=2) + Ridge (`alpha=0.1`)** | `year`, `mileage`, `tax`, `mpg`, `engineSize` | `0.6733` | `7,326,174.52` |

* **Key Takeaway:** Multi-feature `LinearRegression` and `Ridge(alpha=0.1)` achieved the highest test $R^2$ (`0.6917`), while `year` and `mileage` showed the strongest correlations with used Ford car prices.

## 🚀 Getting Started

1. Download or clone the repository files.
2. Open `jupyter_lite_for_test.jupyterlite.ipynb` in JupyterLite, JupyterLab, or VS Code.
3. Ensure the required libraries are installed (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`) and run the cells sequentially.

## 📁 Project Structure

```text
├── jupyter_lite_for_test.jupyterlite.ipynb                          # Notebook with data cleaning, EDA, visualizations, and regression models
├── Hands-on Lab Final Project Generative AI for Data Science.pdf    # Lab instructions and project specification
└── README.md                                                        # Project documentation
```

## 🎓 Course Context

**IBM Data Science Professional Certificate**  
**Course:** Generative AI for Data Science (`AI0271EN`)  
**Final Project:** Generative AI for Data Science — Used Car Price Prediction

* Generative AI-Assisted Data Preparation & Cleaning
* Exploratory Data Analysis & Outlier Visualization
* Linear, Polynomial, and Ridge Regression Modeling & Evaluation

## 📚 Data Source

The used Ford car dataset (`used_car_price_analysis.csv`) is loaded from the IBM Skills Network course environment:

* **Dataset:** [Used Car Price Analysis Dataset (IBM Skills Network)](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMSkillsNetwork-AI0271EN-SkillsNetwork/labs/v1/m3/data/used_car_price_analysis.csv)
* **Original Source:** Kaggle *Ford Car Pricing Dataset* (CC0: Public Domain)

The project, dataset, and learning materials are provided as part of the IBM Skills Network course.

## 👤 Author

**Mohtashim Usmani**  
BS FinTech Student | Data Science & Machine Learning Learner

* **GitHub:** [@MohtashimUsmani](https://github.com/MohtashimUsmani)
* **LinkedIn:** [@Mohtashim Usmani](https://www.linkedin.com/in/mohtashim-usmani/)

## 🙏 Acknowledgments

Originally developed as part of the IBM Skills Network curriculum (authored by Abhishek Gagneja).
