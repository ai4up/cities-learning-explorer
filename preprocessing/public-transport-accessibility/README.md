# Public transport accessibility one-off preprocessing

This folder archives the one-off preprocessing artifacts used to add SDG 11.2.1
(urban access to public transport) into the explorer dataset.

Included artifacts:
- `city-mapping-SDG-PT-2026-05-19.ipynb`: matching workflow notebook.

## Reproducing

The notebook reads the explorer's own `public/cities.json` plus two raw inputs
in `data/` (git-ignored, not stored in the repository):

- `data/sdgi-11-2-1-urban-access-public-transport-2023-shp/`: unzipped
  `sdgi-11-2-1-urban-access-public-transport-2023-shp.zip` from
  [NASA Earthdata](https://www.earthdata.nasa.gov/data/catalog/sedac-ciesin-sedac-sdgi-uapt-2023-2023.00)
  (free Earthdata login required).
- `data/GHS_UCDB_GLOBE_R2024A.parquet`: urban centre polygons (`ID_UC_G0`,
  `geometry`) from the GHSL Urban Centre Database R2024A, e.g. the
  `GHS_UCDB_THEME_GENERAL_CHARACTERISTICS_GLOBE_R2024A` layer of
  `GHS_UCDB_GLOBE_R2024A.gpkg` saved with `GeoDataFrame.to_parquet`.

Running the notebook from this folder writes `cities_with_pt_access.csv`.
Then run the public transport cell of `preprocess.ipynb` (from the repository
root) to merge it into `public/cities.json`.

The matched CSV (`cities_with_pt_access.csv`) is intentionally **not** stored in
the repository because its integrated values are already persisted in
`public/cities.json`.

Primary source citation:
- Center For International Earth Science Information Network (CIESIN), Columbia University (2023).
  *SDG Indicator 11.2.1: Urban Access to Public Transport, 2023 Release*.
  https://doi.org/10.7927/1A5Z-3H71
