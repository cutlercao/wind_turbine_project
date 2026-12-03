# Where the Wind Blows

**Wind Turbines and Human Settlements in Northern and Northeastern China**  
Jiaheng Cao | DSAN 6750 Final Project

[Read the report](https://cutlercao.github.io/wind_turbine_project/)

## About this project

I study whether wind turbines are located in less populated places, farther from urban centres, in Inner Mongolia, Heilongjiang, Jilin, and Liaoning. I analyse 19,493 turbine records first observed in 2020 or earlier.

For each turbine, I measure population density in its raster cell and distance to the nearest urban centre polygon. I compare regional medians with 999 simulations per region, sampling uniformly by area within regional boundaries and valid population coverage.

In Inner Mongolia and Heilongjiang, turbine locations are more populated and closer to urban centres than the random baseline. In Jilin and Liaoning, they are less populated and slightly farther away. These are spatial associations, not evidence that turbines prevent future development.

## Files

- `index.qmd`: complete R analysis and report text, including maps and simulations.
- `_quarto.yml`: Quarto report configuration.
- `outputs/tables/monte_carlo_999.csv`: saved simulation results required for the default render.
- `data/raw/`: local input data; see download instructions below.
- `outputs/figures/`, `outputs/maps/`, and other files in `outputs/tables/`: generated outputs.
- `index.html`, `index_files/`, and `site_libs/`: published website files, where included in the repository.

Code is hidden in the report webpage but can be read in `index.qmd`.

## Data preparation

Download these datasets and place them under `data/raw/`. The code does not download them automatically.

| Dataset | Source | Local filename |
| --- | --- | --- |
| COWTD | [Dataset record](https://doi.org/10.6084/m9.figshare.31939614) | `COWTD.csv` |
| WorldPop 2020, UN-adjusted, nominal 1 km | [China download directory](https://data.worldpop.org/GIS/Population/Global_2000_2020_1km_UNadj/2020/CHN/) | `chn_ppp_2020_1km_Aggregated_UNadj.tif` |
| GHSL Urban Centres 2020, R2023A | [Shapefile ZIP](https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/GHSL/GHS_SMOD_GLOBE_R2023A/GHS_SMOD_E2020_GLOBE_R2023A_54009_1000/V1-0/GHS_SMOD_E2020_GLOBE_R2023A_54009_1000_UC_V1_0.zip) | Extract the complete file group into a subfolder. |
| geoBoundaries China ADM1 | [Metadata and download links](https://www.geoboundaries.org/api/current/gbOpen/CHN/ADM1/) | `geoBoundaries-CHN-ADM1.geojson` |

Expected structure:

```text
data/raw/
├── COWTD.csv
├── chn_ppp_2020_1km_Aggregated_UNadj.tif
├── geoBoundaries-CHN-ADM1.geojson
└── GHS_SMOD_E2020_GLOBE_R2023A_54009_1000_UC_V1_0/
    ├── GHS_SMOD_E2020_GLOBE_R2023A_54009_1000_UC_V1_0.shp
    └── accompanying shapefile files
```

Keep the GHSL `.shp`, `.shx`, `.dbf`, `.prj`, and accompanying files together. The code searches recursively and expects exactly one matching urban centre shapefile. Use the dataset versions listed above. The geoBoundaries link points to the current release; updates to source datasets may change results.

## Render the report

Install R and [Quarto](https://quarto.org/). In an R console, install:

```r
install.packages(c(
  "tidyverse", "sf", "terra", "units", "knitr", "rmarkdown",
  "leaflet", "plotly", "htmlwidgets"
))
```

I developed the project with R 4.5.1 on macOS. Package versions are not locked.

Open a terminal in the project root, where `index.qmd` and `_quarto.yml` are located, and run:

```bash
quarto render
```

Open `_site/index.html` to view the report. Rendering requires the raw datasets and `outputs/tables/monte_carlo_999.csv`. It reruns data preparation and mapping, but reads the saved simulation results instead of repeating all 999 simulations. Generated outputs are written under `outputs/`.

## Rerun the simulations

The `run-monte-carlo` chunk has `eval: false` by default. To regenerate its results:

1. Find the chunk labelled `run-monte-carlo` in `index.qmd`.
2. Change that chunk's `#| eval: false` to `#| eval: true`.
3. Run `quarto render`. Earlier chunks prepare the inputs, and the simulation chunk writes `outputs/tables/monte_carlo_999.csv`.
4. After completion, change the option back to `#| eval: false` for future renders.

This overwrites the saved simulation results. The simulation seed is 6753. Runtime depends on the computer; the initial estimate on my machine was about 28 minutes for the simulation step. The separate pilot chunk can remain disabled.

## Optional 3D PNG export

Plotly creates the interactive 3D map. The separate `save-3d-preview` chunk exports a PNG using Google Chrome at its standard macOS application path. Add `#| eval: false` to that chunk to skip the machine-specific screenshot step. The interactive 3D map still renders.

## Limitations

The baseline does not account for wind resources, terrain, land use, or clustering within wind farms. Urban centre polygons do not include every town or village. First-observed years are not necessarily installation years. Heights in the 3D map represent turbine intensity, not terrain elevation or turbine height.
