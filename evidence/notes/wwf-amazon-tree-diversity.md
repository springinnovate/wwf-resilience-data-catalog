## Findings

Fisher's alpha was highest in nonflooded (terra-firme) forests of the Pebas region and French Guiana, and lower in several sandy-soil, floodplain and swamp forests. The spatial model explained 66% of variation in plot diversity, with higher standard errors in white-sand and swamp forests (Results: Tree alpha-diversity; Figure 1).

## Using these data

The 0.1-degree grid interpolates a dimensionless diversity index from old-growth inventories of trees at least 10 cm in diameter at breast height. It covers the original lowland forest extent. Use it to compare diversity among forest types and regions; Fisher's alpha differs from the number of species per hectare. Low diversity alone does not establish degradation or a need for restoration.

## Limits

- This is a baseline of old-growth conditions across the original forest extent, not a current forest-cover map or evidence of change after an intervention.
- Inventory dates vary. The April 2023 compilation date does not establish a single map observation period.
- Sparse sampling raises uncertainty in white-sand and swamp forests. Variation explained in the fitted model is not a guarantee of accuracy at unsampled sites.
- The map assumes WGS84 (EPSG:4326) because the source gives longitude and latitude without specifying a datum. The original ASCII grid is available for download with the GeoTIFF.

## Sources

- [ter Steege et al. (2023), diversity results](https://www.nature.com/articles/s42003-023-05514-6). PDF p.2, Results: Tree alpha-diversity; Figure 1 on PDF p.3; Supplementary Figure 2 discussed in Results. Regional alpha-diversity pattern, 66% fitted-model explained variation and higher errors in white-sand and swamp forests.
- [ter Steege et al. (2023), sampling and map construction](https://www.nature.com/articles/s42003-023-05514-6). PDF p.2, original-forest mapping scope and sampling caveats; PDF p.8, Methods: Tree data and Modelling density, diversity, and richness patterns. Old-growth inventories; diameter-at-breast-height threshold of 10 cm; April 2023 compilation; interpolation by forest/soil group over original extent; hectare standardization for richness.
- [Amazon tree flora data, version 2](https://doi.org/10.6084/m9.figshare.22786166.v2). TreeDiversity.asc; TreeDiversityScript.R and TreeDiversityFunctions.R. Exact output variable and scripts. The full review records source-grid identity and the lack of a documented geographic CRS.
