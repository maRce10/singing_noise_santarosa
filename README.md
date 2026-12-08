# Road noise and bird vocal activity in a tropical dry forest

[![Website](https://img.shields.io/badge/website-analysis%20report-408AB4)](https://marce10.github.io/singing_noise_santarosa/)
[![Publish website](https://github.com/maRce10/singing_noise_santarosa/actions/workflows/publish.yml/badge.svg)](https://github.com/maRce10/singing_noise_santarosa/actions/workflows/publish.yml)

Analysis of how road noise affects the vocal activity of three bird species (*Leptotila verreauxi*, *Crypturellus cinnamomeus* and *Vireo flavoviridis*) at a site with high traffic and a site with low traffic in Santa Rosa National Park, Guanacaste, Costa Rica (dawn recordings, April 2014).

## Contents

- `index.qmd`: website home page with the main results
- `scripts/noise_measurement.qmd`: noise levels (dBFS) by frequency band measured from the recordings
- `scripts/stats_dawn_focal.qmd`: regression models of song counts by site and by noise in each species' band
- `data/processed/noise_band_levels_dawn_dbfs.csv`: noise levels per recording and band
- `data/processed/main_results_dawn.csv`: main model estimates

Code results are cached in `_freeze/`, so the website is built by GitHub Actions without rerunning the analysis.
