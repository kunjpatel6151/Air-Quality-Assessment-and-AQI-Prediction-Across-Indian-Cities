# Air Quality Assessment and AQI Prediction Across Indian Cities

## 📌 Project Overview
Air pollution has emerged as a critical environmental and public health challenge in many Indian cities. This project applies data analytics, visualization, and machine learning techniques to assess air quality levels across India and predict Air Quality Index (AQI) trends.

The study focuses on:
- Analyzing historical pollution data
- Identifying high-risk regions
- Understanding pollutant behavior
- Forecasting AQI using predictive models
- Presenting insights through interactive Tableau dashboards

---

## 🎯 Aim
To analyze air pollution data from multiple monitoring stations across India, identify trends and seasonal variations, and predict air quality levels using data analysis and machine learning techniques.

---

## 🧩 Problem Statement
To analyze and visualize air pollution levels across different monitoring stations in India using historical pollution data, identify high-risk areas, and predict future air quality trends for informed decision-making.

---

## 🎯 Objectives
1. Explore and preprocess air quality data from different stations  
2. Identify trends in major pollutants (PM2.5, PM10, NOx, SO₂, O₃, etc.)  
3. Evaluate AQI and classify regions into pollution categories  
4. Design interactive dashboards for stakeholders  
5. Apply classification and regression models for AQI prediction  

---

## 📂 Dataset Information

### 🔗 Dataset Source (Kaggle)
Air Quality Data in India  
👉 https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india/data?select=city_day.csv

---

### 📁 Primary Dataset – `pollution_data.csv`
- **Size:** 108,035 rows × 16 columns  
- **Description:** Daily air quality readings from monitoring stations  

| Feature | Description |
|-------|-------------|
| StationId | Unique station identifier |
| Date | Date of data recording |
| PM2.5 | Fine particulate matter |
| PM10 | Coarse particulate matter |
| NO, NO2, NOx | Nitrogen compounds |
| NH3 | Ammonia |
| CO | Carbon Monoxide |
| SO2 | Sulfur Dioxide |
| O3 | Ozone |
| Benzene, Toluene, Xylene | Volatile Organic Compounds |
| AQI | Air Quality Index |
| AQI_Bucket | AQI category |

---

### 📁 Secondary Dataset – `station_info.csv`
- **Size:** 230 rows × 5 columns  
- **Description:** Location and status of monitoring stations  

| Feature | Description |
|-------|-------------|
| StationId | Station identifier |
| StationName | Name of station |
| City | City name |
| State | State name |
| Status | Active / Inactive |

---

## 🛠️ Methodology

### 🔹 Data Preprocessing (Python)
- Handling missing values using **Median & Mode**
- Removing duplicate records
- Standardizing categorical values
- Outlier treatment using **IQR method**
- Date conversion to DateTime format
- Merging datasets using `StationId`

---

### 📊 Data Visualization (Tableau)
Three interactive dashboards were developed:

#### 1️⃣ Air Quality Overview
- KPIs (Min, Max, Avg AQI)
- Geo Map of AQI distribution
- State-wise AQI bucket
- Yearly AQI trends

**Stakeholders:** Citizens, Government Agencies, Researchers  

---

#### 2️⃣ Pollution Trends
- Pollutant concentration KPIs
- AQI vs pollutant trends
- Seasonal and yearly variations

**Stakeholders:** Policy Makers, Health Sector, Environmental Experts  

---

#### 3️⃣ City / State Performance
- Top polluted & cleanest stations
- City-wise performance gauges
- Pollution profile comparisons

**Stakeholders:** Local Governments, NGOs, Citizens  

---

## 🤖 Machine Learning Models (KNIME)

### 🔹 Classification (AQI_Bucket Prediction)
- Decision Tree  
- Naive Bayes  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  

**Metrics:** Accuracy, Precision, Recall, Confusion Matrix  

---

### 🔹 Regression (AQI Prediction)
- Linear Regression  
- Polynomial Regression  
- Random Forest Regressor  

**Metrics:** RMSE, MAE, R² Score  

---

## 📌 Conclusion
This project demonstrates the effective integration of data preprocessing, visual analytics, and machine learning for air quality assessment. Tableau dashboards provided intuitive insights into pollution trends, while KNIME-based predictive models enabled accurate AQI forecasting. The approach supports data-driven environmental decision-making for policymakers, researchers, and the general public.

---

## 📎 Tools & Technologies
- Python (Pandas, NumPy)
- Tableau
- KNIME Analytics Platform
- Kaggle Dataset

---

## 📜 License
This project is developed for academic purposes as part of the Data Analysis and Visualisation course at Nirma University.
