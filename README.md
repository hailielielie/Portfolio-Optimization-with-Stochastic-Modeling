# Portfolio Optimization with Stochastic Modeling

This project demonstrates how to construct and evaluate investment portfolios using **stochastic modeling** and **optimization techniques**. We compare Equal-Weight,  Minimum-Variance, and Risk-Adjusted portfolios on historical ETF data *(from 01/01/2018 to 31/12/2024)*, evaluate them out-of-sample, and simulate forward-looking risk using Monte Carlo methods.

[Open the notebook in Google Colab](https://colab.research.google.com/drive/1aEoe1Cj9dk8JLcQ6dS1LMXcF__pWx2A-?usp=sharing)

## Project Overview

- **Goal:** Show how optimization and stochastic processes can improve portfolio construction.  
- **Data:** Daily prices for 5 ETFs (SPY, EFA, IJS, AGG, GLD) from Yahoo Finance (2018–2024).  
- **Methods:**  
  - Efficient Frontier analysis  
  - Constrained portfolio optimization (long-only, ≤50% per asset)  
  - Out-of-sample backtest with rebalancing + transaction costs  
  - Monte Carlo simulation for forward-looking wealth distribution
    
## Results Summary

- **Equal-Weight:** Simple baseline, but inefficient compared to optimized strategies.  
- **Constrained Min-Var:** Safest choice (volatility ~7–8%), Sharpe ≈ 0.45, but lowest returns.  
- **Constrained Risk-Adjusted:** Balanced trade-off with Sharpe ≈ 0.51, slightly higher return for similar risk.  
- **Monte Carlo Simulation:**  
  - Equal-Weight had the highest upside but widest risk spread.  
  - Min-Var was most stable.  
  - Risk-Adjusted provided the best balance between stability and growth.  

## Key Visuals

Efficient Frontier with unconstrained and constrained portfolios:  
![Efficient Frontier](figures/frontier.png)

Out-of-sample backtest:  
![Backtest](figures/backtest.png)

Monte Carlo terminal wealth distribution (3 years ahead):  
![Monte Carlo](figures/mc_hist.png)

## Tech Stack

- **Python** (NumPy, Pandas, Matplotlib)  
- **Finance data**: Yahoo Finance (via `yfinance`)  
- **Optimization**: CVXPY (constrained quadratic optimization)  
- **Simulation**: Monte Carlo with correlated GBM  
