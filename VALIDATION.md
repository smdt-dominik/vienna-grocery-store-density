# Quality Assurance and Validation

**Project:** Grocery Store Density and Spatial Distribution in Vienna, Austria

**Author:** Dominik Schmidt

**Initial validation:** December 11, 2026

**Supplementary validation:** December 14, 2026

**Software:** QGIS 3.44.16

[Return to the project overview](README.md)

---

## 1. Validation Overview

A systematic quality assurance process was conducted to assess the internal consistency, calculation accuracy, geometry validity and methodological reliability of the spatial analysis.

The validation combined quantitative checks, attribute inspection, geometry testing, visual assessment and comparison with an official external reference.

The objective was to establish whether the analytical results are suitable for preliminary geographic grocery store density assessment within the defined scope of the project.

## 2. Feature Count Verification

The original and processed datasets were inspected to verify feature count consistency throughout the analytical workflow.

| Indicator | Feature count |
|---|---:|
| Original grocery store dataset | 1,459 |
| Confirmed duplicate records removed | 2 |
| Cleaned grocery store dataset | 1,457 |
| Original municipal district boundaries | 23 |
| Final analytical district dataset | 23 |
| Aggregated grocery store count across all districts | 1,457 |
| Difference between cleaned input and aggregated output | 0 |

The cleaned input and aggregated output counts are consistent. All 23 municipal districts were retained throughout the analytical workflow.

Matching aggregate counts supports the consistency of the spatial aggregation but does not independently establish the positional accuracy of individual grocery store locations.

**Validation status: Passed.**

## 3. Measurement Units and Calculation Accuracy

The area conversion and grocery store density calculations were independently recalculated and compared with the stored analytical values for all 23 municipal districts.

### 3.1 Area Conversion

The original district area attribute, `FLAECHE`, was converted from square metres to square kilometres using the QGIS Field Calculator:

```text
"FLAECHE" / 1000000.0
```

The resulting values were stored in `area_km2`.

The following expression was subsequently used to verify the stored area values:

```text
"FLAECHE" / 1000000.0 - "area_km2"
```

### Validation Results

| Indicator | Result |
|---|---:|
| Districts assessed | 23 |
| Minimum difference | -0.0000004852 km² |
| Maximum difference | 0.0000004593 km² |
| Maximum absolute difference | Less than 0.5 m² |
| Missing values | 0 |

The observed differences are consistent with numerical rounding.

### 3.2 Grocery Store Density Calculation

Grocery store density was calculated using the following QGIS Field Calculator expression:

```text
"NUMPOINTS" / "area_km2"
```

The resulting values were stored in `stores_per_km2`.

The following expression was subsequently used to verify the stored density values:

```text
"NUMPOINTS" / "area_km2" - "stores_per_km2"
```

### Validation Results

| Indicator | Result |
|---|---:|
| Districts assessed | 23 |
| Minimum difference | -0.000000475334 stores/km² |
| Maximum difference | 0.000000458572 stores/km² |
| Maximum absolute difference | Less than 0.0000005 stores/km² |
| Missing values | 0 |

The observed differences are consistent with numerical rounding and do not meaningfully affect the analytical results or district rankings.

### 3.3 Measurement Units

| Analytical parameter | Unit |
|---|---|
| Original district area | Square metres (m²) |
| Converted district area | Square kilometres (km²) |
| Grocery store density | Stores per square kilometre |
| Heat map smoothing radius | Metres |
| Heat map radius | 750 metres |

**Validation status: Passed.**

## 4. Coordinate Reference System

The coordinate reference systems of the cleaned grocery store dataset, municipal district boundaries, final analytical dataset and QGIS project were individually verified.

| Dataset or project | Coordinate reference system |
|---|---|
| Cleaned grocery store locations | EPSG:31256 |
| Original municipal district boundaries | EPSG:31256 |
| Final analytical density dataset | EPSG:31256 |
| QGIS project | EPSG:31256 |

### Coordinate Reference System Properties

| Parameter | Configuration |
|---|---|
| Name | MGI / Austria GK East |
| EPSG code | 31256 |
| CRS type | Projected |
| Projection method | Transverse Mercator |
| Measurement unit | Metres |

All analytical layers use a consistent projected coordinate reference system appropriate for the study area and the distance-based visualisation parameters.

**Validation status: Passed.**

## 5. Geometry Validity Assessment

A supplementary geometry validity assessment was conducted on December 14, 2026.

All three datasets were individually assessed using the QGIS Check Validity algorithm.

### Validation Configuration

| Parameter | Configuration |
|---|---|
| Software | QGIS 3.44.16 |
| Processing algorithm | Check Validity |
| Validation engine | GEOS 3.14.1 |
| Ignore ring self-intersections | Disabled |
| Feature selection | All features |
| Output configuration | Temporary layers |

### Validation Results

| Dataset | Geometry type | Valid features | Invalid features | Reported errors |
|---|---|---:|---:|---:|
| Cleaned grocery store locations | Point | 1,457 | 0 | 0 |
| Original municipal district boundaries | Polygon | 23 | 0 | 0 |
| Final analytical density dataset | Polygon | 23 | 0 | 0 |
| **Total feature checks** | | **1,503** | **0** | **0** |

All tested geometries passed the validity assessment. No geometry repairs were required as a result of the supplementary validation.

The total represents feature checks across three datasets rather than 1,503 distinct real-world geographic entities.

