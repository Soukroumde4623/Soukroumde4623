# Marcellin Soukroumde Quantitative Finance & Systems Engineering

I am a quantitative finance engineering student currently pursuing a double degree in **Financial Engineering and Applied Mathematics at ENSIMAG** (Grenoble INP - UGA) in France

My work sits at the intersection of stochastic calculus, low-latency systems engineering, and market microstructure. I specialize in translating mathematical pricing and statistical models into resilient, production-grade infrastructure capable of operating under live market constraints.

---


## Core Competencies

- **Derivatives Pricing & Structuring**  
  Implementation of option pricing frameworks and interest rate term-structure models-from Cox-Ross-Rubinstein (CRR) binomial trees and variance-reduced Monte Carlo engines to Vasicek and Cox-Ingersoll-Ross (CIR) short-rate models. Strong focus on calibration stability, numerical convergence, and Greeks sensitivity analysis.

- **Systematic Trading & Quantitative Risk**  
  Walk-forward backtesting engines and portfolio optimization frameworks (Markowitz, Black-Litterman, Risk Parity) incorporating transaction costs and turnover. On the risk side, I model tail exposure using parametric/historical VaR, CVaR, stress testing, Gaussian Mixture Models (GMM) for regime detection, and credit risk metrics (PD/LGD/EAD).

- **Quantitative Infrastructure & Low-Latency Engineering**  
  Design of modular software backbones that take research from prototype to production: asynchronous event loops, REST APIs for real-time model serving, containerized microservices (Docker), and automated CI/CD pipelines. I pair **Python** for rapid statistical prototyping with **C++** for performance-critical pricing and simulation kernels.

---

## Technical Stack

| Domain | Technologies & Libraries |
|---|---|
| **Languages** | C++ (STL, Eigen, Boost, QuantLib), Python, SQL, R, Go, Solidity, Shell |
| **Quantitative & Scientific** | NumPy, pandas, SciPy, statsmodels, arch, scikit-learn, Matplotlib, Plotly |
| **Machine Learning & NLP** | PyTorch, Hugging Face Transformers, FinBERT, Gaussian Mixture Models |
| **Infrastructure & Backend** | Linux, Docker, Nginx, GitHub Actions, Django, Flask, React |
| **Data & Tooling** | PostgreSQL, SQLite, Git, LaTeX |

---

## Selected Projects & Research

### 1. [Walk-Forward Portfolio Allocation Backtest](https://github.com/Soukroumde4623/walkforward-portfolio) (Python)
Out-of-sample comparison of seven allocation methods on 20 US stocks, 1992 to 2022:
- Implemented minimum variance, maximum Sharpe, risk parity, HRP and Black-Litterman, with Ledoit-Wolf covariance shrinkage.
- Built a monthly rebalancing engine with proportional transaction costs, one-day execution lag and a test against look-ahead bias.
- Tested Sharpe ratio differences with a stationary bootstrap: no method significantly beats equal weight.

### 2. [Derivatives Pricing & Short-Rate Modeling Library](https://github.com/Soukroumde4623/ratepricer) (C++ / Python)
Engineered a quantitative pricing library for vanilla/exotic options and interest rate dynamics:
- Implemented CRR binomial lattices and Monte Carlo engines with variance reduction techniques (antithetic variates, control variates).
- Modeled short-rate dynamics using **Vasicek** and **CIR** stochastic differential equations, including yield curve calibration and finite-difference Greeks computation.

### 3. [Volatility Forecasting & Volatility-Target Index](https://github.com/Soukroumde4623/volatility-target-index) (Python)
Seven volatility forecasts compared out of sample on the S&P 500 since 1993, then used to run a 10% volatility index:
- Estimated GARCH and GJR-GARCH by quasi-maximum likelihood, alongside EWMA, HAR and VIX-based forecasts.
- Compared forecasts with QLIKE losses and Diebold-Mariano tests: GARCH-type models significantly beat EWMA.
- Built index rules with exposure cap, execution lag, trading buffer and transaction costs.

### 4. [XVA Engine for Interest Rate Swaps](https://github.com/Soukroumde4623/xva-engine) (Python)
Counterparty exposure and CVA, DVA and FVA on a netted swap portfolio:
- Simulated exposures under a Hull-White model fitted to the US Treasury curve, checked against closed-form swaption prices.
- Modeled netting, margin calls with a 10-day margin period of risk, and wrong-way risk.
- Bootstrapped default curves from CDS spreads (illustrative) and computed CVA sensitivities.

### 5. [PD Model & Validation](https://github.com/Soukroumde4623/pd-model-validation) (Python)
Probability of default model on 30,000 credit card clients, following the steps of a bank's internal model:
- Built a weight-of-evidence scorecard and a 7-grade rating scale with a margin of conservatism.
- Validated discrimination and calibration out of sample (AUC 0.757, DeLong intervals, Jeffreys and Hosmer-Lemeshow tests).
- Implemented Basel IRB risk weights, checked against the Basel Committee's published examples.

