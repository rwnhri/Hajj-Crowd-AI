# AI-based Crowd Management System for Hajj

This project develops machine learning models to support crowd monitoring and queue-time prediction during Hajj by analyzing simulated pilgrim movement, environmental conditions, and crowd behavior data.

---

## Dataset

The dataset used in this project consists of 10,000 synthetically generated records designed to simulate Hajj and Umrah crowd conditions in Mecca.

It includes:
- Pilgrim activity and movement patterns
- Crowd density levels
- Environmental conditions (e.g., temperature, sound level)
- Health and fatigue indicators
- Transport and checkpoint waiting times
- AR system interaction status

Examples of key features:
- Location_Lat / Location_Long (simulated)
- Crowd_Density (Low / Medium / High)
- Movement_Speed
- Activity_Type
- Queue_Time_minutes
- Fatigue_Level
- Stress_Level
- Distance_Between_People_m

Dataset source (Kaggle):
https://www.kaggle.com/datasets/ziya07/hajj-and-umrah-crowd-management-dataset/data

## Data Challenges

Due to the synthetic nature of the dataset, several inconsistencies were observed:

- Unrealistic combinations (e.g., high crowd density with low queue time)
- Simulated geographic coordinates outside the Mecca region
- Weak correlation between features and prediction targets
- Overlapping distributions between Medium and High crowd density levels

These issues initially resulted in poor model performance, including negative R² values for regression tasks.

---

## Data Validation & Cleaning

To address the inconsistencies:
- Records with invalid geographic coordinates were removed
- Unrealistic feature combinations were filtered
- Outliers affecting queue time predictions were analyzed
- Feature distributions were re-examined for class separability

---

## Problem Reformulation

Initial classification performance was poor due to significant overlap between Medium and High crowd density classes.

To improve separability:
- Medium and High density levels were merged into a single High-density class

This reformulation increased Random Forest classification accuracy from approximately 38% to 71%.

---

## Models Used

- Random Forest Classifier
- XGBoost Classifier
- Random Forest Regressor
- XGBoost Regressor

---

## Repository Contents

- `hajj_pipeline.ipynb` : End-to-end ML pipeline (cleaning → training → evaluation)
- `requirements.txt` : Required Python libraries
- `README.md` : Project documentation

---

## Note

The dataset is not included in this repository.

This repository is intended for academic and portfolio demonstration purposes.
