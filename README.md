# DLM Tutorial

A self-contained Jupyter notebook series teaching **Dynamic Linear Models (DLMs)** through applied marketing and demand-forecasting problems. Students build intuition by doing — each notebook introduces theory, walks through a worked example, and ends with exercises and a mini-project.

---

## Intended Audience

Graduate students in industrial engineering, operations research, statistics, or adjacent quantitative disciplines who are comfortable with:

- Linear algebra (matrix multiplication, eigenvectors)
- Probability theory (Bayes' theorem, Gaussian distributions)
- Basic Python and NumPy

No prior time-series or state-space modeling experience is required. The series is self-contained, starting from first principles.

---

## Expected Outcomes

By completing this tutorial, students will be able to:

- Derive and implement the Kalman filter and RTS smoother from scratch
- Fit local-level, local linear trend, and Fourier seasonal DLMs using `statsmodels`
- Build dynamic regression models with time-varying coefficients
- Estimate DLM parameters via maximum likelihood and discount factors
- Specify and sample Bayesian DLMs using `PyMC` and interpret posterior distributions
- Apply diagnostic checks (ACF, Ljung-Box, normality) to assess model fit
- Compare competing models using log-likelihood, AIC/BIC, and Bayes factors
- Translate business forecasting problems into appropriate DLM specifications

---

## References

This tutorial is grounded in two primary texts:

1. **West, M., & Harrison, J.** (1997). *Bayesian Forecasting and Dynamic Models* (2nd ed.). Springer.
   The foundational reference for the Bayesian treatment of state-space models, discount factors, and conjugate updating. Notation and model formulations throughout this series follow W&H.

2. **Petris, G., Petrone, S., & Campagnoli, P.** (2009). *Dynamic Linear Models with R*. Springer.
   A practical companion that bridges DLM theory to implementation. The residual diagnostic framework (§2.6) and MCMC-based parameter estimation (§4.4–4.5) draw directly from this text.

---

## Notebook Series

| Notebook | Topic |
|---|---|
| `00_setup.ipynb` | Environment setup and notation reference |
| `01_baseline_demand.ipynb` | Local level model — Kalman filter, smoothing, forecasting |
| `02_growth_and_trends.ipynb` | Local linear trend — modeling demand with momentum |
| `03_seasonality.ipynb` | Fourier seasonal DLM — capturing weekly/annual patterns |
| `04_advertising_effects.ipynb` | Dynamic regression — time-varying advertising elasticity |
| `05_parameter_estimation.ipynb` | MLE and discount factors — learning noise parameters from data |
| `06_bayesian_dlm.ipynb` | Bayesian DLM — full posterior inference with PyMC |

Solutions to all exercises are in `solutions/`.

---

## Quickstart

```bash
pip install -e ".[tutorial]"
jupyter lab notebooks/
```

Start with `00_setup.ipynb`. Work through the notebooks in order — each builds on the previous.

---

## Dependencies

- Python 3.11+
- `statsmodels >= 0.14`
- `pymc >= 5.0`
- `arviz >= 0.17`
- `numpy`, `scipy`, `matplotlib`, `pandas`

All dependencies are declared in `pyproject.toml`.
