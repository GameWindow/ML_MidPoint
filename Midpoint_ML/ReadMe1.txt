# Bike Sharing Demand Analysis - Midpoint Submission

This repository contains the first half (Midpoint) of the Bike Sharing Demand analysis project. The goal of this phase is to perform comprehensive data preprocessing and prepare the dataset for machine learning models.

## 👥 Authors
* **Anar Ismayilov**
* **Subhan Huseynov**

## 📊 Project Overview
This project analyzes the "Bike Sharing Dataset" to predict bike rental demand based on hourly data, weather conditions, and seasonal factors. 

### Key Milestones Completed (Section 1-8):
1.  **Environment Setup:** Initialized the project using Jupyter Notebook with essential libraries (`Pandas`, `Scikit-Learn`, `Seaborn`).
2.  **Data Cleaning:** Removed unnecessary columns (`instant`, `dteday`) and handled potential target leakage by dropping `casual` and `registered` columns.
3.  **Target Engineering:** * Created a continuous target for Regression (`cnt`).
    * Developed a binary classification target for high-demand periods based on the 75th percentile.
4.  **Data Splitting:** Applied a **80/20 Stratified Split** to ensure consistent class distribution between training and testing sets.
5.  **Preprocessing Pipeline:** * Implemented **Median Imputation** for missing values.
    * Applied **Standard Scaling** to normalize feature magnitudes.

## 🛠️ Technologies Used
* **Python 3**
* **Jupyter Notebook**
* **Pandas & NumPy** (Data Manipulation)
* **Scikit-Learn** (Preprocessing & Splitting)
* **Matplotlib & Seaborn** (Visualization)

## 📁 File Structure
* `hour.csv`: The primary dataset containing hourly bike rental records.
* `Bike_Sharing_Midpoint.ipynb`: The main Jupyter Notebook containing all code, visualizations, and justifications.

## 🚀 How to Run
1. Clone this repository.
2. Ensure you have Jupyter Notebook or Google Colab installed.
3. Run the cells in order to see the preprocessing steps and data validation.
