This project implements an end-to-end quantitative trading system for NIFTY 50, developed as part of the ML Engineer + Quantitative Research assignment.
It covers the complete pipeline from data engineering to strategy backtesting, regime detection, and ML-based trade filtering, built locally using VS Code, Jupyter Notebooks, and a Python virtual environment (venv).
Development Environment:
IDE: Visual Studio Code
Notebook Interface: Jupyter (VS Code extension)
Python: 3.11.0
Environment: Virtual Environment (venv)

Repository Structure:
data/        → Raw & processed CSV files  
notebooks/   → Jupyter notebooks (pipeline steps)  
src/         → Modular Python source code  
models/      → Saved ML models  
results/     → Backtest & ML performance metrics  
plots/       → Visualizations  
requirements.txt  
README.md

Data Pipeline:
Data: NIFTY 50 Spot, Futures (with rollover), Options Chain (ATM, ±1, ±2)
Interval: 5-minute
Processing: Missing values, outliers, timestamp alignment, ATM calculation
Output: Unified dataset combining spot, futures, and options data

Feature Engineering:
Technical Indicators: EMA (5), EMA (15)
Options Greeks (Black–Scholes, RFR = 6.5%): Delta, Gamma, Theta, Vega, Rho

Derived Features:Average IV, IV Spread, PCR (OI & Volume based),Futures Basis, Returns (Spot & Futures), Delta Neutral Ratio, Gamma Exposure

Market Regime Detection:
Model: Hidden Markov Model (HMM – 3 states)
Regimes: Uptrend (+1), Sideways (0), Downtrend (−1)
Inputs: IV metrics, PCR, ATM Greeks, Futures Basis, Spot Returns
Outputs: Regime overlay chart, transition matrix, regime statistics

Trading Strategy:
EMA 5/15 crossover with regime filter
Long: EMA(5) > EMA(15) & Regime = +1
Short: EMA(5) < EMA(15) & Regime = −1
No trades in sideways regime

Backtesting:
Train: First 70%
Test: Last 30%
Metrics: Return, Sharpe, Sortino, Calmar, Max Drawdown, Win Rate, Profit Factor

Machine Learning Enhancement:
Objective: Predict trade profitability (binary classification)
Models: XGBoost, LSTM (10-candle sequence)
ML Filter: Trades executed only if predicted probability > 0.5
Comparison: Baseline vs ML-enhanced strategy

High-Performance Trade Analysis:
Outlier trades identified using Z-score (> 3σ)

Compared outliers vs normal trades across:
Regime
IV & Greeks
Time of day
Trade duration
Visual analysis using scatter plots, box plots, and heatmaps
