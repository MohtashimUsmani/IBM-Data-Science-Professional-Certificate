# 🚀 Winning Space Race with Data Science — SpaceX Falcon 9 Landing Prediction

SpaceX offers Falcon 9 rocket launches at a much lower cost than traditional providers because it recovers and reuses the first-stage booster. In this capstone project, historical Falcon 9 launch data was collected, explored using SQL and visualizations, mapped with interactive analytics and a dashboard, and used to train machine learning models to predict whether the first stage will land successfully (`Class = 1` for successful landing, `Class = 0` for unsuccessful landing).

## 📌 Overview

This end-to-end data science capstone covers:

* **Data Collection:** Gathering historical Falcon 9 launch records from the SpaceX REST API and scraping Wikipedia launch tables.
* **Data Wrangling:** Cleaning records, handling missing values, and engineering the binary `Class` target label.
* **Exploratory Data Analysis (EDA):** Analyzing launch trends, payload mass, orbit types, and launch sites with `matplotlib`, `seaborn`, and SQLite (`%sql`).
* **Interactive Visual Analytics:** Mapping launch sites and calculating distances to coastlines and infrastructure with `Folium`, plus building an interactive `Plotly Dash` dashboard (`spacex-dash-app.py`).
* **Machine Learning Prediction:** Training and tuning classification models (`LogisticRegression`, `SVM`, `KNN`, `DecisionTreeClassifier`) using `GridSearchCV` (`cv=10`) to predict first-stage landing success.

## 🛠️ Tech Stack

* **Python 3**
* `pandas` & `numpy` — data manipulation and wrangling
* `requests` & `beautifulsoup4` — REST API requests and Wikipedia web scraping
* `sqlite3` / SQL (`%sql`) — relational querying and EDA
* `matplotlib`, `seaborn`, `folium`, & `plotly` / `dash` — static visualizations, geospatial maps, and interactive dashboarding
* `scikit-learn` — feature scaling (`StandardScaler`), `GridSearchCV`, and classification models

## 📈 Key Findings & Results

### Exploratory & Visual Insights

* **Top Launch Site:** **KSC LC-39A** accounted for the largest share of successful launches across all sites at **41.7%** (with a **76.9%** individual success rate).
* **Booster Version Performance:** Booster version **FT** was the most frequently used and showed strong landing success across a wide range of payload masses.
* **Yearly Trend:** First-stage landing success improved significantly from 2013 onward, reaching over **80%** by 2020.

### Machine Learning Classification Performance

Models were trained using an `80%` train / `20%` test split with feature standardization (`StandardScaler`) and 10-fold cross-validation (`GridSearchCV`, `cv=10`):

| Model | Test Accuracy |
| :--- | :---: |
| **Logistic Regression** | **83.33%** |
| **Support Vector Machine (SVM)** | **83.33%** |
| **K-Nearest Neighbors (KNN)** | **83.33%** |
| **Decision Tree** | **72.22%** |

* **Key Takeaway:** Logistic Regression, SVM, and KNN tied for the highest test accuracy at **83.33%**, while Decision Tree scored **72.22%** on the 18-sample test set due to overfitting on training splits.

## 🐛 Module 1 Lab Issues Encountered & Resolutions

### 1. SpaceX API Lab — HTTP 522 Connection Timeout

* **Issue:** Running API helper functions such as `getBoosterVersion(data)` returned an **HTTP 522 (Connection Timed Out)** error and raised `JSONDecodeError: Expecting value: line 1 column 1 (char 0)`.
* **Cause:** General internet connectivity inside JupyterLab returned `HTTP 200`, while both JupyterLab and direct browser requests to the external SpaceX API returned `HTTP 522`, indicating an external server/API timeout rather than an issue in the Python code.
* **Resolution:** Retried API calls when the service was available and used the saved dataset to continue downstream wrangling, EDA, and modeling labs without interruption.

### 2. Web Scraping Lab — `AttributeError` on `Customer` Table Cells

* **Issue:** Scraping the Wikipedia launch table stopped partway through with `AttributeError: 'NoneType' object has no attribute 'string'` on `customer = row[6].a.string`.
* **Cause:** Several cells in the `Customer` column did not contain an `<a>` hyperlink tag, causing `row[6].a` to return `None` and leaving incomplete row counts (`105` rows for `Customer`, `Launch outcome`, and `Booster landing` vs. `106` for other columns).
* **Resolution:** Added a safe helper function (`cell_text`) to extract `cell.a.string.strip()` when a link exists and fall back to `cell.get_text().strip()` when no `<a>` tag is present, allowing all **121** records across **11** columns to parse cleanly.

## 📁 Repository Contents

* **Final Report:** `Data Science Capstone Project Report.pdf`
* **Notebooks & Scripts:**
  * `Hands-on Lab Complete the Data Collection API Lab` — Collecting Falcon 9 launch records from the SpaceX REST API
  * `Hands-on Lab Complete the Data Collection with Web Scraping lab` — Scraping historical Falcon 9 launch tables from Wikipedia
  * `Hands-on Lab Data Wrangling` — Cleaning data, handling missing values, and creating the binary `Class` target label
  * `EDA with Visualization Lab` — Exploring launch trends, payload mass, orbit types, and launch sites with Matplotlib and Seaborn
  * `Hands-on Lab Complete the EDA with SQL` — Running SQL queries on launch records in SQLite
  * `Hands-on Lab Interactive Visual Analytics with Folium lab` — Mapping launch sites and calculating distances to coastlines/infrastructure
  * `Hands-on Lab Build an Interactive Dashboard with Plotly Dash` (`spacex-dash-app.py`) — Interactive dashboard with launch site filter and payload range slider
  * `Hands-on Lab Complete the Machine Learning Prediction lab` (`SpaceX_Machine Learning Prediction_Part_5.ipynb`) — Classification modeling and hyperparameter tuning with `GridSearchCV`
* **Documentation:** `README.md`

## 🎓 Course Context

**IBM Data Science Professional Certificate**  
**Course:** Applied Data Science Capstone  
**Date:** November 24, 2026 | **Final Score:** 100%

* Data Collection via SpaceX REST API & Wikipedia Web Scraping
* Data Wrangling & Exploratory Data Analysis (SQL, Matplotlib, Seaborn)
* Interactive Visual Analytics & Dashboarding (Folium, Plotly Dash)
* Machine Learning Classification & Hyperparameter Tuning (`GridSearchCV`)

## 📚 Data Source

The Falcon 9 launch datasets are collected and loaded within the IBM Skills Network course environment:

* **SpaceX REST API:** Historical Falcon 9 launch records retrieved via API endpoints
* **Wikipedia:** Historical Falcon 9 launch tables scraped using `BeautifulSoup`

The labs, datasets, and learning materials are provided as part of the IBM Skills Network course.

## 👤 Author

**Mohtashim Usmani**  
BS FinTech Student | Data Science & Machine Learning Learner

* **GitHub:** [@MohtashimUsmani](https://github.com/MohtashimUsmani)
* **LinkedIn:** [@Mohtashim Usmani](https://www.linkedin.com/in/mohtashim-usmani/)
