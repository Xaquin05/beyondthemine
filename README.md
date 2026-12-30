# Beyond the mine: Coal production, local economic spillovers and structural dependence in Colombia

**Author:** Xaquín S. Pérez-Sindín  
**Affiliation:** Department of Sociology, Faculty of Social Sciences, University of Copenhagen, Denmark  
**Contact:** xps@ign.ku.dk  
**ORCID:** [0000-0002-7873-865X](https://orcid.org/0000-0002-7873-865X)

## Overview

This repository accompanies the manuscript *Beyond the mine: Coal production, local economic spillovers and structural dependence in Colombia*. It provides the analytical data and, where included, the replication code used to examine whether changes in industrial coal production are associated with economic growth in nearby territories, including those outside the historical geography of coal extraction and direct royalty receipts.

The study combines official municipal economic accounts with satellite-derived nighttime luminosity, historical royalty records and demographic, geographical and socioeconomic indicators. It examines the geographical distribution, sectoral composition and timing of economic responses to changes in coal production, contributing to debates on the resource curse, productive linkages and the structural dependence of extractive regions.

## Data coverage

The consolidated municipal dataset (`Beyond_the_Mine_Municipal_Master.csv.gz`, also supplied as `data/municipal_master.csv.gz` in the replication package) contains **37,030 municipality-year records, 1,124 distinct municipal codes and 50 variables**, with observations spanning 1992–2024. Not every municipality, variable or year has complete source coverage.

| Data component | Coverage (levels) | Spatial unit |
| --- | --- | --- |
| Municipal GDP (DANE municipal value added) | 2011–2024 | Municipality |
| Harmonised DMSP/VIIRS nighttime lights | 1992–2024 | Municipality, 20 km grid, 7 km grid |
| DMSP-OLS stable lights | 1992–2013 | Municipality, 20 km grid, 7 km grid |
| NASA Black Marble VIIRS | 2012–2024 | Municipality, 20 km grid, 7 km grid |
| EOG VIIRS annual composites | 2013–2024 | Municipality, 20 km grid, 7 km grid |
| Coal production | 1992–2024 | Cesar and La Guajira combined |
| Historical coal royalty records | 1996–2011 | Municipality |
| Historical homicide indicator | 1985–1987 | Municipality |

Additional variables include population, geographical proximity to coalfields, market accessibility, altitude, agricultural land use, coordinates, observed total royalties and international coal prices. Fiscal coverage varies by year. The gridded datasets are supplied separately in the replication package; they are not part of the consolidated municipal file.

## Main variables

| Variable | Description |
| --- | --- |
| `code` | Municipal DIVIPOLA identifier (use five-digit formatting when joining external data) |
| `year` | Calendar year |
| `Municipality_name` | Municipality name |
| `pop`, `pop_gdp` | Historical population series and population associated with GDP inputs, respectively |
| `vam_total_cop` | Nominal municipal value added in Colombian pesos |
| `vam_primary_cop`, `vam_secondary_cop`, `vam_tertiary_cop` | Nominal municipal value added by economic sector |
| `real_gdp_*`, `real_gdp_pc_*` | Real GDP and real GDP per capita, aggregate and sectoral, expressed in constant 2010 Colombian pesos |
| `ntl_harmonized`, `ntl_dmsp`, `ntl_eog`, `ntl_black_marble` | Total nighttime luminosity for each satellite product |
| `combined_tonnes` | Combined annual coal production in Cesar and La Guajira, in tonnes |
| `production` | Annual log change in combined coal production |
| `real_price_2024_usd`, `price` | Real international coal price (constant 2024 USD per tonne) and its annual log change |
| `combined_prox`, `closest_km` | Transformed proximity and distance to coalfield reference locations |
| `real_roy`, `d_roy` | Archived real municipal royalty measure and annual change in transformed royalties |
| `historical_coal_recipient` | Municipality with recorded positive historical coal royalty receipts |
| `core_coal_municipality` | Principal coal-producing municipality |
| `excluded_coal_linked` | Combined historical fiscal or direct production classification used for sample exclusions |

See `DATA_DICTIONARY.md` in the full replication package for definitions, units, source provenance and model-generated variables.

## Empirical approach

The principal analyses relate annual changes in real municipal GDP and nighttime luminosity to annual changes in coal production interacted with geographical proximity to coalfields. Contemporaneous and one- and two-year lagged responses are estimated jointly. Their sum represents the cumulative response over the three-year horizon, rather than a long-difference regression.

GDP outcomes include aggregate, primary, secondary and tertiary GDP, in both total and per capita terms. Annual GDP changes are calculated using natural-log differences, while annual changes in luminosity use differences in the inverse hyperbolic sine transformation, retaining zero-valued light observations.

Models are estimated for the full eligible sample and for a restricted sample excluding principal coal-producing municipalities and historical coal royalty recipients (or overlapping grid cells). They include geographical and historical controls, initial economic conditions, and department and year fixed effects. GDP models additionally control for annual changes in real total municipal royalties. The historical luminosity models omit this control because the available fiscal records do not cover the entire observation period.

The replication package also includes satellite validation against municipal GDP, alternative satellite-product analyses, real coal price specifications, and sensitivity checks for the royalty reform and pandemic years.

## Repository structure

The complete replication archive, when extracted, contains the following files and directories:

```text
Beyond_the_Mine.Rproj
README.md
DATA_DICTIONARY.md
run_all.R
data/                 Analytical input tables and consolidated municipal data
R/                    R scripts for data preparation, estimation and validation
reference_results/    Archived regression estimates and replication benchmarks
figures/              Study-area map, production plot and supporting data
original_python/      Archival Python scripts documenting the original analysis
```

The standalone consolidated municipal file is useful for exploring and reusing the municipal data. For exact estimation samples and the grid regressions, use the complete replication archive rather than the consolidated dataset alone.

## Using the data

R can read the compressed CSV files directly, without manual decompression:

```r
# Standalone dataset
data <- read.csv("Beyond_the_Mine_Municipal_Master.csv.gz")

# Alternatively, within the full replication project
# data <- read.csv("data/municipal_master.csv.gz")

data$DIVIPOLA <- sprintf("%05d", data$code)
head(data)
summary(data)
```

To reproduce the statistical analyses, extract the complete replication archive, open `Beyond_the_Mine.Rproj` in RStudio and execute:

```r
source("run_all.R")
```

The scripts use base R (R 4.3 or later recommended) and write their outputs to `results/`. The full replication requires several GB of available RAM, especially for the finer grid analyses. The original map and production figure are supplied in `figures/`.

## Data sources and limitations

The dataset integrates municipal value added from Colombia's National Administrative Department of Statistics (DANE); coal production statistics from the Colombian mining and energy authorities, including UPME and ANM; municipal fiscal records; and aggregated nighttime-light observations from DMSP-OLS, the harmonised DMSP/VIIRS series, the Earth Observation Group (EOG) and NASA Black Marble. Further source information is provided in the data dictionary and accompanying manuscript.

The files contain spatially aggregated analytical data rather than original satellite rasters or individual records. Missing observations should not be interpreted as zeros. Some early municipal population and historical violence indicators have documented adjustments for administrative changes; their audit tables are included in the replication archive. Analytical sample sizes differ from the full dataset because of data availability, baseline requirements and model-specific restrictions.

Municipal GDP refers to DANE's municipal value-added indicator, not an independently measured municipal gross domestic product series. Nighttime luminosity is complementary to, but not interchangeable with, official economic statistics. The estimated associations should not be interpreted as causal effects without additional identifying assumptions.

The R translation has not yet been executed in RStudio. Archived reference estimates and an independent Python reconstruction check are supplied; review the replication checks after running the R scripts. The precise benchmark for the inherited international coal price series remains to be verified before publication.

## Citation

If you use the dataset or replication materials, please cite:

> Pérez-Sindín, X. S. (2026). *Beyond the mine: Coal production, local economic spillovers and structural dependence in Colombia*. Working manuscript and accompanying research dataset.

Update the citation with the publication details and repository DOI when available.

## Data reuse and licensing

The materials draw on several original data providers. Any redistribution or reuse must respect their applicable attribution requirements, terms of use and licenses. No blanket license is asserted over third-party source data. Please consult the original data documentation and contact the author regarding questions about the assembled dataset.
