# 🛍️ Retail Sales Data with Seasonal Trends & Marketing
**Final Project — CrewAI Flow**

## 🧠 Project Overview
A retail company has provided a dataset containing historical sales, seasonal information, and marketing campaigns.  
The goal of this project is to analyze business insights (what happened) and predict future sales (what will happen next).

This project is implemented as a **CrewAI Flow** connecting two collaborating teams:
1. **Data Analyst Crew** – focuses on data cleaning, exploration, and descriptive analysis.  
2. **Data Scientist Crew** – focuses on predictive modeling using the cleaned dataset.

---

## 🎯 Business Objective
Management wants to understand:
- Which factors influence sales the most (seasonality, marketing, store location, etc.)
- What sales trends are expected in the coming months.
- How to optimize marketing investments based on sales predictions.

---

## 🧩 Dataset Description
**Dataset name:** Retail Sales Data with Seasonal Trends & Marketing  
**Main features:**
- `date` – sales date  
- `store_id` – unique store identifier  
- `product_category` – product category name  
- `sales` – total daily sales amount  
- `customers` – number of customers  
- `marketing_spend` – marketing investment for that day  
- `holiday_flag` – indicates whether the day is a holiday or promotion period  
- `temperature` – daily temperature (used for seasonality)

**Target variable:** `sales`

---

## 👥 Crew Structure

### 🧮 Data Analyst Crew
Responsible for ingesting, cleaning, profiling, and exploring the dataset.

**Agents:**
1. `IngestionAgent` – loads and validates raw data.  
2. `CleanerAgent` – handles missing values, duplicates, and formatting.  
3. `EDAAgent` – performs exploratory data analysis and generates insights.

**Deliverables:**
- `clean_data.csv`  
- `eda_report.html`  
- `dataset_contract.json`  
- `insights.md`

---

### 🤖 Data Scientist Crew
Responsible for predictive modeling and evaluation.

**Agents:**
1. `FeatureEngineerAgent` – creates new time-based and marketing-related features.  
2. `ModelTrainerAgent` – trains regression models (e.g., XGBoost, Random Forest).  
3. `EvaluatorAgent` – evaluates models and generates a `model_card.md`.

**Deliverables:**
- `model.pkl` (trained model)  
- `model_card.md`  
- Performance metrics (MAE, RMSE, R²)

---

## 🔗 Flow Coordination
The **CrewAI Flow** enforces a smooth handoff:
1. Data Analyst Crew produces `clean_data.csv` and `dataset_contract.json`.
2. Data Scientist Crew consumes them to perform feature engineering and modeling.
3. Validations ensure data integrity and reproducibility.

---

## 📊 Expected Outputs
- Business insights about seasonality and marketing effectiveness.
- A regression model predicting future sales.
- Visualizations showing trends, top-performing categories, and sales forecasts.

---

## 🧱 Tech Stack
- **Python**, **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**, **Scikit-learn**, **XGBoost**, **CrewAI**
- **Jupyter / VSCode / PyCharm**
- **Git & GitHub** for version control

---

## 📦 Project Deliverables
1. Repository with source code, reports, and artifacts.  
2. Business presentation (10–12 slides) or demo video (≤5 min).  
3. Documentation of both crews’ workflows.

---

## 📅 Timeline (suggested)
| Week | Task |
|------|------|
| 1 | Dataset exploration & cleaning |
| 2 | Descriptive analysis & insights |
| 3 | Feature engineering & model training |
| 4 | Evaluation, documentation & presentation |

---

## 🏁 Expected Business Insights
- Seasonal peaks and dips in sales.
- Impact of marketing campaigns on sales performance.
- Prediction of next month’s sales volume.
- Recommendations for marketing budget allocation.

---

## 🧾 Authors
- [Your Name] and team members  
**Course:** Final Project — CrewAI Flow  
**Institution:** [Add your institution name]  
