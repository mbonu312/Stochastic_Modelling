# Stochastic Option Pricing and Interest Rate Modeling

## Overview
This project implements advanced quantitative finance models for derivative pricing and interest rate forecasting using Python. The analysis focuses on calibrating stochastic volatility and jump-diffusion models to market option data, pricing exotic derivatives through Monte Carlo simulation, and modeling future interest rate dynamics using the Cox-Ingersoll-Ross (CIR) framework.

The project demonstrates practical applications of stochastic processes, numerical optimization, risk-neutral valuation, and financial engineering techniques commonly used by quantitative analysts and derivatives trading desks.

## Objectives
- Calibrate the Heston (1993) stochastic volatility model to market option prices.
- Extend the analysis using the Bates (1996) jump-diffusion model.
- Price Asian and European options under realistic market dynamics.
- Perform Monte Carlo simulations for derivative valuation.
- Construct and interpolate the Euribor term structure.
- Calibrate and simulate the CIR (1985) interest rate model.
- Evaluate future interest rate risk using large-scale simulations.

## Methodology

### 1. Heston Model Calibration
- Calibrated the Heston stochastic volatility model to market option prices.
- Implemented the Lewis (2001) Fourier-based pricing approach.
- Optimized model parameters by minimizing Mean Squared Error (MSE) between market and model prices.
- Evaluated model performance through calibration diagnostics and pricing error analysis.

### 2. Asian Option Pricing
- Priced an At-The-Money (ATM) Asian Call Option using the calibrated Heston parameters.
- Generated 100,000 Monte Carlo simulations under a risk-neutral framework.
- Computed discounted expected payoffs to determine fair option value.
- Applied a client-facing pricing premium to generate the final quoted price.

### 3. Bates Model Calibration
- Extended the Heston framework by incorporating jump processes.
- Calibrated jump intensity, jump size, and jump volatility parameters.
- Compared model-generated option prices with observed market prices.
- Assessed calibration quality using pricing residuals and error metrics.

### 4. Interest Rate Modeling
- Constructed the Euribor yield curve from observed market data.
- Applied cubic spline interpolation to generate weekly interest rate data.
- Calibrated the Cox-Ingersoll-Ross (CIR) model to the term structure.
- Simulated future interest rate paths using 100,000 Monte Carlo runs.
- Estimated confidence intervals and expected future Euribor rates.

## Technologies Used
- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Monte Carlo Simulation
- Stochastic Differential Equations
- Numerical Optimization
- Fourier Transform Methods

## Key Concepts
- Stochastic Volatility Modeling
- Heston Model
- Bates Jump-Diffusion Model
- Asian Option Pricing
- Risk-Neutral Valuation
- Monte Carlo Simulation
- Yield Curve Construction
- CIR Interest Rate Model
- Quantitative Finance
- Financial Engineering

## Results
- Successfully calibrated Heston and Bates models to market option data.
- Estimated fair values for Asian and European derivative contracts.
- Generated realistic future interest rate scenarios.
- Quantified uncertainty through confidence intervals and simulation-based risk metrics.
- Demonstrated the effectiveness of stochastic modeling techniques in derivative pricing and risk management.

## Author
**Christopher Ebuka Mbonu**  
Ph.D. Chemical Engineering | Quantitative Finance Researcher  
Stevens Institute of Technology

## License
This project is intended for educational and research purposes.

