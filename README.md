# rmt-portfolio-optimizatio

## Overview
Classic Markowitz Mean-Variance optimization is notorious for acting as an "error maximizer" in practice. Because financial time series have finite length $T$ relative to the number of assets $N$, empirical covariance matrices are heavily contaminated by estimation noise, leading to unstable weights and poor Out-of-Sample (OOS) risk control.

This project implements a self-contained quantitative pipeline in Python that applies **Random Matrix Theory (Marčenko-Pastur Theorem)** to denoise empirical correlation matrices via eigenvalue clipping. It evaluates the real impact of RMT filtering on the Efficient Frontier, portfolio diversification, and rolling Out-of-Sample volatility across both **Long-Only** and **Long-Short** regimes.

## Key Empirical Results (OOS Rolling Backtest, 2020–2023, N = 151)

| Strategy | Predicted Vol. (IS) | Realized Vol. (OOS) | Risk Forecast Error | Avg. Monthly Turnover |
| :--- | :---: | :---: | :---: | :---: |
| **Long-Only — Raw** | 12.03% | 12.54% | 31.52% | 21.54% |
| **Long-Only — RMT Clean** | 12.30% | 12.75% | 31.98% | 22.92% |
| **Long-Short — Raw** | 6.43% | 17.49% | 59.98% | 275.12% |
| **Long-Short — RMT Clean** | 8.56% | **13.15%** | **33.19%** | **68.70%** |

- **Long-Only:** Non-negativity constraints ($w_i \ge 0$) already act as an implicit shrinkage regularization (Jagannathan & Ma, 2003), resulting in similar OOS volatility and turnover for both matrices.
- **Long-Short:** Without constraints, raw Markowitz heavily overfits the noisy tail of the spectrum. RMT clipping cuts realized OOS volatility by **24.8%** and reduces monthly turnover by **75%**.

## Features
- **Market Data Ingestion (`MarketDataProcessor`):** Automated download of adjusted prices (`yfinance`), liquidity filtering, calendar alignment, and concentration ratio ($Q = T/N$) validation.
- **RMT Denoising (`MarcenkoPasturFilter`):** Dynamic estimation of the noise variance ($\sigma^2$) by minimizing the SSE between the theoretical Marčenko-Pastur PDF and the empirical KDE, followed by trace-preserving eigenvalue clipping.
- **Convex Optimization (`PortfolioOptimizer`):** Global Minimum Variance (GMV) and Target Return portfolios solved via `scipy.optimize.minimize` (`SLSQP`) with analytical gradients and dynamic objective scaling, supporting both Long-Only and Long-Short constraints.
- **Diagnostics & Backtesting:** Spectral bulk visualization, Efficient Frontier comparison, diversification analytics (HHI, Effective Number of Assets, Shannon Entropy), and monthly rolling-window OOS validation.

## Usage
The notebook (`Optimizador_de_carteras_Marcenko_Pastur.ipynb`) is fully self-contained and runs out of the box in **Google Colab** or local **Jupyter** (requires `numpy`, `pandas`, `scipy`, `matplotlib`, and `yfinance`).

## Methodological Limitations
- **Survivorship Bias:** The static universe of 151 US large-cap equities excludes delisted or acquired firms over the 2020–2023 period.
- **Market Frictions:** OOS metrics report gross realized volatility and turnover without modeling transaction costs, slippage, or short-borrowing fees.
