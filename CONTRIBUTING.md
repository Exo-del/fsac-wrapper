# Contributing to fsac-wrapper

Thanks for your interest in improving fsac-wrapper. It is an unofficial hobby project that mirrors
public data from the FSAC faculty website through a local FastAPI + vanilla JavaScript interface.

## Before you start

- Check existing [issues](https://github.com/Exo-del/fsac-wrapper/issues) to avoid duplicates.
- This project is **not affiliated with FSAC or Université Hassan II de Casablanca**. Do not add
  features that impersonate the official site or bypass access controls.
- Respect the upstream service: keep caching polite, avoid aggressive scraping, and do not remove
  the proxy allowlist.

## Reporting bugs

Open an issue with the bug report template and include:

- What you ran and the command or URL used
- What you expected and what happened
- Python version, OS, and whether tests hit the live upstream

## Development setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
./run.sh
```

Run the test suite with `pytest -q`. The smoke tests hit the live upstream, so they need internet
access.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep changes focused; follow the existing style in `app.py`, `fsac/` and `static/`.
3. Run `pytest -q` (or explain which live-upstream tests could not run).
4. Update the README when user-facing behavior changes.
5. Describe what changed and why in the pull request.

By contributing you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
