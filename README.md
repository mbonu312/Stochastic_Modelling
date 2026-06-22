# Quantitative Finance Projects

## Project 1: Stochastic Volatility Modeling and Asian Option Pricing

### Overview
This project focuses on the calibration and application of the Heston (1993) stochastic volatility model for pricing equity derivatives. The objective was to capture the dynamic behavior of market volatility more accurately than traditional constant-volatility models and use the calibrated model to value an over-the-counter (OTC) Asian call option.

### Key Objectives
- Calibrate the Heston stochastic volatility model to observed market option prices.
- Estimate model parameters using Fourier-based option pricing techniques.
- Evaluate model fit against real market data.
- Price an At-The-Money (ATM) Asian call option using Monte Carlo simulation.
- Apply risk-neutral valuation techniques to determine fair market value.

### Methodology
- Processed market option data across multiple strike prices and maturities.
- Implemented the Lewis (2001) Fourier transform approach for Heston option pricing.
- Developed an optimization framework using Mean Squared Error (MSE) minimization to calibrate model parameters.
- Generated 100,000 Monte Carlo simulations of stock price paths under stochastic volatility dynamics.
- Calculated path-dependent Asian option payoffs and discounted expected cash flows to present value.

### Key Concepts
- Heston Stochastic Volatility Model
- Risk-Neutral Valuation
- Characteristic Functions
- Fourier-Based Pricing
- Monte Carlo Simulation
- Option Calibration and Optimization

### Results
- Successfully calibrated the Heston model to market option prices.
- Obtained optimized volatility and variance process parameters.
- Priced a 20-day ATM Asian Call Option using simulated stock paths.
- Estimated the fair option value and incorporated transaction fees for client pricing.

### Technologies
Python, NumPy, Pandas, SciPy, Matplotlib, Optimization Algorithms, Monte Carlo Methods

---

## Project 2: Jump-Diffusion Option Pricing and Interest Rate Risk Modeling

### Overview
Building upon the stochastic volatility framework developed in Project 1, this project introduces jump processes and interest rate modeling to better capture real-world market dynamics. The project combines the Bates (1996) jump-diffusion model for option valuation with the Cox-Ingersoll-Ross (CIR) model for term-structure and interest-rate forecasting.

### Key Objectives
- Extend stochastic volatility modeling through the Bates jump-diffusion framework.
- Capture sudden market shocks and discontinuous price movements.
- Calibrate jump parameters using market option data.
- Construct and analyze the Euribor yield curve.
- Calibrate the CIR interest-rate model to market rates.
- Forecast future interest-rate behavior using Monte Carlo simulation.

### Methodology

#### Bates Model Calibration
- Extended the Heston framework by incorporating Poisson-driven jump processes.
- Calibrated jump intensity, average jump size, and jump volatility parameters.
- Applied a two-stage optimization procedure consisting of brute-force search followed by local minimization.
- Evaluated model accuracy through pricing residuals and calibration diagnostics.

#### Interest Rate Modeling
- Constructed the Euribor term structure from observed market rates.
- Applied cubic spline interpolation to generate weekly interest-rate observations.
- Calibrated CIR model parameters using least-squares optimization.
- Simulated 100,000 future interest-rate paths over a one-year horizon.
- Computed confidence intervals and expected future Euribor rates.

### Key Concepts
- Bates Jump-Diffusion Model
- Stochastic Volatility with Jumps
- Yield Curve Construction
- Euribor Term Structure
- Cox-Ingersoll-Ross (CIR) Model
- Interest Rate Forecasting
- Monte Carlo Risk Analysis

### Results
- Improved option pricing performance by accounting for sudden market jumps.
- Generated calibrated jump-diffusion parameters consistent with market observations.
- Successfully modeled the Euribor yield curve and forward rates.
- Forecasted future interest-rate distributions and quantified uncertainty using confidence intervals.
- Evaluated the impact of future interest-rate movements on derivative pricing and financial products.

### Technologies
Python, NumPy, Pandas, SciPy, Matplotlib, Monte Carlo Simulation, Yield Curve Modeling, Optimization Techniques

---

## Overall Project Impact

Together, these projects provide a comprehensive framework for quantitative finance applications involving derivative pricing, volatility modeling, and interest-rate risk management. The work demonstrates practical implementation of stochastic differential equations, numerical optimization, Monte Carlo simulation, Fourier-transform pricing methods, and financial risk analysis using Python. The projects replicate workflows commonly used by quantitative analysts, derivatives traders, risk managers, and financial engineers in investment banks, hedge funds, and asset management firms.