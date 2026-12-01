# multiome.github.io

Apps for data — interactive pages made from a table, published as static files.

- `index.html` — the front page
- `seattle-weather/` — Seattle weather, 2012–2015: an app for data of the kind *values over time*, exported by
  rx-graphic (`npm run app -- export`). Readers can bring their own dated CSV with **Use your data…**; it stays in
  their browser tab.
- `palmer-penguins/` — Palmer penguins by species: an app for data of the kind *measurements by group*.
- `sample-shop-sales.csv`, `sample-toothgrowth.csv` — tables to try Use your data… with (the first made up).

Data: NOAA daily records for Seattle (public domain), as published in vega-datasets; Palmer penguins (Horst, Hill & Gorman 2020), CC0; ToothGrowth (Crampton 1947), from R's datasets.
