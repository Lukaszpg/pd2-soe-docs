# Sanctuary of Exile — Developer Reference

Searchable implementation documentation for classic Project Diablo 2: Sanctuary of Exile. Development baseline: ProjectDiablo 0.0.68 (development; function 192 native runtime qualification pending).

The site is a dependency-free static website in `docs/`. Open `docs/index.html` locally, or use `python -m http.server 8000 --directory docs` and visit `http://localhost:8000`.

## GitHub Pages

In Settings → Pages, select **Deploy from a branch**, `main`, `/docs`, then Save. A private source repository does not make an ordinary GitHub Pages website private; review the content before enabling publishing. A supported GitHub plan is required for Pages from a private repository. No visibility or Pages settings have been changed by this documentation commit.

## Maintenance

Edit the semantic HTML articles in `docs/index.html`; search, sidebar navigation and article counts are derived from the document automatically. Use a unique `id` for each article and subsection, a `data-group` category, and optional `data-keywords`. Put shared presentation and interactions in `docs/assets/site.css` and `docs/assets/site.js`. No npm, external CDN, analytics, or build step is required. Keep implementation status and source provenance current; do not infer DLL behaviour from data rows alone.

Source project: https://github.com/Lukaszpg/PD2-Sanctuary-of-Exile

## Dashboard updates

The local pipeline dashboard loads its browser files and API routes together at startup. After updating the dashboard, stop the idle dashboard server, relaunch Dashboard.cmd and reload the tab. Opening the launcher while the old server is running reuses that server. If Mark irrelevant previously returned an HTML or HTTP 404 error, retry the finding after restart. The failed request did not save a dismissal.
