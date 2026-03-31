# TimeSeries_Forecasting
Time series forecasting model to predict average monthly prices 12 months ahead using Facebook Prophet. Includes data cleaning, model evaluation, and full deployment architecture across Django, FastAPI, Next.js, and React Native.
# 📈 Monthly Price Forecasting with Prophet

A time series forecasting solution to predict **average monthly prices for the next 12 months** using historical price data. Built as part of a data science assessment covering the full ML lifecycle — from data cleaning to production deployment architecture.

---

## 🎯 Objective

Develop a reliable forecasting model that:
- Cleans and prepares historical monthly price data
- Predicts average monthly prices 12 months into the future
- Evaluates model performance using standard regression metrics
- Provides actionable business recommendations based on predictions

---

## 📁 Project Structure

```
├── price_forecasting.ipynb     # Main notebook — all code + written answers
├── price_data.csv              # Input dataset (date, avg_monthly_price)
├── requirements.txt            # Python dependencies
├── README.md                   # This file
└── plots/
    ├── 01_raw_timeseries.png       # Historical price trend
    ├── 02_actual_vs_predicted.png  # Model validation on test set
    ├── 03_forecast_12months.png    # 12-month future forecast
    └── 04_components.png           # Trend + seasonality decomposition
```

---

## 📊 Dataset

| Column | Description |
|---|---|
| `date` | Timestamp in ISO 8601 format (YYYY-MM-DD), monthly frequency |
| `avg_monthly_price` | Average price for that month |

- **Source**: Provided as `price_data.csv`
- **Frequency**: Monthly
- **Start Date**: January 2005

---

## 🛠️ Methodology

### 1. Data Cleaning (Q1)
- Parsed dates and sorted chronologically
- Detected missing values and forward-filled gaps
- Identified outliers using the IQR method and applied Winsorization (capping)
- Validated data integrity before modelling

### 2. Model — Facebook Prophet (Q2)
**Why Prophet?**
- Purpose-built for business time series with trend + seasonality
- Robust to missing data and outliers out of the box
- Automatically detects yearly seasonality patterns
- Provides 95% confidence intervals on all forecasts
- Minimal hyperparameter tuning required compared to ARIMA/SARIMA
- Interpretable component decomposition (trend, seasonality)

**Key Configuration:**
```python
Prophet(
    yearly_seasonality=True,
    seasonality_mode='multiplicative',
    changepoint_prior_scale=0.05
)
```

### 3. Evaluation (Q3)
- Train/test split: last 12 months held out as test set
- Retrained on full dataset for final 12-month future forecast

**Metrics used:**
| Metric | Description |
|---|---|
| MAE | Mean Absolute Error — average error in original price units |
| RMSE | Root Mean Squared Error — penalises large errors more heavily |
| MAPE | Mean Absolute Percentage Error — intuitive % error for business reporting |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

```bash
git clone https://github.com/yourusername/monthly-price-forecasting.git
cd monthly-price-forecasting
pip install -r requirements.txt
```

### Run

```bash
jupyter notebook price_forecasting.ipynb
```

> ⚠️ Update the CSV file path in **Cell 3** before running.

Then: `Kernel → Restart & Run All`

---

## 📦 Requirements

```
prophet
pandas
numpy
matplotlib
scikit-learn
jupyter
```

Install all at once:
```bash
pip install prophet pandas numpy matplotlib scikit-learn jupyter
```

---

## 🏗️ Deployment Architecture (Q6–Q8)

### Django (Production API)
- Model serialized with `joblib` and loaded as a singleton on startup
- REST endpoint built with Django REST Framework (DRF)
- Celery + Redis for scheduled monthly retraining jobs
- PostgreSQL for storing prediction logs and audit trail

### FastAPI (Real-Time Inference)
- Lightweight async inference microservice
- Auto-generated OpenAPI/Swagger documentation at `/docs`
- Deployed as a separate Docker container

### Next.js (Web Frontend)
- Server-Side Rendering (SSR) for always-fresh forecasts
- API routes act as a proxy to hide backend keys
- Charts rendered with Recharts

### React Native (Mobile)
- Forecast fetched on mount via `useEffect`
- Charts rendered with Victory Native
- API keys stored securely via Expo SecureStore

```
Client (Next.js / React Native)
        ↓
  API Gateway (Nginx / Kong)
        ↓
Django (auth, logging, retraining)  ←→  FastAPI (inference)
        ↓
  Prophet Model (pkl)  +  PostgreSQL
```

---

## 📡 Model Monitoring (Q9)

| Concern | Tool |
|---|---|
| Experiment tracking | MLflow |
| Drift detection | Evidently AI |
| Dashboards | Grafana + Prometheus |
| Job scheduling | Celery + Airflow |
| Alerting | Slack Webhooks / PagerDuty |
| Model versioning | MLflow Model Registry |

**Retraining triggers:**
- Scheduled: monthly automated retraining
- Triggered: if MAPE exceeds 15% for 3 consecutive months
- Shadow deployment: new model runs in parallel for 1 month before promotion

---

## 💡 Business Recommendations (Q4–Q5)

**If prices are forecast to rise:**
- Pre-purchase inventory ahead of increases
- Lock in long-term fixed-price supplier contracts
- Hedge using futures contracts where applicable

**If prices are forecast to fall:**
- Operate on lean inventory to benefit from lower future costs
- Renegotiate contracts with price-revision clauses

**Measuring effectiveness:**
- Track actual vs forecast variance monthly
- Compute cost savings vs market spot price
- Use SPC control charts to detect procurement cost anomalies

---

## 👤 Author

**Your Name**  
[LinkedIn](https://www.linkedin.com/in/saieeshwar/) · [GitHub](https://github.com/eesh08)

---

## 📄 License

This project was developed as part of a data science hiring assessment.

