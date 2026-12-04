# Nutritional Data Analysis & Exploratory Data Science (EDA)

An exploratory data analysis (EDA) project focusing on dietary composition, macronutrient distribution, and calorie density across common food items. Built as an initial portfolio piece in health data analytics.

---

## 📌 Project Overview

The goal of this project is to clean, transform, and analyze nutritional datasets to uncover distribution patterns between calories, proteins, carbohydrates, and fats.

- **Data Ingestion:** Loaded raw CSV files containing unformatted nutritional metrics.
- **Data Cleaning:** Cleaned dirty strings, handled missing values, and parsed string fields into standardized numerical formats (`float64`).
- **Exploratory Analysis:** Computed descriptive statistics (mean, median, standard deviation, IQR) and plotted distribution/relationship charts using Seaborn and Matplotlib.

---

## 🛠️ Data Pipeline & Methodologies

1. **Directory Setup & Privacy Controls:** Configured local project architecture with explicit `.gitignore` rules to keep raw data and check-points isolated locally.
2. **Data Cleaning:** Applied regular expressions (`re`) and Pandas coercions to convert unit-laden strings into clean floats for:
   - `Calories`, `Protein`, `Fat`, `Sat.Fat`, `Fiber`, and `Carbs`.
3. **Data Visualization:**
   - **Histograms & KDEs:** Analyzed calorie density distribution across food categories.
   - **Scatter Plots:** Evaluated macronutrient correlations (Protein vs. Carbohydrates).

---

## 📊 Key Findings & Metrics

- **Calorie Distribution:** Highly right-skewed; a majority of food items fall under 200–300 kcal, with high-density outliers driving up the maximum values (>1300 kcal).
- **Data Integrity:** Identified and converted 6 object-type columns containing hidden non-numeric string characters into clean floating-point types for calculation.

---

## 💻 Tech Stack

- **Language:** Python 3.x
- **Environment:** VS Code, Jupyter Notebooks
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## 📁 Repository Structure

```text
nutrition-glycemic-eda/
├── data/
│   ├── raw/           # Raw uncleaned CSV files (git-ignored)
│   └── processed/     # Cleaned and parsed datasets
├── notebooks/
│   └── no1_exploratory_analysis.ipynb
├── .gitignore
└── README.md
```
