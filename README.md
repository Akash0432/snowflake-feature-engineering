# 📘 Feature Engineering with Snowflake

## 📌 Objective
The goal of this project is to demonstrate how **feature engineering** works in real-world ML pipelines using **Snowflake**.  

This includes:  
1. Extracting raw data from Snowflake  
2. Transforming it into useful features  
3. Storing engineered features in a Feature Store (simulated)  
4. Using these features to train an ML model with Snowflake ML  

---

## 📊 Dataset
We used a **Customer Churn dataset** (~64,000 rows, 12 columns).  

### Key Columns:
- `CUSTOMERID` → Unique ID for each customer  
- `AGE` → Age of the customer  
- `GENDER` → Male/Female  
- `TENURE` → Duration of subscription in months  
- `USAGE_FREQUENCY` → Average usage frequency  
- `TOTAL_SPEND` → Total spend amount  
- `CHURN` → Target variable (Yes/No → converted to 1/0)  

### Purpose:
The dataset is used to **predict customer churn**.  
Businesses want to know: *Which customers are likely to leave?*  
By finding patterns in age, tenure, spending, etc., ML models can help businesses take preventive actions.  

---

## 🛠️ Workflow

### 1. Data Storage & Processing
- Created **Warehouse (FE_WH)**, **Database (FE_DB)**, and **Schema (FE)** in Snowflake.  
- Uploaded churn dataset into table `CUSTOMER_CHURN_RAW`.  
- Verified Snowflake’s ability to handle **structured** and **semi-structured** data.  

### 2. Exploratory Data Analysis (EDA)
- Visualized churn distribution, gender split, tenure groups.  
- Created a **correlation heatmap** to identify important relationships.  

### 3. Feature Engineering
- Converted `CHURN` → `CHURN_LABEL` (Yes=1, No=0).  
- Grouped `TENURE` into buckets: `NEW`, `MEDIUM`, `LOYAL`.  
- Stored engineered features into a dedicated table `FEATURE_STORE_CUSTOMER_CHURN` (simulated Feature Store).  

### 4. Feature Store Concepts
- Explained what a Feature Store is and why it’s important.  
- Compared **Snowflake FS**, **AWS SageMaker FS**, and **Databricks FS**.  

### 5. Model Training
- Used **Logistic Regression** with Snowflake ML.  
- Features: `AGE`, `TENURE`, `USAGE_FREQUENCY`, `TOTAL_SPEND`  
- Target: `CHURN_LABEL`  
- Trained model fully inside Snowflake and evaluated accuracy.  

---

## 📊 Visualizations
- Churn Distribution (Pie chart)  
- Gender Split (Bar chart)  
- Tenure Groups (Bar chart)  
- Age vs Spend by Churn (Scatter plot)  
- Correlation Heatmap (numeric features vs churn)  

---

## 📦 Deliverables
- ✅ Snowflake Notebook (`.ipynb`) with SQL + Python + Markdown  
- ✅ PPT presentation with theory, code snippets, and charts  
- ✅ 15-min Video walkthrough (with camera on)  
- ✅ GitHub repository (this repo)  

---

## 📂 Repository Structure
