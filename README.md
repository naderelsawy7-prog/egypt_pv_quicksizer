# Egypt PV QuickSizer — GitHub Pages package

This folder is a static website ready for GitHub Pages. It has no build step, server, secret, or Google Maps API key requirement.

## Publish it

1. Create a GitHub repository, for example `egypt-pv-quicksizer`.
2. Put **all contents of this folder** in the repository root, including the hidden `.github` and `.nojekyll` files.
3. Commit and push those files to the `main` branch. The included workflow deploys the site whenever `main` is updated.
4. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
5. After the **Deploy PV QuickSizer to GitHub Pages** action succeeds, open the URL shown under **Settings → Pages**. For a project repository it is usually `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

### Git command example

After creating an empty GitHub repository and placing these files in a local folder:

```bash
git init
git branch -M main
git add .
git commit -m "Publish Egypt PV QuickSizer"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Then select **GitHub Actions** as the Pages source in repository settings.

## Included files

- `index.html` — the calculator webpage: sizing inputs, results, Egypt technology catalogue, and a **Pricing** tab built from every solar price list and offer in Google Drive (RFQ/turnkey offer summary, rate benchmarks with one-click apply to the calculator, 277-item price reference, and a source-document index).
- `downloads/egypt_pv_quicksizer.xlsx` — companion Excel workbook; linked from the webpage.
- `.github/workflows/pages.yml` — automatic Pages deployment on pushes to `main`.
- `.nojekyll` — tells GitHub Pages to serve files as-is.

The Google Maps controls open Maps and accept pasted coordinates or a full Maps URL; they do not use an embedded Google Maps API. Google Maps itself requires an internet connection. Regional solar-resource presets remain screening estimates, not location-specific irradiation data.
