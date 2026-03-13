# StockSense India — AI Stock Market Predictor

A full-stack React + FastAPI web application for predicting Indian stock prices using an ensemble ML model.

## Architecture

```
Stock Predictor/
├── backend/          ← FastAPI + Python ML backend
│   ├── main.py       ← API endpoints + ML pipeline
│   └── requirements.txt
└── frontend/         ← Vite + React frontend
    └── src/
        ├── components/   ← Header, StockSearch, Chart, etc.
        ├── pages/        ← HomePage, AnalysisPage
        ├── hooks/        ← useStockData, usePrediction
        └── services/     ← API client (axios)
```

## Quick Start

### 1. Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Backend runs on: http://localhost:8000

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on: http://localhost:5173

## Features

- 📈 Interactive candlestick chart with SMA/BB overlays
- 🤖 Ensemble AI: Ridge + Random Forest + XGBoost
- 📊 RSI, MACD, Bollinger Bands, ATR technical indicators
- ⚡ Confidence scoring with directional signal
- 🔍 Search all NSE/BSE stocks
- 📉 Model breakdown with RMSE comparison

## Stock Symbol Format

- NSE stocks: `RELIANCE.NS`, `TCS.NS`, `INFY.NS`
- BSE stocks: `RELIANCE.BO`, `TCS.BO`
- Indices: `^NSEI` (NIFTY 50), `^BSESN` (SENSEX)

## Disclaimer

For educational purposes only. Not financial advice.
