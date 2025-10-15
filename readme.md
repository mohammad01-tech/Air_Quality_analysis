# Air Quality Analysis in Brooklyn, NY (August 2025)

**Dataset Source:** [Kaggle – OpenAQ](https://www.kaggle.com/)  
**Dataset Description:** Daily PM2.5 measurements from two monitoring stations in Brooklyn, NY, collected between **August 1, 2025 and August 30, 2025**. Concentrations are reported in **µg/m³** (micrograms per cubic meter).  

The project focuses on **PM2.5**, a fine particulate matter pollutant that significantly affects respiratory and cardiovascular health.  

---

## 🧾 Project Overview

This project performs a detailed **exploratory data analysis (EDA)** of air quality data using **Python**. It includes:  

- Data cleaning and preprocessing  
- Daily, hourly, and location-based pollutant analysis  
- Comparison of sensor types (reference-grade vs. air sensors)  
- Outlier detection and pollutant trend analysis  
- Visualizations to summarize findings  

**Tools Used:** `pandas`, `numpy`, `matplotlib`, `seaborn` (in a Jupyter Notebook within VS Code)  

---

## 🧹 Data Cleaning & Preprocessing

- **Data Type Conversion:**  
  - Converted `station_id` and `location_id` to `string` to merge measurement and station tables.  
  - Converted `value`, `latitude`, and `longitude` columns to numeric types.  
  - Converted `datetimeUtc` and `datetimeLocal` to `datetime` objects for time-based analysis.  

- **Merging Tables:**  
  - Merged the measurement table with the station table on `station_id` / `location_id`.  
  - Dropped duplicate or redundant columns created during the merge (e.g., `longitude_X`, `latitude_X`).  
  - Renamed columns for clarity (`longitude_X → longitude`, `latitude_X → latitude`).  

- **Handling Missing Values:**  
  - Dropped columns with mostly null values.  
  - For columns with very few nulls (4 columns), dropped only the rows containing null values to preserve data integrity.  

- **Final Dataset:**  
  - Cleaned dataset contains numeric values for key columns, proper datetime objects, and merged information from both tables ready for analysis.  

**Diagram Placeholder for Cleaning Steps:**  
[Data Cleaning Flow](Air_quality_analysis.ipynb)  

---

## 📊 Dataset Structure

**Columns from main dataset:**

| Column Name       | Description |
|------------------|-------------|
| location_id       | Unique location identifier |
| location_name     | Name of monitoring location |
| parameter         | Pollutant measured (`pm25`) |
| value             | Measured concentration (µg/m³) |
| unit              | Unit of measurement |
| datetimeUtc       | Timestamp in UTC |
| datetimeLocal     | Local timestamp |
| timezone          | Timezone of location |
| latitude          | Latitude of station |
| longitude         | Longitude of station |
| owner_name        | Owner of sensor |
| provider          | Sensor provider |
| station_id        | Station identifier |
| station_name      | Name of station |
| sensor_type       | Air sensor or Reference-grade |
| source            | Data source |

**Data Summary:**
- Total rows: 1,392  
- Sensor types: Air Sensor, Reference-grade Sensor  
- Parameter: PM2.5  
- Missing values handled during preprocessing  

---

## 🎯 Analytical Questions & Insights

### 1️⃣ Daily Variation in Air Quality
**Question:** How does the average pollutant level change each day?  

**Insight:**  
Pollutant concentrations fluctuated sharply in early August, peaking around **35 µg/m³**. After mid-August, pollution levels dropped below **10 µg/m³**, showing a **steady improvement**.

**Diagram Placeholder:**  
![Daily Variation Plot](Images/daily_avg_pollutants_lvl.png)  

---

### 2️⃣ Comparing Sensor Types
**Question:** Which sensor type (reference-grade vs air sensor) detects higher pollutant levels?  

**Insight:**  
- **Air sensors** show more variable and slightly higher PM2.5 readings.  
- **Reference-grade sensors** detect extreme events more precisely.  
- Low-cost sensors may require **calibration** for reliability.  

**Diagram Placeholder:**  
![Sensor Comparison Plot](Images/pollutants_lvl_by_sensortype.png)  

---

### 3️⃣ Hourly Variation
**Question:** How does air quality vary by hour of the day?  

**Insight:**  
- Pollution is lowest between **3 AM – 5 AM**, peaks between **10 AM – 2 PM**, then declines at night.  
- Reflects **human activity patterns**: higher emissions during the day.  

**Diagram Placeholder:**  
![Hourly Variation Plot](Images/hourly_avg_pollutants_lvl.png)  

---

### 4️⃣ Location Comparison
**Question:** Which locations have the highest average pollutant levels?  

**Insight:**  
- **Near Bay 50 St** has nearly **70% higher average PM2.5** than **Bklyn - PS 314**.  
- Local traffic or environmental factors likely contribute to poorer air quality.  

**Diagram Placeholder:**  
![Location Comparison Plot](Images/top_locations_by_avg_pollutant_lvl.png)  

---

### 5️⃣ Pollution Trends Over Time
**Question:** Are there increasing or decreasing trends in pollutant levels over time?  

**Insight:**  
- The **7-day rolling average** shows a clear **downward trend** from early to late August.  
- Indicates **long-term improvement** rather than short-term fluctuations.  

**Diagram Placeholder:**  
![Pollution Trend Plot](Images/7-day_rolling_avg_pollutants_lvl.png)  

---

### 6️⃣ Outlier Statistics by Sensor Type

| Sensor Type                  | Mean   | Median | IQR   | Outlier Count |
|-------------------------------|-------|--------|-------|---------------|
| Air Sensor – Stationary       | 15.16 | 11.17  | 18.33 | 0             |
| Reference-grade – Stationary  | 8.94  | 6.60   | 6.40  | 48            |

> **Observation:** Reference-grade sensors detect more extreme events, while air sensors provide smoother readings.



---

## 🛠 How to Run

1. Clone or download this repository.  
2. Open the `air_quality_analysis` folder in **VS Code**.  
3. Launch **Jupyter Notebook** (`air_quality_analysis.ipynb`).  
4. Ensure Python libraries are installed:

```bash
pip install pandas numpy matplotlib seaborn
