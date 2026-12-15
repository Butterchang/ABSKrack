# Krack-High-Tec network explorer

Interactive network explorer for Krackhardt's (1987) high-tech managers data (21 managers; advice, friendship and reports-to ties).

- **Interactive graph**: drag nodes, switch the three relations on/off, size nodes by degree, betweenness, closeness or eigenvector centrality, click a manager to see every tie, check the ties between any two people. Interface in 中文 / 日本語 / English.
- **Data tables**: every sheet of `data/krackhardt_centrality.xlsx` (attributes, four centrality measures per relation, correlations, adjacency matrices, the 21 cognitive matrices of Krackad and Krackfr), plus a download link.
- **Network images**: NetDraw-style PNGs for all seven combinations of ties, aggregated matrices and the 21 cognitive matrices per relation.

## Publish with GitHub Pages

1. Create a repository and upload everything in this folder (keep the folder structure; `index.html` at the top level).
2. Repository **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)` → Save.
3. After a minute the site is at `https://<your-account>.github.io/<repository>/`.

Opening `index.html` directly from your computer also works (no internet needed).

## Data and method

- Data: Krackhardt, D. (1987). Cognitive social structures. *Social Networks*, 9, 104–134. Also in Wasserman & Faust (1994), *Social Network Analysis*. UCINET files `KRACKAD.DAT` / `KRACKFR.DAT` and the R package data (zalmquist/networkdata, Bioconductor SNAData for decimal tenure).
- Centrality computed with Python networkx: degree (in/out), Freeman betweenness (directed, raw and normalized), closeness (in/out, Wasserman–Faust correction for unreachable nodes, so it can differ from UCINET), eigenvector (symmetrized, UCINET-style normalization).
- Libraries: d3.js 7.8.5 (ISC license), bundled in `vendor/`.
