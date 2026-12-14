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

- Grocery store data extraction: December 9, 2026.
- Municipal district boundary data acquisition: December 9, 2026.
- Municipal district boundary feature timestamp: November 26, 2026.
- Data preparation and spatial analysis: December 10, 2026.
- Initial quality assurance: December 11, 2026.
- Supplementary geometry validation: December 14, 2026.


### Source Links

- [OpenStreetMap](https://www.openstreetmap.org/)
- [Overpass Turbo](https://overpass-turbo.eu/)
- [Stadt Wien — Bezirksgrenzen Wien](https://www.data.gv.at/datasets/2ee6b8bf-6292-413c-bb8b-bd22dbb2ad4b)
- [Stadt Wien — Direct WFS Data Download (GeoJSON, EPSG:31256)](https://data.wien.gv.at/daten/geo?service=WFS&request=GetFeature&version=1.1.0&typeName=ogdwien:BEZIRKSGRENZEOGD&srsName=EPSG:31256&outputFormat=json)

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

Geometry validity checks were performed using the QGIS Check Validity algorithm. Supplementary validation conducted on December 14, 2026, using GEOS 3.14.1 confirmed that all tested geometries across the three datasets were structurally valid, with no reported geometry errors.

Detailed validation parameters, feature counts and methodological limitations are documented in the [Quality Assurance and Validation Report](VALIDATION.md#5-geometry-validity-assessment).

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

Grocery store density was calculated using the QGIS Field Calculator in two stages.

#### Area Conversion

The official municipal district area attribute, `FLAECHE`, was converted from square metres to square kilometres using the following QGIS expression:

```text
"FLAECHE" / 1000000.0
```

The resulting values were stored in the decimal attribute `area_km2`.

#### Grocery Store Density

Grocery store density was calculated by dividing the number of mapped grocery store locations within each district by its total administrative area:

```text
"NUMPOINTS" / "area_km2"
```

The resulting values were stored in the decimal attribute `stores_per_km2` and expressed as grocery stores per square kilometre.

Normalizing store counts by district area enables geographic density comparisons between districts of different sizes.

Both calculations were subsequently verified for all 23 municipal districts. Detailed verification procedures and numerical results are documented in the [Quality Assurance and Validation Report](VALIDATION.md#3-measurement-units-and-calculation-accuracy).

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

A systematic quality assurance process was conducted on December 11 and 14, 2026, using QGIS 3.44.16 to assess the internal consistency, calculation accuracy and geometry validity of the spatial analysis.

| Validation criterion | Result | Status |
|---|---|---|
| Feature count consistency | 1,457 input and aggregated output features | Passed |
| District completeness | All 23 districts retained | Passed |
| Area conversion accuracy | Maximum difference below 0.5 m² | Passed |
| Density calculation accuracy | Maximum difference below 0.0000005 stores/km² | Passed |
| Coordinate reference system | Consistent EPSG:31256 | Passed |
| Geometry validity | 100% of tested geometries valid | Passed |
| Essential analytical attributes | No missing values | Passed |
| District ranking | 23 unique and correctly ordered ranks | Passed |
| External area verification | Agreement with official area at one decimal place | Passed |
| Descriptive attribute completeness | Missing names and street addresses | Passed with limitations |

No numerical corrections or geometry repairs were required as a result of the validation checks.

The results support the suitability of the analysis for preliminary geographic grocery store density assessment. However, real-world dataset completeness, positional accuracy and grocery store accessibility were not independently established.

**Detailed validation procedures, calculation expressions, numerical results and documented limitations are available in the [Quality Assurance and Validation Report](VALIDATION.md).**<img width="1728" height="1117" alt="image" src="https://github.com/user-attachments/assets/ab3aa745-9a31-49c5-8de6-fcfd67762f00" />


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

The district-level choropleth map and location-based heat map reveal different spatial characteristics of Vienna's grocery store distribution.

- Neubau (07) exhibits the highest geographic grocery store density, with 27.98 stores/km², followed by Mariahilf (06) with 24.74 stores/km².
- Under the selected heat map parameters, Favoriten (10) exhibits the strongest visually apparent local concentration of mapped grocery store locations despite its comparatively low district-level density of 5.56 stores/km².
- Additional local concentrations are visible in Brigittenau, Floridsdorf and several inner-city districts.
- Peripheral districts generally exhibit more dispersed grocery store distribution patterns.

The contrast between Favoriten and Neubau illustrates how district-level averages can conceal substantial local spatial variation.

These observations demonstrate the importance of considering both the geographic scale and the spatial aggregation method when interpreting retail distribution patterns.

The heat map findings represent exploratory visual observations rather than statistically significant spatial hotspots.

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

| Deliverable | Description |
|---|---|
| [Grocery Store Density Map](Vienna_Grocery_Density_Choropleth.png) | District-level choropleth map with an integrated horizontal density bar chart. |
| [Grocery Store Concentration Heat Map](Vienna_Grocery_Stores_Heatmap.png) | Visualization of relative local grocery store concentrations. |
| [Preliminary Distribution Map](Vienna_Grocery_Stores_preliminary.png) | Initial visualization of the spatial distribution of grocery store locations. |
| [Project Documentation](README.md) | Research question, data sources, reproducible methodology, analytical findings and interpretation. |
| [Quality Assurance and Validation Report](VALIDATION.md) | Detailed verification of data quality, geometry validity, calculations and analytical results. |



## Software and Tools

- QGIS 3.44.16
- OpenStreetMap
- Overpass Turbo
- GitHub
- ChatGPT — AI-assisted workflow guidance, troubleshooting and documentation support.




## Limitations

- **Data quality and completeness:** The analysis relies on OpenStreetMap data, which may contain missing, outdated, duplicated or incorrectly classified grocery store locations. Although data cleaning and quality assurance were performed, complete real-world coverage and positional accuracy were not independently verified.

- **Store classification and weighting:** The analysis is restricted to the two OpenStreetMap classifications specified in the operational definition. All grocery store locations are weighted equally, regardless of store size, product variety, opening hours or customer capacity.

- **Representative point locations:** OpenStreetMap ways and relations were represented using the centres of their bounding boxes. These coordinates may differ from actual store entrances or building centroids, potentially affecting spatial assignments near municipal district boundaries.

- **Geographic aggregation and accessibility:** Grocery store density is calculated using the total administrative area of each municipal district. Population distribution, residential land use, pedestrian accessibility and consumer demand are not incorporated. Large non-residential areas may therefore influence district-level density values.

- **Heat map interpretation:** The heat map represents relative local store concentration rather than absolute grocery store density. Its appearance depends on the selected 750-metre smoothing radius, automatic maximum intensity and rendering configuration. Direct comparisons with differently configured heat maps may be misleading. No statistical hotspot significance testing was performed.

- **Administrative boundary effects:** Grocery stores located outside Vienna's administrative boundaries are excluded. This may influence the interpretation of grocery store distribution and accessibility near the city boundary.

### Scope of Application

The results are intended as a preliminary spatial screening tool for further retail location assessment. Low geographic grocery store density should not be interpreted as direct evidence of inadequate accessibility, unmet retail demand or the commercial viability of new grocery store locations.

Further demographic, land-use, accessibility and retail capacity analysis would be necessary to support specific location recommendations.

  

## Data Licensing

- OpenStreetMap: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- Stadt Wien: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


## Author

Dominik Schmidt

GIS Portfolio | The Next Move Challenge 2026