### 6. [Cross-Sectional Alpha Research](https://github.com/Soukroumde4623/cross-sectional-alpha) (Python)
Six classic equity signals tested on about 1,100 NASDAQ stocks, with hypotheses fixed in advance:
- Built rank-normalised, beta-neutral scores, including a reversal signal on PCA residual returns.
- Measured rank ICs with Newey-West t-statistics, corrected for multiple testing (Holm), with costs and turnover.
- Kept a 2022-2023 holdout period: only one signal out of six survived, both reversal signals vanished.

### 7. [Backtest Overfitting](https://github.com/Soukroumde4623/backtest-overfitting) (Python)
Statistical tests that separate a real trading edge from the luck of trying many strategies:
- Implemented the Deflated Sharpe ratio, the probability of backtest overfitting, White's Reality Check and Hansen's SPA.
- Checked their false-discovery rate and power by simulation: a naive test finds an edge in pure noise 99% of the time after 100 trials.
- Applied them to 126 timing rules on the S&P 500: no evidence of skill against buy and hold at equal risk.

### 8. [VaR & Expected Shortfall Backtesting](https://github.com/Soukroumde4623/var-backtesting) (Python)
Six market risk models forecasting daily VaR and Expected Shortfall on the S&P 500, 1994 to 2022, tested like a model validation team would:
- Implemented historical simulation, EWMA, GARCH(1,1) with Student t errors and filtered historical simulation, with a test against look-ahead bias.
- Ran Kupiec, Christoffersen, Basel traffic light and Du-Escanciano ES backtests, each checked against an independent reference.
- Found that every model underestimates the risk: only filtered historical simulation passes the VaR tests at 97.5%.

### 9. [Personal Loan Acceptance Scoring](https://github.com/Soukroumde4623/Credit-Risk) (joint project)
Full-stack application predicting which bank customers accept a personal loan offer:
- Benchmarked a Gaussian Mixture Model against six classifiers (including Logistic Regression, Random Forest and Gradient Boosting) using custom SMOTE resampling to address class imbalance.
- Exposed real-time acceptance probabilities via a containerized REST API (Docker, Nginx) paired with an interactive dashboard.

### 10. FinSent Financial NLP & Sentiment Alpha Pipeline
Developed an alternative-data pipeline extracting directional market signals from financial news streams:
- Fine-tuned **FinBERT** on domain-specific financial corpora to score institutional news flow in real time.
- Deployed an API-driven inference service feeding time-series sentiment indicators for systematic strategy integration.

### 11. Empirical Asset Pricing Research
Co-authoring an empirical finance paper titled *"Do Traditional Asset Pricing Models Explain Bank Valuation in Emerging Green Finance Markets?"* (currently under peer review), investigating multi-factor pricing anomalies and valuation dynamics across emerging-market banking equities.

---

## Education & Experience

**ENSIMAG Grenoble INP - UGA (France)** | *2026 – Present*  
Engineering Degree in Financial Engineering and Applied Mathematics *(Double Degree)*  
Relevant Coursework: Stochastic Calculus, Derivatives Pricing, Numerical Methods in Finance, Convex Optimization, Time Series Analysis.  
*Active member of Finance ENSIMAG.*

**ENSIAS - Mohammed V University (Morocco)** | *2024 - 2026*  
Engineering Degree in Digital Engineering for Finance **Graduated 1st in Class**  
*Head of Training, ENSIAS FinTech Club: Led quantitative workshops on financial modeling, algorithmic trading, and risk management.*

**Industry Experience**
- **Data Scientist Intern** Smart Automation Technologies *(Jul 2025 – Sep 2025)*
- **Data Science Intern** 3D Smart Factory *(Jul 2024 – Sep 2024)*: Automated quantitative financial scoring pipelines in Python and evaluated 50+ early-stage ventures for an investment committee.

---

## Career Objective

I am currently seeking a **3-month internship or gap-year placement starting in 2027** within a front-office, market-making, or systematic investment team as a:
- **Quantitative Developer**
- **Quantitative Trader**
- **Structurer / Quantitative Analyst**

I am particularly interested in roles where mathematical modeling, execution optimization, and high-performance software engineering converge to solve complex pricing and trading problems.

---

## Contact

- **Email:** [soukroumdem777@gmail.com](mailto:soukroumdem777@gmail.com)
- **GitHub:** [github.com/Soukroumde4623](https://github.com/Soukroumde4623)
- **LinkedIn:** [linkedin.com/in/marcellin-soukroumde-889134238](https://linkedin.com/in/marcellin-soukroumde-889134238)
