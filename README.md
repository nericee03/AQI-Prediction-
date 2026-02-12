# AQI Prediction in India (GWO-Optimized Random Forest)

Air pollution is a major concern in India, and accurate Air Quality Index (AQI) prediction is essential for public health awareness and policy decisions. This project improves AQI forecasting by using the **Grey Wolf Optimizer (GWO)** to optimize a **Random Forest** model, helping capture complex pollutant patterns more effectively than basic statistical or single ML approaches. :contentReference[oaicite:0]{index=0}

---

## Project Overview
This system predicts AQI using a pipeline that combines:
- **Historical AQI + meteorological + pollutant data** (CSV)
- **Real-time air quality data** collected via **web scraping**
- **Random Forest model** with hyperparameters tuned using **GWO**
- **Evaluation using Mean Squared Error (MSE)** :contentReference[oaicite:1]{index=1} :contentReference[oaicite:2]{index=2}

---

## Key Features
- ✅ Data collection from historical datasets (CSV) + real-time scraping :contentReference[oaicite:3]{index=3}  
- ✅ Data preprocessing: cleaning, normalization, outlier handling, reshaping :contentReference[oaicite:4]{index=4}  
- ✅ Hyperparameter optimization using GWO for improved accuracy :contentReference[oaicite:5]{index=5}  
- ✅ AQI prediction using Random Forest :contentReference[oaicite:6]{index=6}  
- ✅ Model evaluation using MSE :contentReference[oaicite:7]{index=7}  
- ✅ Deployment-ready for real-time AQI monitoring :contentReference[oaicite:8]{index=8}  

---

## System Modules
1. **Data Collection Module** (Web scraping + CSV ingestion) :contentReference[oaicite:9]{index=9}  
2. **Data Preprocessing Module** (cleaning, normalization, feature prep) :contentReference[oaicite:10]{index=10}  
3. **GWO Optimization Module** (tunes Random Forest hyperparameters) :contentReference[oaicite:11]{index=11}  
4. **AQI Prediction Module** (Random Forest training + inference) :contentReference[oaicite:12]{index=12}  
5. **Evaluation Module** (MSE + comparison with baselines) :contentReference[oaicite:13]{index=13}  
6. **Deployment Module** (real-time predictions via web app/API) :contentReference[oaicite:14]{index=14}  

---

## Dataset & Inputs
The model uses a mix of pollutant and weather variables (example):
- Pollutants: **PM2.5, PM10, CO, NO₂**  
- Weather: **temperature, humidity, wind speed** :contentReference[oaicite:15]{index=15} :contentReference[oaicite:16]{index=16}  

Data sources:
- **Historical data** stored in CSV
- **Real-time data** collected via scraping from monitoring sources :contentReference[oaicite:17]{index=17} :contentReference[oaicite:18]{index=18}  

---

## Methodology (High Level)
1. Collect historical + real-time data  
2. Preprocess (clean, normalize, feature engineering, split) :contentReference[oaicite:19]{index=19}  
3. Run **GWO** to search best Random Forest hyperparameters :contentReference[oaicite:20]{index=20}  
4. Train optimized Random Forest  
5. Evaluate with **MSE** and analyze results :contentReference[oaicite:21]{index=21}  

---

## Tech Stack (Suggested)
- **Python**
- `pandas`, `numpy`, `scikit-learn`
- Web scraping: `requests`, `beautifulsoup4` (or `selenium` if needed)
- (Optional) API/UI: `FastAPI` / `Flask`, `Streamlit`

---

## Folder Structure (Recommended)
```bash
aqi-gwo-rf/
│── data/
│   ├── raw/                # raw CSV files
│   ├── processed/          # cleaned + transformed data
│── notebooks/              # experiments, EDA
│── src/
│   ├── data_collection.py
│   ├── preprocessing.py
│   ├── gwo_optimizer.py
│   ├── train.py
│   ├── predict.py
│   ├── evaluate.py
│── models/                 # saved model artifacts
│── reports/                # figures, results
│── requirements.txt
│── README.md
