# Xuehan Zhou — Academic Website

Source files for [Xuehan Zhou's academic website](https://xuehanzpku.github.io/), built with [Quarto](https://quarto.org/) and deployed through GitHub Pages.

## Preview locally

Install Quarto, then run:

```bash
quarto preview
```

Render the site with:

```bash
quarto render
```

## Deployment

The workflow in `.github/workflows/publish.yml` renders the website and deploys the `_site` directory to GitHub Pages whenever changes are pushed to `main`.

In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.

## Updating the website

Edit the relevant `.qmd` files and push the changes to `main`. GitHub Actions will rebuild and redeploy the website automatically.
