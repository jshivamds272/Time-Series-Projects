# Time Series Modelling Projects

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/) [![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange?logo=jupyter&logoColor=white)](https://jupyter.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A collection of Jupyter notebooks exploring time series analysis, statistical forecasting, deep learning, and survival analysis. Examples cover time-dependent patterns such as trend, seasonality, stationarity, and autocorrelation.

## Notebook guide

<details open>
<summary>Browse project notebooks</summary>

| Notebook | Focus |
| --- | --- |
| [`Time Series basic.ipynb`](Time%20Series%20basic.ipynb) | Introductory time series analysis. |
| [`TimeSeries Decomposition.ipynb`](TimeSeries%20Decomposition.ipynb) | Decomposition of observed series into components. |
| [`Time Series - Stationary.ipynb`](Time%20Series%20-%20Stationary.ipynb) | Stationarity concepts and analysis. |
| [`Time Series Smoothing.ipynb`](Time%20Series%20Smoothing.ipynb) | Smoothing methods. |
| [`Time Series ARMA Model.ipynb`](Time%20Series%20ARMA%20Model.ipynb) | ARMA modelling. |
| [`Time Series SARIMA.ipynb`](Time%20Series%20SARIMA.ipynb) | Seasonal ARIMA modelling. |
| [`Deep Learning for time series modelling.ipynb`](Deep%20Learning%20for%20time%20series%20modelling.ipynb) | Deep-learning-based time series modelling. |
| [`Survival Analysis on Customer Churn Dataset.ipynb`](Survival%20Analysis%20on%20Customer%20Churn%20Dataset.ipynb) | Survival analysis example. |
| [`Time Series Survival Analysis.ipynb`](Time%20Series%20Survival%20Analysis.ipynb) | Survival analysis with time-related data. |

</details>

## Getting started

1. Clone the repository and open it in JupyterLab or Jupyter Notebook.
2. Choose a notebook and execute its cells in order.
3. Install the Python dependencies imported by that notebook as needed. Data and methods vary between examples.

```bash
python -m venv .venv
# Activate the environment, then install Jupyter and notebook-specific packages.
python -m pip install jupyter
jupyter lab
```

Forecasts are sensitive to the data, time horizon, validation strategy, and model assumptions. Treat results as educational analysis, not as guaranteed predictions.

## License

Project code is available under the [MIT License](LICENSE). Third-party data and model artifacts may have separate terms.
