# BaruNewSiena.github.io

A personal site built with Jekyll and deployed to GitHub Pages using GitHub Actions.

## Local development

The site source is in the repository root. Edit `index.md`, `_config.yml`, and `assets/css/style.css` to customize it. GitHub Actions builds the site with Jekyll when changes are pushed to `main`.

## Publishing

In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions**. The workflow at `.github/workflows/pages.yml` builds and deploys the site. Once the first workflow run succeeds, visit [https://barunewsiena.github.io](https://barunewsiena.github.io).