Geometry validity establishes the structural validity of individual features. It does not independently verify positional accuracy, real-world data completeness or topological consistency between neighbouring polygons.

**Validation status: Passed.**

## 6. Attribute Data Completeness

The completeness of essential analytical fields and selected descriptive attributes was assessed using the QGIS statistical summary tool.

### 6.1 Grocery Store Attributes

| Attribute | Total features | Missing values | Completeness |
|---|---:|---:|---:|
| Store classification | 1,457 | 0 | 100% |
| Store name | 1,457 | 14 | 99.04% |
| Street name | 1,457 | 539 | 63.01% |

All grocery store features belong to one of the two intended OpenStreetMap classifications:

- `shop=supermarket`
- `shop=convenience`

Missing descriptive attributes do not directly prevent coordinate-based spatial analysis. However, they may restrict address-based verification and duplicate identification.

### 6.2 Analytical District Attributes

| Attribute | Total features | Missing values | Completeness |
|---|---:|---:|---:|
| District store count | 23 | 0 | 100% |
| District area | 23 | 0 | 100% |
| Grocery store density | 23 | 0 | 100% |
| District ranking | 23 | 0 | 100% |

All essential analytical attributes were complete.

### 6.3 Real-World Dataset Coverage

A brief visual inspection supported by local geographic knowledge revealed no obvious missing grocery store locations.

However, the completeness of the OpenStreetMap dataset was not comprehensively verified against an independent inventory of grocery retail establishments.

Missing, outdated, incorrectly classified or duplicated establishments may therefore remain in the dataset.

**Validation status: Passed with documented limitations.**

## 7. District Ranking Verification

All 23 municipal districts were ranked in ascending order according to the calculated grocery store density values.

The ranking was generated using the following QGIS Field Calculator expression:

```text
array_find(
    array_agg(
        "stores_per_km2",
        order_by := "stores_per_km2"
    ),
    "stores_per_km2"
) + 1
```

The calculated ranking values were stored in the integer attribute `density_rank`.

### Ranking Statistics

| Indicator | Result |
|---|---:|
| Number of ranking values | 23 |
| Unique ranking values | 23 |
| Minimum rank | 1 |
| Maximum rank | 23 |
| Sum of ranking values | 276 |
| Missing ranking values | 0 |

The district ranking was visually verified against the ascending grocery store density values in the attribute table.

All ranking values were unique, complete and correctly ordered.

### Lowest-Density Districts

| Rank | District number | Municipal district | Stores/km² |
|---:|---:|---|---:|
| 1 | 13 | Hietzing | 0.85 |
| 2 | 22 | Donaustadt | 1.21 |
| 3 | 14 | Penzing | 1.66 |
| 4 | 19 | Döbling | 1.76 |
| 5 | 23 | Liesing | 1.87 |

These results identify initial candidates for further retail location assessment.

The ranking expression assigns identical ranks to identical density values. This does not affect the current analysis because all 23 district density values are unique.

Low geographic grocery store density alone does not establish inadequate accessibility or unmet retail demand.

**Validation status: Passed.**

## 8. External Reference Verification

The total calculated administrative area of Vienna was compared with official statistics published by the City of Vienna.

| Indicator | Result |
|---|---:|
| Calculated administrative area | 414.871 km² |
| Official published administrative area | 414.9 km² |
| Absolute difference | 0.029 km² |
| Relative difference | Approximately 0.007% |

The calculated area matches the official published figure when rounded to one decimal place.

This comparison supports the plausibility of the aggregated district area values and measurement units. It does not independently establish the accuracy of individual district boundaries or the completeness of the grocery store dataset.

**External reference:** [City of Vienna — Statistics](https://www.wien.gv.at/en/administration/statistics)

**Accessed:** December 11, 2026.

**Validation status: Passed.**

## 9. Quality Assurance Summary

| Validation category | Result | Status |
|---|---|---|
| Feature count consistency | 1,457 cleaned input and aggregated output features | Passed |
| District completeness | All 23 districts retained | Passed |
| Area conversion | Maximum absolute difference below 0.5 m² | Passed |
| Density calculation | Maximum absolute difference below 0.0000005 stores/km² | Passed |
| Coordinate reference system | Consistent EPSG:31256 | Passed |
| Geometry validity | 1,503 feature checks passed; no reported errors | Passed |
| Essential analytical attributes | No missing values | Passed |
| District ranking | 23 unique and correctly ordered ranks | Passed |
| External area comparison | Agreement when rounded to one decimal place | Passed |
| Descriptive attribute completeness | 14 missing names and 539 missing street names | Passed with limitations |
| Real-world grocery store coverage | Not comprehensively verified | Documented limitation |
| Inter-district topology | Not independently assessed | Documented limitation |
| Positional accuracy | Not independently quantified | Documented limitation |

## 10. Validation Conclusion

The quality assurance process identified no numerical corrections or geometry repairs required for the existing analytical datasets.

The verified results demonstrate internal feature count consistency, calculation accuracy, complete essential analytical attributes, structurally valid geometries and correctly ordered district rankings.

The external reference comparison additionally supports the plausibility of the total calculated administrative area.

The analytical results are considered suitable for preliminary geographic grocery store density assessment and exploratory urban retail planning within the defined methodological scope.

The validation does not establish complete real-world grocery store coverage, positional accuracy, retail accessibility or unmet consumer demand.

Further methodological and data-related limitations are documented in the main project README.

---

[Return to the project overview](README.md)
