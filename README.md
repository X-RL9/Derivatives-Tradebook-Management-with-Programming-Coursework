**Overview:**

Acting as a derivatives trader managing a book of vanilla options on a fictional equity (Orinoco Co.), this project builds a full derivatives risk management pipeline in Python — from implied volatility extraction through to Monte Carlo P&L simulation and regulatory risk metrics.

**What the code does:**

1. Implied volatility surface

Uses the Black-Scholes-Merton equation to back out implied volatility from a dataset of market option prices, filtering extreme values, and visualises the result as a 3D surface plot.

2. Local volatility model calibration

Calibrates a Stochastic Volatility Inspired (SVI) model to the implied volatility surface — chosen over a quadratic model given the equity options context — and simulates daily spot price paths over one year.

3. Monte Carlo P&L simulation

Simulates the price and delta of the options book across all scenarios, producing P&L histograms for both a naked position and a daily delta-hedged position.

4. Risk metrics

Calculates one-year Value at Risk (VaR) and Expected Shortfall (ES) at 99% confidence for both strategies, using distribution skewness and kurtosis to justify the methodology.

**Key finding:**

Delta hedging drastically reduces the variance of the P&L distribution and both risk metrics, but does not make the position profitable — it reduces volatility of outcomes rather than generating returns.

**Libraries used:**

numpy, scipy, pandas, matplotlib
