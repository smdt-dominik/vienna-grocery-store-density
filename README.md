# Grocery Store Density and Spatial Distribution in Vienna, Austria

**Project status: Completed | December 2026**

## Project Overview

This geospatial portfolio project investigates the geographic density and spatial distribution of grocery stores across Vienna, Austria, using QGIS 3.44.16 and open geospatial data.

The analysis evaluates 1,457 mapped grocery store locations across Vienna's 23 municipal districts through geospatial data preparation, point-in-polygon analysis, area-normalized density calculations and district ranking.

A district-level choropleth map and a location-based heat map provide complementary perspectives on geographic density and local store concentration.

The results identify Hietzing, Donaustadt, Penzing, Döbling and Liesing as initial candidates for further retail location assessment.

The project was completed as part of the Next Move Challenge and demonstrates practical competencies in geospatial data management, spatial analysis, cartographic visualization and quality assurance.

### Operational Definition

For the purposes of this study, the term *grocery stores* refers collectively to retail establishments classified in OpenStreetMap as supermarkets (`shop=supermarket`) or convenience stores (`shop=convenience`).

Other food retail categories, including establishments separately classified as `shop=grocery`, bakeries, butcher shops, greengrocers and specialised food retailers, are excluded from the analysis.

Unless otherwise specified, all references to grocery store locations, geographic density and spatial concentration refer exclusively to these two selected OpenStreetMap categories.

## Project Highlights

| Indicator | Result |
|---|---:|
| Grocery store locations analyzed | 1,457 |
| Municipal districts analyzed | 23 |
| Confirmed duplicate records removed | 2 |
| Districts identified for further assessment | 5 |
| Final analytical maps | 2 |
| Primary GIS software | QGIS 3.44.16 |

**Core competencies:** Geospatial data management · Coordinate reference systems · Data cleaning · Point-in-polygon analysis · Spatial aggregation · Density calculation · District ranking · Cartographic visualization · Quality assurance (QA/QC)

**Practical application:** Urban spatial analysis, retail location assessment and geographic decision support.


## Research Question

Which municipal districts in Vienna exhibit the lowest geographic grocery store density, and how can these findings inform preliminary retail location assessment?

**Target audience:** Urban planners and retail location analysts.


## Grocery Store Density Map

![Grocery Store Density in Vienna, Austria](Vienna_Grocery_Density_Choropleth.png)

*Figure 1: Geographic density of supermarkets and convenience stores across Vienna's 23 municipal districts, based on 1,457 mapped store locations. December 2026.*

## Grocery Store Concentration Heat Map

![Grocery Store Concentration in Vienna, Austria](Vienna_Grocery_Stores_Heatmap.png)

*Figure 2: Relative spatial concentration of supermarkets and convenience stores across Vienna's 23 municipal districts, based on 1,457 mapped store locations and a 750 m smoothing radius. December 2026.*

The heat map illustrates relative local concentrations of mapped grocery store locations using a continuous colour gradient and a smoothing radius of 750 metres.

Map data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0; Stadt Wien – Bezirksgrenzen Wien, CC BY 4.0.

