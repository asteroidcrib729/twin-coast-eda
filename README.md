# Twin Coast EDA — Karachi vs. Mumbai Coastal Weather Analysis & Forecasting

[![CI](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/ci.yml/badge.svg)](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/ci.yml)
[![CodeQL](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/codeql.yml/badge.svg)](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/codeql.yml)
[![Dependency Security](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/dependency-security.yml/badge.svg)](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/dependency-security.yml)
[![Secret Scanning](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/secret-scanning.yml/badge.svg)](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/secret-scanning.yml)
[![Code Scanning](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/code-scanning.yml/badge.svg)](https://github.com/asteroidcrib729/twin-coast-eda/actions/workflows/code-scanning.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Python 3.14](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)

End-to-end climate data pipeline, exploratory analysis, and `+6h` temperature
forecasting comparing **4 full years of hourly Open-Meteo ERA5 observations**
(`2022-01-01` – `2025-12-31`, `70,128` rows) between **Karachi, Pakistan** and
**Mumbai, India**.

> **Full Exported Reports:**
> [Download PDF Report](visualizations/WEATHER_COMPARISON_REPORT.pdf) ·
> [View Self-Contained HTML Report](visualizations/WEATHER_COMPARISON_REPORT.html) ·
> [Open Notebook](twin-coast-eda.ipynb)

## Key Coastal Findings

- **Stronger Seasonality in Karachi:** Monthly means swing from `~18°C` (Jan) to
  `>31°C` (May–Jun), whereas Mumbai stays buffered within `~24–30°C`.
- **Over 6× More Rainfall in Mumbai:** `9,891.2 mm` across `9,892` rain hours
  vs. Karachi's `1,555.3 mm` across `2,473` rain hours (though Karachi had the
  heavier single-hour spike at `43.2 mm/h` vs. `25.3 mm/h`).
- **Windier, Higher-Variance Pressure in Karachi:** `15.45 km/h` mean wind
  (`11.34 km/h` in Mumbai) and nearly double the barometric dispersion
  (`std 6.75` vs. `3.79 mbar`).
- **High-Accuracy `+6h` Forecast:** `HistGradientBoostingRegressor` achieves
  **`MAE = 0.6516°C` / `R² = 0.9488`** on the completely unseen `2025`
  chronological holdout (`17,508` rows), beating persistence (`3.1892°C`) by
  nearly `5×`.

## Visual Highlights

### 7-Day Live Forecast Demonstration (June 1–7, 2025)

![7-Day +6h Temperature Forecast Demonstration](visualizations/Forecast_Demonstration.png)

### Model Evaluation (2025 Unseen Chronological Holdout)

![Model Evaluation: Actual vs. Predicted and Residuals](visualizations/Model_Evaluation.png)

### Multi-Year Monthly Temperature Trends (2022–2025)

![Monthly Mean Temperature Trends: Karachi vs. Mumbai](visualizations/Temperature_Time_Series_Monthly.png)

Additional charts in `visualizations/`:
[Hourly Diurnal Profile](visualizations/Temperature_Time_Series_Hourly.png) ·
[Day-of-Year Climatology](visualizations/Temperature_Time_Series_Daily.png) ·
[Temperature Distribution](visualizations/Temperature_Distribution.png) ·
[Humidity Distribution](visualizations/Humidity_Distribution.png) ·
[Wind & Pressure Comparison](visualizations/Wind_Pressure_Comparison.png)

## Verified Metrics Summary

### 4-Year Climate Comparison (`2022-01-01` – `2025-12-31`, `n = 70,128`)

| Metric | Karachi (`n = 35,064`) | Mumbai (`n = 35,064`) |
| --- | :---: | :---: |
| Mean Temperature (°C) | 26.36 | 26.99 |
| Temperature Range (°C) | 8.90 – 41.60 | 14.30 – 41.30 |
| Mean Humidity (%) | 67.41 | 71.02 |
| Early Morning Humidity (5–8 AM, %) | 78.1 | 78.4 |
| Midday Temperature (12–2 PM, °C) | 30.1 | 30.7 |
| Mean Wind Speed (km/h) | 15.45 (median 14.30) | 11.34 (median 10.30) |
| Mean Barometer (mbar) | 1007.81 | 1008.28 |
| Recorded Rain Hours | 2,473 | 9,892 |
| Cumulative Rainfall (mm) | 1,555.3 | 9,891.2 |

### `+6h` Temperature Forecasting (`2025` Unseen Holdout, `n = 17,508`)

