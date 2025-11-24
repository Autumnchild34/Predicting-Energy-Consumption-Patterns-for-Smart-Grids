## Data Download
This project requires the dataset located in the `data` folder.

Download it here:
https://eduvosonline-my.sharepoint.com/:f:/g/personal/eduv4884295_vossie_net/IgCwVVlVVjyaTq_XUCwzuF-1Af-8wLrca60pcC4SOdCj29k?e=MHckVO

After downloading, place the folder at:
./data


📊 Energy Consumption Prediction & Smart Grid Forecasting
Project Task 2 — Predicting Energy Consumption Patterns for Smart Grids

Author: Phillip Chukwuagozie

📌 Project Overview

This project analyzes European open-power-system energy time-series data at 15-minute, 30-minute, and 60-minute intervals to:

✔ Clean and preprocess raw time-series data
✔ Perform exploratory data analysis (EDA)
✔ Build energy consumption forecasting models
✔ Detect anomalies in household/regional electric demand
✔ Produce visualizations that uncover seasonal patterns
✔ Evaluate model performance using standard metrics

This project demonstrates strong skills in time series analytics, data preprocessing, forecasting, anomaly detection, JupyterLab workflow, and sustainable energy research.


energy-consumption-prediction/
│
├── data/
│   ├── raw/
│   │    ├── time_series_15min_singleindex.csv
│   │    ├── time_series_30min_singleindex.csv
│   │    └── time_series_60min_singleindex.csv
│   │
│   └── processed/
│        ├── cleaned_15min.csv
│        ├── cleaned_30min.csv
│        └── cleaned_60min.csv
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_evaluation.ipynb
│   ├── data_cleaning.ipynb
├   └── utils.ipynb
│   
│   
│
└── README.md


🔗 Dataset Source

All data is obtained from:

👉 Open Power System Data (OPSD)
https://data.open-power-system-data.org/time_series/

These datasets contain:

Load (MW)

Solar generation

Wind generation

Forecast values

Day-ahead electricity prices

High-resolution timestamps

🧰 Technologies Used
Languages

Python 3.10+

Libraries

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Prophet

Statsmodels

ReportLab (for PDF generation)

Tools

JupyterLab

Visual Studio Code

Windows 10 environment

📝 Notebook Summaries
1️⃣ 01_data_cleaning.ipynb

Purpose:

Load raw CSV files from user directory

Standardize column names

Handle missing values

Convert timestamps

Remove duplicates

Save clean versions to data/processed/

2️⃣ 02_exploratory_data_analysis.ipynb

Includes 13 professional visualizations:

Time-series load plot

Missing value heatmap

Daily seasonality plot

Weekly seasonality plot

Annual seasonality plot

Correlation heatmap

Boxplot (load by hour)

Solar generation trend

Wind generation trend

Lag plot

Autocorrelation (ACF)

Partial autocorrelation (PACF)

Load distribution histogram

3️⃣ 03_model_training.ipynb

Models trained on hourly (60-minute) data:

Prophet forecasting model

Train/test split

Feature preparation

168-hour ahead prediction

Error calculations (MAE, RMSE)

4️⃣ 04_evaluation.ipynb

Includes:

Actual vs predicted plot

Forecast error metrics

Performance summary

Interpretation of model behaviour

🧬 src Folder – Reusable Code
data_cleaning.ipynb

Contains modular functions for:

Column standardization

Missing value handling

Datetime conversion

Sorting & cleaning pipelines

utils.ipynb

Contains helper utilities for:

Loading CSV files

Saving processed data

Path handling

📘 Academic Report

A detailed PDF report summarizing findings, methodology, and insights is included:
📄 Energy_Consumption_Report.pdf

Covers:

Data overview

Quality assessment

Seasonality findings

Forecasting potential

Recommendations

🧪 How to Run This Project

Open JupyterLab

Navigate to the project directory

Run notebooks in order:

notebooks/01_data_cleaning.ipynb
notebooks/02_exploratory_data_analysis.ipynb
notebooks/03_model_training.ipynb
notebooks/04_evaluation.ipynb


Ensure your raw datasets are stored at the paths you provided:

C:\Users\phill\Documents\0.Jobkit internship\Data Science and Statistics\
Projects\Project Task 2- Predicting Energy Consumption Patterns for Smart Grids\
Energy_Consumption_Patterns\Data\raw\raw_time_series\

🚀 Project Goals Achieved

✔ Professional data cleaning pipeline
✔ Thorough visualization-driven EDA
✔ Statistical and ML forecasting
✔ Clear report for academic evaluation
✔ Modular, reusable codebase

📌 License

This project is for educational and research purposes under the Jobkit Data Science Internship.
