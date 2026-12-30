# Beyond the mine: Coal production, local economic spillovers and structural dependence in Colombia

**Xaquín S. Pérez-Sindín**  
Department of Sociology, Faculty of Social Sciences, University of Copenhagen, Denmark  
Email: xps@ign.ku.dk  
ORCID: [0000-0002-7873-865X](https://orcid.org/0000-0002-7873-865X)

## Overview

These materials accompany the working manuscript *Beyond the mine: Coal production, local economic spillovers and structural dependence in Colombia*. The study examines whether changes in industrial coal production are associated with economic growth in nearby territories, including municipalities outside the historical geography of coal extraction and direct royalty receipts. Official economic statistics and satellite-derived nighttime lights are combined to examine the geographical, sectoral and temporal distribution of these associations.

## Files

Extract the replication ZIP and place its four files alongside this README in the repository root.

| File | Contents |
| --- | --- |
| `Municipal_Data.zip` | Compressed CSV tables with the municipal panel, annual coal production and real price series, validation inputs, grid geography and reference estimates. CSV tables can be opened in Excel. |
| `Grid_20km_Data.csv.gz` | Annual nighttime-light panel on the 20 × 20 km grid. |
| `Grid_7km_Data.csv.gz` | Annual nighttime-light panel on the 7 × 7 km grid. |
| `Analysis.R` | Complete statistical replication in a single R script, including data preparation, validation, main models, appendix tests, reference checks and the coal production plot. |

The compressed grid CSVs can be read directly by R. The script automatically extracts the municipal archive to a temporary directory. To explore the municipal data in Excel, extract Municipal.csv from the archive and open it in Excel. The inputs have been consolidated to avoid duplicating data and intermediate results. The study-area map is not reconstructed by this compact statistical package.

## Data

The `Municipal` CSV table contains 37,030 municipality-year records, representing 1,124 distinct DIVIPOLA codes over 1992–2024. The number of valid observations differs across variables and years. Each row is identified by `code` and `year`. Use five-digit DIVIPOLA formatting when joining external data. The grids contain 93,753 and 766,920 cell-year records, respectively, including missing values where a given product is unavailable.

| Data component | Coverage (levels) |
| --- | --- |
| DANE municipal value added (GDP) | 2011–2024 |
| Harmonised DMSP/VIIRS nighttime lights | 1992–2024 |
| DMSP-OLS stable lights | 1992–2013 |
| NASA Black Marble VIIRS | 2012–2024 |
| EOG VIIRS annual composites | 2013–2024 |
| Coal production (Cesar and La Guajira) | 1992–2024 |
| Historical coal royalty recipient classification | Based on 1996–2011 records |
| Historical homicide indicator | 1985–1987 |

### Variable dictionary

| Variable | Description |
| --- | --- |
| `code`, `year` | Municipal DIVIPOLA identifier and calendar year |
| `Municipality_name` | Municipality name |
| `pop`, `pop_original`, `pop_1992_status` | Historical population, original population and baseline reconstruction flag |
| `pop_gdp` | Population used to calculate per-capita GDP |
| `vam_total_cop`, `vam_primary_cop`, `vam_secondary_cop`, `vam_tertiary_cop` | Nominal municipal value added (Colombian pesos) |
| `vam_source_status` | GDP publication status; regressions use published/provisional observations |
| `cpi_2010_100` | Colombian price index used to express GDP in constant 2010 pesos |
| `real_gdp_*`, `real_gdp_pc_*` | Real aggregate and sectoral GDP, total and per capita |
| `ntl_harmonized`, `ntl_dmsp`, `ntl_eog`, `ntl_black_marble` | Total light from each product; EOG and Black Marble use the archived coverage-adjusted aggregates |
| `combined_prox`, `closest_km` | Transformed proximity and distance to coalfield reference locations |
| `base_alt`, `base_access`, `base_ag` | Altitude, transformed market accessibility and agricultural land share |
| `latitude`, `longitude` | Coordinates |
| `baseline_homicide` | Archived transformed historical homicide indicator, including documented parent-municipality adjustments |
| `source`, `y_cap_regalias`, `real_roy`, `d_roy` | Fiscal source, archived royalty measure, real royalty measure and annual transformed change |
| `historical_coal_recipient`, `core_coal_municipality`, `excluded_coal_linked` | Historical coal royalty recipient, principal coal producer and combined exclusion flags |
| `combined_tonnes`, `production` | In `Coal_shocks`: combined coal production in tonnes and annual log change |
| `price_usd_tonne`, `real_price_2024_usd`, `price` | In `Coal_shocks`: nominal price, constant 2024 USD per tonne, and annual log change in real price |
| `cell` | Unique grid-cell identifier |
| `overlap_codes` | Pipe-separated codes of intersecting municipalities; in grid geography tables |
| `coal_prox_dist`, `coal_km` | Grid-level transformed proximity and distance in kilometres |

The municipal archive also contains a separate `Validation` CSV table with the original matched indicator inputs (`product`, `code`, `year`, `ntl`, `real_vam`), together with fiscal coverage and population/homicide reconstruction audits, the production-figure data and archived reference results. The historical royalty classification is retained as a flag, rather than as an additional redundant historical payment file.

## Replication in RStudio

Open RStudio and set the working directory to the folder containing the extracted files. No additional packages are required. Run:

```r
source("Analysis.R", encoding = "UTF-8")
```

The analysis writes the following files to a new `results/` directory:

- `table_1_validation.csv`: cross-sectional and longitudinal satellite validation.
- `main_regressions.csv`: municipal GDP and nighttime-light regressions for municipalities and grids, contemporaneous, lagged and distributed-lag estimates.
- `appendix_A_prices.csv`: real coal price specifications.
- `appendix_B_sensitivity.csv`: royalty regime and pandemic sensitivity checks.
- `replication_check.csv` and `validation_check.csv`: comparisons with archived reference estimates.
- `figure_2_production.png` and `sessionInfo.txt`: production plot and R environment information.

To explore the municipal data separately:

```r
unzip("Municipal_Data.zip", files="Municipal.csv")
municipal <- read.csv("Municipal.csv")
View(municipal)
grid7 <- read.csv("Grid_7km_Data.csv.gz")
```

## Empirical specification

The dependent variables are annual changes in log real municipal GDP, including the primary, secondary and tertiary sectors, and differences in inverse hyperbolic sine-transformed total nighttime luminosity. GDP is also examined per capita. The explanatory variables interact geographical proximity with the annual log change in coal production in Cesar and La Guajira, contemporaneously and lagged one and two years. The sum of the three jointly estimated coefficients represents the cumulative response, not a long-difference regression.

The models include baseline economic conditions, population, geography, historical homicide, department and year fixed effects. GDP models control for annual changes in real total municipal royalties. Nighttime-light models omit this control because the available fiscal series does not cover the historical period. Restricted specifications exclude principal coal producers and historical coal royalty recipients, or grid cells intersecting those municipalities. The designation does not imply that other municipalities have never received redistributed royalties since 2012.

The robustness analyses use the original DMSP and Black Marble series separately, the real coal price as an alternative shock, and restrictions on the royalty reform and pandemic years. EOG VIIRS is included in validation. Annual differences and production lags are formed before excluding individual outcome years.

## Sources and limitations

Municipal economic data are derived from DANE municipal value added. Coal production derives from Colombian mining and energy statistics, including UPME and ANM. The satellite data are aggregated analytical observations from DMSP-OLS, harmonised DMSP/VIIRS, EOG VIIRS and NASA Black Marble. Historical fiscal and demographic variables are documented in the manuscript and municipal archive audits. The files are prepared analysis inputs, not original satellite rasters or individual records. Missing measurements are not replaced with zeros.

Municipal GDP refers to DANE's municipal value-added indicator. Nighttime luminosity is an imperfect indicator of local economic activity. Observed associations should not be interpreted as causal effects without additional identifying assumptions. The precise benchmark for the inherited international coal price series remains to be verified before publication.

The R translation has not been executed in RStudio in the preparation environment. An independent numerical reconstruction using the consolidated inputs matched the archived sample sizes and all three lag coefficients for the 34 principal distributed-lag models (maximum absolute coefficient difference below 10⁻¹³). Archived estimates are supplied for comparison; review the replication checks after running the code.

## Citation

Pérez-Sindín, X. S. (2026). *Beyond the mine: Coal production, local economic spillovers and structural dependence in Colombia*. Working manuscript and accompanying research dataset.

Please update the citation with publication details and the repository DOI when available. Redistribution and reuse remain subject to the original data providers' licensing requirements. No blanket licence is asserted over third-party source data.
