# 🚗 Road Accident Analysis

## 📌 Project Overview

This project performs an exploratory and geospatial analysis of road accident data recorded during 2021 and 2022.

The objective is to identify accident patterns, discover high-risk locations (hotspots), analyze environmental conditions, and provide insights that support road safety improvements and informed decision-making.

---

# Objectives

The project aims to answer several important questions:

- When do road accidents occur most frequently?
- Which locations experience the highest accident rates?
- How do weather and lighting conditions affect accident severity?
- Does speed limit influence accident severity?
- Are urban and rural accidents equally severe?

---

# Dataset

The dataset contains:

- **307,973 records**
- **23 features**

### Spatial Features

- Latitude
- Longitude
- Urban or Rural Area
- Local Authority District
- Local Authority Highway

### Time Features

- Accident Date
- Year
- Month
- Day of Week
- Time

### Environmental Features

- Weather Conditions
- Light Conditions
- Road Surface Conditions
- Road Type

### Accident Information

- Accident Severity
- Speed Limit
- Number of Vehicles
- Number of Casualties

---

# Project Workflow

## 1. Data Cleaning

- Removed duplicated records
- Checked missing values
- Mode Imputation
- Dropped columns with excessive missing values
- Time formatting

---

## 2. Exploratory Data Analysis

Performed analysis on:

- Monthly accidents
- Weekly accidents
- Weather conditions
- Road surface conditions
- Accident severity
- Speed limits
- Urban vs Rural accidents

---

## 3. Geospatial Analysis

Created an interactive accident map using:

- Plotly Express
- Scatter Mapbox
- OpenStreetMap

Markers represent:

- Accident Severity (Color)
- Number of Casualties (Marker Size)

---

# Key Insights

✔ Most accidents occurred during clear weather and on dry roads.

✔ Human behavior appears to have a greater impact on accidents than environmental conditions.

✔ Rural roads with higher speed limits tend to experience more severe accidents.

✔ Urban areas record a higher number of accidents, while rural accidents are generally more severe.

✔ Interactive mapping helps identify accident hotspots for transportation planning.

---

# Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Plotly Express
- Jupyter Notebook

---

# Future Improvements

- Accident Severity Prediction using Machine Learning
- Interactive Streamlit Dashboard
- Time Series Forecasting
- GIS Integration
- Real-time Accident Monitoring

---

# Author

Ahmed Abdelaziz

AI Graduate

Microsoft Certified: PL-300 Power BI Data Analyst

Data Analyst | Machine Learning Enthusiast
