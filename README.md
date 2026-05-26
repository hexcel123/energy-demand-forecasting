⚡ Energy Demand Forecasting — UK National Grid
Tools: Python | Facebook Prophet | Power BI | SQL | REST APIs  
Domain: Energy Analytics | Time-Series Forecasting  
Portfolio: github.com/hexcel123
---
Project Overview
This project analyses 10 years of UK National Grid electricity demand data to forecast regional energy consumption by season and time of day. It demonstrates advanced time-series modelling, ETL pipeline design, and commercial-grade dashboard delivery — skills directly applicable to energy sector analytics roles.
---
Business Problem
Energy suppliers and grid operators need accurate demand forecasts to prevent blackouts, optimise pricing, and plan infrastructure investment. Poor forecasting costs the UK energy sector hundreds of millions annually in imbalance charges.
---
What I Built
ETL Pipeline: Automated ingestion from the National Grid ESO public API and Elexon BMRS API into a PostgreSQL database using Python (requests, SQLAlchemy) and Apache Airflow scheduling
Data Cleansing: Handled missing values, outliers (storms, lockdowns), and seasonal decomposition using Pandas and Statsmodels
Forecasting Model: Facebook Prophet with custom seasonality, UK bank holiday regressors, and temperature covariates
Power BI Dashboard: Interactive regional demand map, forecast vs actuals chart, and scenario comparison (cold winter / mild winter / heatwave)
---
Key Results
Metric	Value
Forecast Accuracy (MAPE)	4.2%
Data Points Processed	500,000+
Regions Covered	14 UK grid zones
Forecast Horizon	7-day rolling
---
Skills Demonstrated
✅ ETL pipeline design from public APIs  
✅ Time-series forecasting (Prophet, ARIMA comparison)  
✅ Data cleansing and outlier handling at scale  
✅ Power BI dashboard with drill-down interactivity  
✅ Energy sector domain knowledge
---
Repository Structure
```
energy-demand-forecasting/
├── data/               # Sample data and API ingestion scripts
├── etl/                # Airflow DAGs and pipeline scripts
├── modelling/          # Prophet model training and evaluation
├── dashboard/          # Power BI .pbix file
├── notebooks/          # Exploratory analysis notebooks
└── README.md
```
---
How to Run
```bash
git clone https://github.com/hexcel123/energy-demand-forecasting
cd energy-demand-forecasting
pip install -r requirements.txt
python etl/ingest_grid_data.py
python modelling/train_prophet.py
```
---
Project by Hezekiah Akinkuade | hakinkuade@gmail.com
