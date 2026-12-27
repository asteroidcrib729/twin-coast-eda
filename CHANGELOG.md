# Changelog

All notable changes to **Twin Coast EDA** are documented in this file.

The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Embedded key charts (`Forecast_Demonstration.png`, `Model_Evaluation.png`,
  `Temperature_Time_Series_Monthly.png`), CI/security badges, and direct report
  links in `README.md`.
- `.editorconfig`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `CHANGELOG.md`, `.markdownlint-cli2.jsonc`, `.github/CODEOWNERS`,
  `.github/PULL_REQUEST_TEMPLATE.md`, and `.github/ISSUE_TEMPLATE/`.
- `.github/dependabot.yml` for weekly `pip` and `github-actions` updates.
- Dedicated GitHub Actions workflows for CodeQL, dependency security
  (`pip-audit` + PR Dependency Review), secret scanning (`gitleaks`), and code
  scanning (`bandit` SARIF upload).

### Changed

- Marked generated HTML/PDF reports and model binaries with
  `linguist-generated=true` in `.gitattributes`.
- Collapsed verbose VS Code / Pyrefly setup prose inside `<details>` in
  `README.md`.
- Updated project dependencies and GitHub Actions to their latest stable
  releases.

## [0.2.0] - 2026-11-24

### Added

- Replaced short-term TimeAndDate scraping with 4 years of hourly Open-Meteo
  ERA5 weather data (`2022-01-01` to `2025-12-31`, `70,128` rows).
- Added causal feature engineering and `+6h` temperature forecasting model
  (`HistGradientBoostingRegressor`) saved to
  `model/coastal_weather_temp_forecaster.pkl` (`MAE = 0.6516°C`,
  `R² = 0.9488` on unseen `2025` holdout).
- Added `visualizations/Model_Evaluation.png` and
  `visualizations/Forecast_Demonstration.png`.
- Added Section 7 live inference demonstration and expanded
  `tests/test_project.py`.

## [0.1.0] - 2026-11-24

### Added

- Configured global Python `3.14.7`, `pyproject.toml`, `requirements.txt`,
  `pyrefly.toml`, and shared `.vscode/` configuration.
- Fixed notebook warnings, Ruff/Pyrefly checks, and factual prose; exported
  all visualizations and HTML/PDF reports.
- Added MIT `LICENSE`, `tests/test_project.py`, and `.github/workflows/ci.yml`.
