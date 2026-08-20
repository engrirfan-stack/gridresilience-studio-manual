# GridResilience Studio — Manual

Source for the GridResilience Studio user manual, published with MkDocs Material.

This repository contains **documentation only** — no application source code.

## Local preview

```bash
pip install mkdocs mkdocs-material
mkdocs serve
```

Then open http://127.0.0.1:8000.

## Publishing

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site with
MkDocs and publishes it to the `gh-pages` branch / GitHub Pages.
