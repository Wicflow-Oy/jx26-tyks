# Strainwatch

Weekly antibiotic-resistance surveillance for one hospital, on the synthetic Tyks x Mylab challenge data (FastAPI and a
static web app; README.md, ARCHITECTURE.md, CONTRACTS.md). Built for the JunctionX Turku 2026 challenge.
Public demo: https://strainwatch.wicflow.com

## Rules for agents

- This repo is public, and so are its branches, commits and pull requests. Keep client names, server details and
  internal links out of all of them.
- Never commit or push to main. Work on a branch named `<you>/<short-slug>`, one change per branch.
- Open the pull request as a draft. Mark it ready only when the person says the work is ready; never merge it.
- A change is done when you have run the tests below yourself and the pull request's `ci` checks are green
  after it was marked ready. On a draft only gitleaks runs; the skipped checks show as passed but didn't run.
- Never commit the challenge dataset (`data/`, `*.csv`): its licence isn't stated (README, "Data sources and licences").
  No real patient or client data anywhere: not in code, tests, fixtures or logs.
- Secrets come from the environment (`.env` is git-ignored), never from a committed file. If gitleaks flags something,
  remove it; don't silence it.

## Run the tests

The same commands as the `tests` job in `.github/workflows/ci.yml`, with Python 3.12 and Node 24. They need no secrets.

```bash
python3.12 -m venv .venv && . .venv/bin/activate   # only locally: CI installs into its own Python
pip install -r requirements-dev.txt
ruff check .
ruff format --check .
python -m pytest -q
cd web && npm run check
```

CI has no dataset, so every test that reads it skips there, and so do the browser tests. Before you change the detectors,
the brief, the order check or the views, run pytest with the dataset in `data/` (README, "Run it").

## Run it locally

README, "Run it". Without the dataset the server starts, and `/api/health` reports `"data_loaded": false`.