| Model | MAE (°C) | RMSE (°C) | R² |
| --- | :---: | :---: | :---: |
| Persistence Baseline (`T_t`) | 3.1892 | 4.1348 | -0.0657 |
| Ridge Regression | 1.1558 | 1.5073 | 0.8584 |
| Random Forest (`max_depth=14`) | 0.6877 | 0.9632 | 0.9422 |
| **HistGradientBoosting** (Saved) | **0.6516** | **0.9064** | **0.9488** |

Per-city 2025 metrics for `model/coastal_weather_temp_forecaster.pkl`:
Karachi `MAE = 0.6381°C` (`R² = 0.9619`) · Mumbai `MAE = 0.6651°C`
(`R² = 0.9195`) · Serialized reload parity `max_diff = 0.000000`.

## Quick Start

```bash
pip install -r requirements.txt
ruff check .
pyrefly check
python -m unittest discover -s tests -v
```

Open [twin-coast-eda.ipynb](twin-coast-eda.ipynb) in VS Code or Jupyter and
click **Run All**. `RUN_FETCH = False` reproduces every chart, metric, model
artifact, and report deterministically from the cached CSVs in `dataset/`.

<details>
<summary><strong>Project Structure &amp; Deliverables</strong></summary>

- `twin-coast-eda.ipynb` — End-to-end pipeline: Open-Meteo ERA5 ingestion,
  cleaning, EDA, `+6h` forecasting model training, and Section 7 live inference
  demonstration.
- `dataset/` — `karachi_raw.csv` (`35,064 × 11`), `mumbai_raw.csv`
  (`35,064 × 11`), and `coastal_weather_cleaned.csv` (`70,128 × 11`, `0` nulls).
- `model/` — `coastal_weather_temp_forecaster.pkl` (`joblib`, `0.44 MB`,
  `HistGradientBoostingRegressor` with feature contract & verified metrics).
- `visualizations/` — 8 PNG charts plus `WEATHER_COMPARISON_REPORT.html` and
  `WEATHER_COMPARISON_REPORT.pdf` (marked `linguist-generated` in
  `.gitattributes`).
- `tests/test_project.py` — Automated `unittest` checks covering configs,
  notebook execution, dataset invariants, serialized model inference, and
  visualizations/reports.
- `.github/` — Dependabot config, PR/Issue templates, `CODEOWNERS`, and 5
  workflows (`ci.yml`, `codeql.yml`, `dependency-security.yml`,
  `secret-scanning.yml`, `code-scanning.yml`).

</details>

<details>
<summary><strong>Python, VS Code &amp; Pyrefly Configuration</strong></summary>

This workspace targets **global Python `3.14.7`** (no `.venv` required):

- `.python-version` pins `3.14.7`.
- `pyproject.toml` declares `requires-python = ">=3.14.7,<3.15"`, runtime
  dependencies, optional `dev` typing stubs, and `[tool.ruff]` lint rules.
- `requirements.txt` uses flexible SemVer/CalVer bounds matching the latest
  verified releases.
- `pyrefly.toml` checks `**/*.py*` and `**/*.ipynb` against the system
  `3.14.7` interpreter and `site-packages`.
- `.vscode/settings.json` & `.vscode/extensions.json` pre-configure system
  Python, bundled Pyrefly (`syncNotebooks: true`), Ruff, Jupyter kernel
  filtering, and recommended extensions.
- `.editorconfig` and `.markdownlint-cli2.jsonc` keep formatting consistent.

To run via standalone Jupyter instead of VS Code:

```bash
pip install notebook
jupyter notebook twin-coast-eda.ipynb
```

**Troubleshooting:**

- *Pyrefly cannot find site-packages on another machine:* Update
  `python-interpreter-path` / `site-package-path` in `pyrefly.toml` and
  `python.defaultInterpreterPath` / `ruff.interpreter` in
  `.vscode/settings.json` to your local Python `3.14.7` path.
- *Stale Jupyter kernels in VS Code:* Confirm
  `"jupyter.excludeUserSitePackages": false` is set and run
  `Developer: Reload Window`.
- *Open-Meteo timeout or offline run:* Keep `RUN_FETCH = False` to run from
  cached CSVs in `dataset/`.

</details>

## Security, Contributing & License

- **Security:** See [SECURITY.md](SECURITY.md) for vulnerability reporting and
  automated controls (Dependabot, `pip-audit`, Dependency Review, Gitleaks,
  CodeQL, and Bandit).
- **Contributing:** See [CONTRIBUTING.md](CONTRIBUTING.md),
  [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [CHANGELOG.md](CHANGELOG.md).
- **License:** [MIT License](LICENSE).
