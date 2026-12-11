# Add Tension, Please! concert

Kangwan Singers files for the *Add Tension, Please!* concert (2026).

## Audience survey dashboard

`index.html` + `data.js` show the same dashboard as the claude.ai artifact, as a plain static page: open `index.html` or serve it with GitHub Pages.

- `data.js` holds pre-calculated results for every audience-group filter combination, plus the written comments. It holds no row-per-respondent data.
- `dashboard/index.html` is the artifact's source page (it runs only inside claude.ai) and is the template the static page is built from.
- Rebuild with `python build_static.py` in the parent repo's `20261211_audience-survey-analysis/` folder.
