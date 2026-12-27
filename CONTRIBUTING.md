# Contributing to Twin Coast EDA

Thank you for your interest in improving **Twin Coast EDA**! Contributions such
as bug fixes, visualization enhancements, new forecasting experiments, and
documentation updates are welcome.

## Development Setup

This project targets **global Python `3.14.7`** (no `.venv` required):

```bash
python --version
pip install -r requirements.txt
pip install pyrefly ruff bandit pip-audit
```

## Making Changes

1. Fork the repository and create a branch from `main`:

   ```bash
   git checkout -b feat/short-description
   ```

2. Keep changes focused and update notebook outputs/charts only when relevant:
   - Leave `RUN_FETCH = False` in `twin-coast-eda.ipynb` unless updating the
     cached Open-Meteo archive intentionally.
   - Regenerate `visualizations/WEATHER_COMPARISON_REPORT.html` and
     `visualizations/WEATHER_COMPARISON_REPORT.pdf` when notebook content
     changes.
3. Follow code formatting and line-ending conventions defined in
   `.editorconfig`, `pyproject.toml`, and `.gitattributes`.
4. Add or update verification checks in `tests/test_project.py` when altering
   datasets, model artifacts, visualizations, or repository configs.

## Verification Checklist

Run the following before opening a pull request:

```bash
ruff check .
pyrefly check
python -m unittest discover -s tests -v
bandit -r tests -ll
pip-audit -r requirements.txt
```

## Pull Request Guidelines

- Use clear, conventional commit prefixes (`feat:`, `fix:`, `docs:`, `test:`,
  `ci:`, `chore:`, `security:`).
- Ensure all GitHub Actions checks (CI, CodeQL, Dependency Security, Secret
  Scanning, Code Scanning) pass before merge.
- Do not commit secrets, credentials, `.local/` files, or untrusted `.pkl`
  artifacts.

By participating in this project, you agree to abide by our
[Code of Conduct](CODE_OF_CONDUCT.md).
