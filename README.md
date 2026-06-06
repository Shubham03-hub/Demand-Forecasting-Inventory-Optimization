# Demand Forecasting & Inventory Optimization

A Machine Learning-powered inventory management solution that forecasts product demand, optimizes inventory levels, calculates safety stock, and recommends reorder points to improve supply chain efficiency.

---

## Project Overview

Efficient inventory management is critical for reducing stockouts, minimizing holding costs, and improving customer satisfaction.

This project leverages Machine Learning and Inventory Optimization techniques to:

- Forecast future demand using historical sales data
- Optimize inventory levels
- Calculate Safety Stock
- Determine Reorder Points
- Analyze forecast accuracy
- Provide visual insights through dashboards

---

## Business Problem

Organizations often struggle with:

- Overstocking inventory
- Frequent stockouts
- Inaccurate demand planning
- Increased storage costs
- Poor inventory turnover

This solution helps businesses make data-driven inventory decisions by combining demand forecasting and inventory optimization techniques.

---

## Tech Stack

### Programming & Analytics
- Python
- Pandas
- NumPy

### Machine Learning
- Scikit-Learn
- XGBoost

### Visualization
- Matplotlib
- Seaborn
- Plotly

### Dashboarding
- Streamlit

### Experiment Tracking
- MLflow

### Model Persistence
- Pickle

---

##  Project Structure

```text
DEMAND-FORECASTING-INVENTORY-OPTIMIZATION
│
├── config/
├── dashboards/
│   ├── app.py
│   ├── forecast.py
│   └── inventory.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── logs/
│
├── models/
│   ├── best_model.pkl
│   └── xgboost_forecast.pkl
│
├── notebooks/
│
├── reports/
│   └── forecast_output.csv
│
├── src/
├── tests/
│
├── health_check.py
├── main.py
├── run_project.py
├── requirements.txt
└── README.md
```

---

## Dashboard Preview

### Demand Forecasting & Inventory Optimization Dashboard

![Dashboard](screenshots/demand_forecasting_inventory_optimization.png)

### Actual vs Predicted Demand

![Actual vs Predicted](screenshots/actual_vs_predicted.png)

### Demand Trend Analysis

![Demand Trend](screenshots/demand_trend.png)

### Forecast Error Distribution

![Forecast Error Distribution](screenshots/forecast_error_distribution.png)

### Reorder Point Analysis

![Reorder Point Analysis](screenshots/reorder_point_analysis.png)

### Safety Stock vs Forecast

![Safety Stock vs Forecast](screenshots/safety_stock_vs_forecast.png)

---

##  Key Features

### Demand Forecasting
- Historical demand analysis
- Future demand prediction
- Trend visualization
- Forecast accuracy evaluation

### Inventory Optimization
- Safety stock calculation
- Reorder point determination
- Inventory risk analysis
- Stock planning recommendations

### Machine Learning
- XGBoost forecasting model
- Model evaluation
- Forecast error analysis
- Saved production-ready models

### Monitoring
- MLflow experiment tracking
- Health checks
- Logging support

---

## Forecasting Workflow

1. Load historical sales data
2. Clean and preprocess data
3. Train forecasting model
4. Generate future demand predictions
5. Evaluate model performance
6. Calculate inventory metrics
7. Visualize insights through dashboards

---

## Inventory Optimization Metrics

### Safety Stock

Maintains a buffer against demand uncertainty.

### Reorder Point

Determines when new inventory should be ordered.

### Forecast Accuracy

Measures model performance and prediction quality.

### Inventory Risk

Identifies potential stockout scenarios.

---

##  Machine Learning Model

### Model Used
- XGBoost Regressor

### Model Artifacts

```text
models/
├── best_model.pkl
└── xgboost_forecast.pkl
```

---

##  Sample Insights

- Forecast future product demand
- Identify demand trends
- Reduce stockout risk
- Improve inventory planning
- Optimize reorder schedules
- Support data-driven supply chain decisions

---

## ▶️ Run the Application

### Launch Streamlit Dashboard

```bash
streamlit run dashboards/app.py
```

### Run Complete Pipeline

```bash
python run_project.py
```

---

##  Future Enhancements

- Real-time demand forecasting
- Multi-product inventory planning
- Automated replenishment recommendations
- Cloud deployment
- Interactive KPI dashboards
- Advanced forecasting models (LSTM, Prophet)

---

## Author

**Shubham Panchal**
- Data Analytics | Data Science 
- AI | Machine Learning & Business Intelligence.
LinkedIn: https://linkedin.com/in/shubham-panchal-a100282a8

