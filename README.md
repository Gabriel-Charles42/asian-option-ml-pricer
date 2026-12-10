# asian-option-ml-pricer

# Neural Network substitute for Asian Option Pricing

A machine learning model built to bypass slow Monte Carlo simulations when pricing path-dependent Asian call options.

## Overview
Unlike standard European options, Asian options depend on the average price of the underlying asset over time and lack a simple closed-form Black-Scholes solution. While Monte Carlo simulations solve this accurately, running thousands of paths per contract is computationally expensive for real-time pricing.

This project trains a Multi-Layer Perceptron (MLP) on 10,000 synthetic Geometric Brownian Motion simulations to approximate Asian option prices in microseconds.

## Benchmark Results (2,000 Test Contracts)
* **Monte Carlo Runtime (2,000 paths/option):** [0.99947] seconds
* **Neural Network Inference Runtime:** [0.00301s] seconds
* **Speedup:** **[4,564]x faster**
* **Accuracy ($R^2$ Score):** [0.99947]
* **Mean Absolute Error (MAE):** $[0.351]

## Visuals
![Predicted vs Actual Option Prices](1_accuracy_scatter.png)
![Monte Carlo vs ML Speed Comparison](2_speed_comparison.png)

## Tech Stack
* **Simulation:** NumPy (Vectorized Geometric Brownian Motion)
* **Machine Learning:** Scikit-Learn (`MLPRegressor`, `StandardScaler`)
* **Visualization:** Matplotlib
