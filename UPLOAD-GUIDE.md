# GitHub Pages upload

1. Extract the ZIP. Open the existing maheshchoudhary-analytics.github.io repository, on the branch/folder used by Pages (assumed main / root). Back up your current index.html.
2. Upload the CONTENTS of the extracted folder, not the outer folder and not the ZIP. The root index.html replaces your old homepage. Upload projects/ and certificates/ alongside it. Keep the existing resume and any other repository files unchanged. See the relative paths below.
3. Review public sharing permissions and inspect the PBIX models and source CSV files for personal or employer information before committing. Remove or anonymize anything sensitive. The original files are included as supplied; they have not been anonymized.
4. Commit to the publishing branch and wait for the Pages deployment. Open the website and test both project cards, PDF viewing and downloads.
5. To add certificates, upload each file directly to certificates/ (e.g. Excel-Certificate.pdf). The homepage discovers them through GitHub's public API. Optionally edit certificates/manifest.json for custom titles, issuer, date and verification URL, or as an API-independent fallback.
6. To update the HR project after removing the gender visual filter, replace projects/hr-analytics/hr-dashboard.pbix and hr-overview.webp using those same filenames. Update the case-study limitation note if the filter has been removed.

## Repository layout

- index.html
- projects/sales-analytics/index.html, sales-overview.webp, sales-forecast.webp, sales-dashboard.pbix, sales-dataset.csv, README.md
- projects/hr-analytics/index.html, hr-overview.webp, hr-dashboard.pbix, hr-dataset.csv, README.md
- certificates/manifest.json, README.md (add certificates here)
- Existing resume and other existing files (retain them)

The portfolio is static GitHub Pages HTML and does not require a paid service. It does not render PBIX interactively; download and open in Power BI Desktop.
