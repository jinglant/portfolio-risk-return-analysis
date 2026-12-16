# Risk, Return & Portfolio Concentration in U.S. Equities

### Quantitative Research | Statistical Inference | Python

## Project Overview

An independent research project examining the historical relationship between equity volatility, average returns, and portfolio concentration across nine U.S. equities.

Developed as an individual final project for ECON 5322 – Open Source Programming at the University of Connecticut.

## Dataset

- Historical period: 2019–2023
- Nine equities across technology, healthcare, and industrials
- 1,257 daily return observations per equity
- Data source: Yahoo Finance

## Research Methodology

- Exploratory data analysis
- Ordinary Least Squares (OLS) regression
- Hypothesis testing
- Leave-one-out sensitivity analysis
- Mean-variance portfolio optimization
- Herfindahl-Hirschman Index (HHI) concentration analysis

## Key Findings

| Regression metric | Including NVDA | Excluding NVDA |
|---|---:|---:|
| R-squared | 0.586 | 0.209 |
| Estimated slope | 0.1016 | 0.0584 |
| P-value | 0.0163 | 0.2549 |

Excluding NVIDIA substantially weakened the observed relationship between volatility and average returns, demonstrating the influence an exceptional observation can have on statistical inference.

Portfolio optimization across 160 risk ceilings also demonstrated that maximizing historically estimated returns can produce extreme portfolio concentration.

## Technologies

Python, pandas, NumPy, SciPy, Matplotlib, yfinance, Google Colab.

## Limitations

The regression uses nine stock-level observations from a non-randomly selected sample. Results reflect historical associations rather than causal relationships or forecasts of future performance.

## Related Research

This independent project extends my baseline quantitative optimization work from the collaborative BADM 3301 Business Modeling project: [Equity Portfolio Optimization](https://github.com/jinglant/equity-portfolio-optimization).

## Author

Jacek Inglant  
University of Connecticut | Economics & Analytics  
ECON 5322 – Fall 2026

Developed for academic and educational purposes.