Basemap: [OpenFreeMap Liberty](https://openfreemap.org/), © [OpenMapTiles](https://openmaptiles.org/), © OpenStreetMap contributors.

## GIS Skills Demonstrated

### Geospatial Data Management

- OpenStreetMap data extraction using Overpass Turbo.
- Vector data import and GeoPackage management.
- Coordinate reference system harmonization and reprojection.
- Geometry validation and duplicate identification.
- Attribute data management and data quality assessment.

### Spatial Analysis

- Point-in-polygon analysis.
- Spatial aggregation of point features.
- Area-normalized density calculations.
- Attribute-based district ranking.
- Descriptive statistical analysis.
- Analytical quality assurance and validation.
- Interpretation of spatial patterns in an urban planning context.

### Cartography and Geographic Visualization

- Choropleth mapping using Natural Breaks (Jenks) classification.
- Location-based heat map visualization.
- Continuous and classified colour schemes.
- Cartographic typography and visual hierarchy.
- Custom HTML/CSS charts within QGIS print layouts.
- Map layout design, source attribution and publication.

## Data Sources

The analysis is based on two openly available geospatial datasets covering the administrative area of Vienna, Austria.

| Dataset | Source | Raw features | Analytical features | Licence |
|---|---|---:|---:|---|
| Grocery store locations | OpenStreetMap via Overpass Turbo | 1,459 | 1,457 | ODbL 1.0 |
| Municipal district boundaries | Stadt Wien | 23 | 23 | CC BY 4.0 |

### Temporal Reference

- Grocery store data extraction: December 10, 2026.
- Municipal district boundary feature timestamp: November 26, 2026.
- Analysis period: December 2026.

### Source Links

- [OpenStreetMap](https://www.openstreetmap.org/)
- [Overpass Turbo](https://overpass-turbo.eu/)
- [Stadt Wien — Bezirksgrenzen Wien](https://www.data.gv.at/datasets/2ee6b8bf-6292-413c-bb8b-bd22dbb2ad4b)

The original grocery store dataset was reduced from 1,459 to 1,457 features following the identification and removal of two confirmed duplicate records. All 23 municipal district features were retained throughout the analytical workflow.
## Methodology

The primary analytical method is ranking municipal districts by grocery store density per square kilometre using point-in-polygon analysis in QGIS 3.44.16.

### 1. Data Acquisition

- Extracted supermarket and convenience store locations from OpenStreetMap using Overpass Turbo.
- Selected features classified as `shop=supermarket` or `shop=convenience`.
- Obtained official municipal district boundaries from the City of Vienna's open government data portal.
- Imported both datasets into QGIS.

#### OpenStreetMap Extraction Query

The grocery store dataset was acquired using the following Overpass QL query executed in Overpass Turbo:

```overpass
[out:json][timeout:120];

{{geocodeArea:Vienna, Austria}}->.searchArea;

(
  nwr["shop"="supermarket"](area.searchArea);
  nwr["shop"="convenience"](area.searchArea);
);

out center;
```

The query searches for OpenStreetMap nodes, ways and relations classified as supermarkets or convenience stores within the defined geographic area of Vienna.

The `out center` instruction requests representative point coordinates for ways and relations based on the centres of their bounding boxes, while nodes retain their original geographic coordinates.

This approach enables point-based spatial analysis of grocery stores mapped using different OpenStreetMap element types.

The extraction query does not specify a historical database timestamp. Re-executing it at a later date may therefore produce different results due to ongoing OpenStreetMap updates.

**Technical reference:** [Overpass API Documentation — Data Formats](https://dev.overpass-api.de/overpass-doc/en/targets/formats.html).

#### Preliminary Spatial Distribution

Following data acquisition and import into QGIS, a preliminary distribution map was created to inspect the geographic coverage and spatial distribution of the original grocery store dataset.

![Preliminary grocery store distribution map of Vienna](Vienna_Grocery_Stores_preliminary.png)

*Figure 3: Preliminary spatial distribution of grocery store features across Vienna's 23 municipal districts before data cleaning and spatial analysis.*

Map data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0; Stadt Wien, [Bezirksgrenzen Wien](https://www.data.gv.at/datasets/2ee6b8bf-6292-413c-bb8b-bd22dbb2ad4b), CC BY 4.0.

### 2. Data Preparation and Quality Control

- Inspected attribute tables and spatial distribution.
- Harmonized the coordinate reference systems using EPSG:31256 (MGI / Austria GK East).
- Performed geometry validity checks.
- Exported the cleaned point dataset as a GeoPackage.

#### Geometry Handling and Data Storage

The original OpenStreetMap dataset was exported from Overpass Turbo in GeoJSON format and imported into QGIS 3.44.16.

The extraction query requested representative point coordinates for OpenStreetMap ways and relations using the `out center` instruction, while nodes retained their original geographic coordinates.

The grocery store point dataset was reprojected into the metre-based coordinate reference system MGI / Austria GK East (EPSG:31256), ensuring consistency with the official municipal district boundary dataset.

Following data preparation and duplicate removal, the cleaned dataset was stored as a GeoPackage with the following properties:

| Parameter | Configuration |
|---|---|
| Original export format | GeoJSON |
| Final storage format | GeoPackage (GPKG) |
| Geometry type | Point |
| Original feature count | 1,459 |
| Cleaned feature count | 1,457 |
| Coordinate reference system | EPSG:31256 — MGI / Austria GK East |
| Measurement unit | Metres |
| Character encoding | UTF-8 |

The resulting dataset provided the spatial foundation for the subsequent point-in-polygon analysis and location-based heat map visualization.

#### Geometry Validity Assessment

A supplementary geometry validity assessment was conducted on December 14, 2026, using the QGIS Check Validity algorithm with the GEOS 3.14.1 validation engine.

All three datasets were assessed, with ring self-intersections not ignored.

| Dataset | Geometry type | Valid features | Invalid features | Reported errors |
|---|---|---:|---:|---:|
| Cleaned grocery store locations | Point | 1,457 | 0 | 0 |
| Original municipal district boundaries | Polygon | 23 | 0 | 0 |
| Final analytical density dataset | Polygon | 23 | 0 | 0 |
| **Total** | | **1,503** | **0** | **0** |

All tested geometries passed the validity assessment. No geometry repairs were required as a result of this supplementary validation.

Geometry validity establishes the structural validity of individual features but does not independently verify positional accuracy, real-world data completeness or topological consistency between neighbouring district polygons.

#### Duplicate Identification and Removal

Potential duplicate grocery store records were investigated using a combination of attribute comparison, spatial analysis and manual verification.

The assessment considered:

- Store names and available address attributes.
- Coincident or spatially proximate feature locations.
- Spatial distance measurements between potential duplicate records.
- Visual inspection and local knowledge of the study area.

Potential duplicates were evaluated individually to distinguish multiple representations of the same establishment from separate grocery stores located close to one another.

Two confirmed duplicate records were removed, reducing the original dataset from 1,459 to 1,457 features, equivalent to a reduction of approximately 0.14%.

This approach minimised the risk of incorrectly removing legitimate grocery store locations solely on the basis of spatial proximity.

### 3. Spatial Analysis

- Applied the QGIS Count Points in Polygon algorithm.
- Counted grocery store locations within each of Vienna's 23 municipal districts.
- Stored the results in the `NUMPOINTS` attribute.
- Verified that the sum of district-level store counts matched the cleaned dataset of 1,457 features.

### 4. Density Calculation

Converted the existing district area attribute from square metres to square kilometres:

`area_km2 = FLAECHE / 1000000.0`

Calculated grocery store density for each district:

`stores_per_km2 = NUMPOINTS / area_km2`

Normalizing store counts by district area enables geographic density comparisons between districts of different sizes.

### 5. District Ranking

All 23 municipal districts were ranked in ascending order according to the calculated `stores_per_km2` attribute using the QGIS Field Calculator.

A new integer attribute, `density_rank`, was created using the following QGIS expression:

```sql
array_find(
    array_agg(
        "stores_per_km2",
        order_by := "stores_per_km2"
    ),
    "stores_per_km2"
) + 1
```

The expression aggregates all district density values into an ascending array and determines the position of each district's density value within that array. Adding 1 converts the zero-based array position into a ranking beginning at 1.

Rank 1 represents the district with the lowest geographic grocery store density, while rank 23 represents the district with the highest density.

All 23 district density values were unique, resulting in 23 distinct ranking values without ties.

During subsequent quality assurance, the ranking values were verified against the calculated grocery store densities.

The final analytical polygon dataset was exported as a GeoPackage (`vienna_grocery_density.gpkg`).

### 6. Cartographic Visualization

- Created a choropleth map using grocery stores per square kilometre.
- Applied Natural Breaks (Jenks) classification with five classes.
- Used a sequential blue colour scheme to represent density.
- Labelled districts using their official municipal district numbers.
- Created a custom horizontal bar chart using HTML and CSS within the QGIS print layout.
- Integrated district names, proportional density bars and numerical density values.
- Added a legend, scale bar, geographic north indicator, methodology and source attribution.
- Exported and visually validated the final map.

#### Technical Implementation Note

The integrated horizontal bar chart was implemented using custom HTML and CSS within the QGIS print layout.

The chart displays municipal district names, proportional density bars and numerical grocery store density values derived from the December 2026 spatial analysis.

The chart uses static values rather than a dynamic connection to the underlying analytical dataset. Consequently, changes to the source data or density calculations require manual updating of the chart.

### 7. Location-Based Heat Map Visualization

A location-based heat map was produced using the QGIS Heatmap renderer and the cleaned dataset of 1,457 mapped grocery store locations.

#### Renderer Configuration

| Parameter | Configuration |
|---|---|
| Renderer | QGIS Heatmap |
| Input geometry | Point |
| Input features | 1,457 |
| Smoothing radius | 750 metres |
| Radius unit | Map units |
| Coordinate reference system | EPSG:31256 — MGI / Austria GK East |
| Feature weighting | Equal weighting |
| Maximum intensity | Automatic |
| Colour gradient | Custom Viridis-inspired continuous gradient |
| Rendering quality | Best |
| Visualization type | Relative spatial concentration |

The automatic maximum intensity setting scales the rendered heat map. Consequently, the colour gradient represents relative spatial concentrations rather than an absolute measurement of grocery stores per square kilometre.

#### Cartographic Implementation

- Used OpenFreeMap Liberty as a simplified geographic background.
- Reduced basemap opacity and disabled distracting basemap labels.
- Added municipal district boundaries and official district identifiers.
- Created a continuous legend representing low to high relative store concentration.
- Integrated a municipal district reference list using HTML and CSS.
- Added a scale bar, north indicator, methodology and source attribution.
- Designed and exported an A4 landscape map layout.



## Quality Assurance and Validation

A systematic quality assurance process was conducted on December 11, 2026, to verify the consistency, accuracy and reliability of the spatial analysis. All checks were performed using QGIS 3.44.16.

### 1. Feature Count Verification

- Cleaned grocery store dataset: 1,457 point features.
- Original municipal district boundaries: 23 polygon features.
- Final analytical dataset: 23 polygon features.
- Aggregated grocery store count across all districts: 1,457.
- Difference between input and aggregated output counts: 0.

The input and output counts are consistent, with all municipal districts retained throughout the analytical workflow.

**Validation status: Passed.**

### 2. Measurement Units and Calculation Accuracy

The area conversion and grocery store density calculations were independently recalculated and compared with the stored analytical values for all 23 municipal districts.

- District area: square kilometres (km²).
- Grocery store density: stores per square kilometre (stores/km²).
- Heat map smoothing radius: 750 metres.
- Maximum absolute area conversion difference: less than 0.5 m² per district.
- Maximum absolute density calculation difference: less than 0.0000005 stores/km².

The observed differences are consistent with numerical rounding and do not meaningfully affect the analytical results or district rankings.

**Validation status: Passed.**

### 3. Coordinate Reference System

The coordinate reference systems of the cleaned grocery store dataset, municipal district boundaries, final analytical dataset and QGIS project were individually verified.

- Coordinate reference system: MGI / Austria GK East.
- EPSG code: 31256.
- Projection method: Transverse Mercator.
- Measurement unit: metres.

All analytical layers use a consistent projected coordinate reference system appropriate for the study area.

**Validation status: Passed.**

### 4. Data Completeness

The completeness of essential analytical fields and selected descriptive attributes was assessed using the QGIS statistical summary tool.

| Attribute | Missing values | Completeness |
|---|---:|---:|
| Store classification | 0 | 100% |
| Store name | 14 | 99.04% |
| Street name | 539 | 63.01% |
| District store count | 0 | 100% |
| District area | 0 | 100% |
| Grocery store density | 0 | 100% |
| District ranking | 0 | 100% |

All 1,457 grocery store features belong to one of the two intended OpenStreetMap classifications: `shop=supermarket` or `shop=convenience`.

Missing descriptive attributes do not directly prevent coordinate-based spatial analysis. However, they may restrict address-based verification and duplicate identification.

A brief visual inspection supported by local knowledge revealed no obvious missing grocery store locations. Nevertheless, complete real-world coverage of the OpenStreetMap dataset cannot be guaranteed.

**Validation status: Passed with documented limitations.**

### 5. Analytical Results and Research Question

The final district rankings were verified against the calculated grocery store density values. All 23 districts have unique and correctly ordered ranking values.

The five districts with the lowest geographic grocery store density are:

| Rank | Municipal district | Stores/km² |
|---:|---|---:|
| 1 | Hietzing | 0.85 |
| 2 | Donaustadt | 1.21 |
| 3 | Penzing | 1.66 |
| 4 | Döbling | 1.76 |
| 5 | Liesing | 1.87 |

The results answer the research question and provide a basis for identifying districts requiring further retail location assessment.

The interpretation explicitly acknowledges that geographic grocery store density alone does not establish inadequate accessibility or unmet retail demand.

**Validation status: Passed.**

### 6. External Reference Verification

The total calculated administrative area of Vienna was compared with the official statistics published by the City of Vienna.

| Indicator | Result |
|---|---:|
| Calculated area | 414.871 km² |
| Official published area | 414.9 km² |
| Absolute difference | 0.029 km² |
| Relative difference | 0.007% |

The calculated area matches the official published figure when rounded to one decimal place.

This comparison supports the accuracy of the aggregated area values and measurement units. It does not independently verify the completeness or accuracy of the grocery store dataset.

**Reference:** [City of Vienna — Statistics](https://www.wien.gv.at/en/administration/statistics)

Accessed: December 11, 2026.

**Validation status: Passed.**

### Quality Assurance Summary

| Validation check | Status |
|---|---|
| Feature counts | Passed |
| Measurement units and calculations | Passed |
| Coordinate reference system | Passed |
| Data completeness | Passed with limitations |
| Research question and interpretation | Passed |
| External reference verification | Passed |

All six validation checks were successfully completed. No numerical corrections were identified as necessary. Remaining data quality and methodological limitations are documented in the Limitations section.

The results are considered suitable for preliminary geographic grocery store density assessment and exploratory urban retail planning within the defined scope of this project.

## Key Findings and Interpretation

The spatial analysis identified substantial differences in grocery store density across Vienna's 23 municipal districts.

### Summary Statistics

| Indicator | Result |
|---|---:|
| Original grocery store features | 1,459 |
| Confirmed duplicate records removed | 2 |
| Cleaned grocery store locations | 1,457 |
| Municipal districts analyzed | 23 |
| Lowest density | 0.85 stores/km² |
| Highest density | 27.98 stores/km² |

### Districts with the Lowest Grocery Store Density

| Density Rank | District Number | District | Grocery Stores per km² |
|---:|---:|---|---:|
| 1 | 13 | Hietzing | 0.85 |
| 2 | 22 | Donaustadt | 1.21 |
| 3 | 14 | Penzing | 1.66 |
| 4 | 19 | Döbling | 1.76 |
| 5 | 23 | Liesing | 1.87 |

### Spatial Patterns

- Grocery store density is generally higher in Vienna's compact inner-city districts.
- Neubau (07) has the highest geographic grocery store density, followed by Mariahilf (06).
- Outer districts generally exhibit lower grocery store densities.
- Larger administrative areas containing forests, agricultural land and other non-residential areas may contribute to lower calculated densities.

### Land Use and Urban Morphology: Hietzing

Hietzing's low geographic grocery store density may partly be explained by its land-use structure and urban morphology.

Large non-residential areas, including the Lainzer Tiergarten and Schönbrunn Palace Park, contribute substantially to the district's administrative area.

Furthermore, Hietzing's lower-density residential development, including single-family housing, contrasts with the compact perimeter-block development (*Blockrandbebauung*) characteristic of inner-city districts such as Neubau.

These factors may contribute to differences in population density, grocery store distribution and retail demand.

Consequently, low geographic grocery store density should not automatically be interpreted as inadequate grocery store accessibility or unmet retail demand.

This interpretation is based on visual observation and local knowledge rather than a quantitative analysis of land use, housing typology or population density.

### Comparison of District Density and Local Store Concentration

The choropleth map and location-based heat map reveal complementary aspects of Vienna's grocery store distribution.

- Neubau (07) has the highest district-level grocery store density, with 27.98 stores/km².
- Mariahilf (06) follows with 24.74 stores/km².
- Favoriten (10), despite having a district-level density of only 5.56 stores/km², displays the strongest visible local store concentration in the heat map.
- Local concentrations are also visible in Brigittenau, Floridsdorf and several inner-city districts.
- Peripheral districts exhibit more dispersed grocery store distribution patterns.

These findings demonstrate that district-level averages can conceal important local spatial variations.

Combining both visualizations provides a more comprehensive understanding of grocery store distribution and supports more informed preliminary retail location assessments.

### Implications for Urban Retail Planning

The geographic grocery store density ranking can serve as a first-stage spatial screening tool for urban retail location assessment.

Hietzing, Donaustadt, Penzing, Döbling and Liesing exhibit the lowest geographic grocery store densities and represent potential candidates for further investigation.

However, low geographic density alone does not establish inadequate grocery store accessibility or unmet retail demand.

Subsequent assessment should incorporate population distribution, residential land use, pedestrian accessibility and existing retail capacity before identifying potentially underserved areas or recommending new grocery store locations.

## Conclusion

The analysis identified substantial differences in geographic grocery store density across Vienna's 23 municipal districts.

The combination of district-level density analysis and location-based heat map visualization revealed both broader geographic patterns and local spatial concentrations that may be concealed by administrative district averages.

The findings demonstrate the potential of open geospatial data and GIS-based spatial analysis to support preliminary urban retail location assessment.

While further demographic, land-use and accessibility analysis would be required to evaluate retail demand, this project establishes a documented and validated foundation for subsequent investigation.



## Project Deliverables

- [x] Data acquisition
- [x] Data import into QGIS
- [x] Preliminary grocery store distribution map
- [x] Data quality checks and duplicate removal
- [x] Spatial analysis
- [x] District density calculation and ranking
- [x] Choropleth map
- [x] Integrated horizontal density bar chart
- [x] Location-based heat map
- [x] Comparative interpretation of both visualizations
- [x] Final results and interpretation of district density
- [x] Methodology documentation
- [x] Analytical limitations and data attribution



## Software and Tools

- QGIS 3.44.16
- OpenStreetMap
- Overpass Turbo
- GitHub
- ChatGPT — AI-assisted workflow guidance, troubleshooting and documentation support.




## Limitations

- **Dataset completeness:** The analysis relies on OpenStreetMap data, which may contain missing, outdated or incorrectly classified store locations.

- **Data quality:** The original dataset contained 1,459 grocery store features. Two confirmed duplicates were removed following attribute comparison, spatial verification and local knowledge, resulting in 1,457 features. Undetected duplicates may remain.

- **Store classification:** The analysis includes supermarkets (`shop=supermarket`) and convenience stores (`shop=convenience`). Other food retailers, such as bakeries, butcher shops and greengrocers, are excluded unless tagged within one of the included categories.

- **Equal weighting:** All grocery store locations are weighted equally, regardless of store size, product variety, opening hours or customer capacity.

- **Geographic density:** Grocery store density is calculated using the total administrative area of each municipal district. The analysis does not account for population distribution, residential land use or walking accessibility. Large areas of forest, agricultural land and other non-residential land can influence the calculated density.

- **Interpretation:** Low geographic store density should not be interpreted as evidence of inadequate grocery store accessibility. The project identifies districts for further retail location assessment rather than definitive locations for new grocery stores.

- **Static visualization:** The accompanying horizontal bar chart uses static values derived from the December 2026 spatial analysis and requires manual updating if the underlying dataset changes.

- **Relative heat map intensity:** The heat map represents relative local concentrations of grocery store locations rather than absolute grocery store density per square kilometre.

- **Smoothing radius:** The selected radius of 750 metres influences the appearance, size and intensity of visible concentrations. Different radius settings may produce different spatial patterns.

- **Statistical significance:** The heat map is an exploratory geographic visualization. No statistical hotspot significance testing was performed.

- **Boundary effects:** The analysis includes mapped grocery stores within Vienna's administrative boundaries. Grocery stores outside Vienna are not considered, which may influence the interpretation of concentrations near the city boundary.

- **Accessibility:** Local grocery store concentrations do not directly represent walking distances, travel times, population demand or the accessibility of grocery stores to residents.

  

## Data Licensing

- OpenStreetMap: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- Stadt Wien: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


## Author

Dominik Schmidt

GIS Portfolio | The Next Move Challenge 2026
