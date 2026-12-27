# Security Policy

## Supported Versions

Only the latest state of the `main` branch is actively maintained and receives
security updates.

| Version / Branch | Supported |
| --- | :---: |
| `main` (latest) | Yes |
| Earlier commits / releases | No |

## Reporting a Vulnerability

If you discover a security vulnerability in this repository (for example,
unsafe deserialization, dependency CVEs, exposed credentials, or workflow
injection), please **do not open a public issue**.

Instead, report it privately using one of the following channels:

1. **GitHub Private Vulnerability Reporting** — Navigate to the repository's
   **Security** tab and select **Report a vulnerability**.
2. **Direct Contact** — Email the maintainer at
   `farazhussain5000@gmail.com` with the subject prefix
   `[SECURITY] twin-coast-eda`.

Please include:

- A clear description of the vulnerability and potential impact.
- Steps to reproduce or a minimal proof of concept.
- Affected files, workflows, or dependency versions.
- Any suggested remediation, if known.

## Response Timeline

- **Initial acknowledgement:** Within 72 hours.
- **Triage & assessment:** Within 7 days.
- **Fix & disclosure:** Coordinated after a patch is verified and pushed to
  `main`.

## Security Practices & Automated Controls

This repository uses the following layered security controls:

- **Dependabot** alerts, security updates, and weekly version update PRs for
  `pip` and `github-actions` (`.github/dependabot.yml`).
- **Dependency Security** scanning via `pip-audit` and PR Dependency Review
  (`.github/workflows/dependency-security.yml`).
- **Secret Scanning** and push protection enabled on GitHub, plus CI checks
  via Gitleaks (`.github/workflows/secret-scanning.yml`).
- **Static Analysis & Code Scanning** via CodeQL
  (`.github/workflows/codeql.yml`) and Bandit SARIF upload
  (`.github/workflows/code-scanning.yml`).

## Model Serialization Notice

`model/coastal_weather_temp_forecaster.pkl` is a `joblib`-serialized
`scikit-learn` artifact produced strictly by `twin-coast-eda.ipynb` in this
repository. Do not load `.pkl` files from untrusted third-party sources, as
pickle/joblib deserialization can execute arbitrary code.

## Known Accepted Transitive Advisory

- **`CVE-2026-137940` / `GHSA-rr9w-vmjp-9cg9` (`pillow==13.0.0`):** Transitive
  dependency installed by `matplotlib` for PNG export. Affects
  `ImageMath` integer divide/modulo on crafted TIFF files; no upstream fix
  release exists yet. This project never imports Pillow directly, never loads
  untrusted TIFFs, and never calls `ImageMath`. Tracked and re-evaluated as
  soon as a patched Pillow release is published.
