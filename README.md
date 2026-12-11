# Grocery Store Density and Spatial Distribution in Vienna, Austria

**Project status: Completed | December 2026**

## Project Overview

This GIS portfolio project investigates the geographic distribution and density of grocery stores across Vienna, Austria, using QGIS 3.44.16.

The project is part of the Next Move Challenge and demonstrates practical GIS Analyst skills.


## Research Question

Which districts in Vienna have the lowest grocery store density per square kilometre, and should therefore be prioritized for further retail location assessment?

**Target audience:** Urban planners.


## Preliminary Map

![Preliminary grocery store distribution map of Vienna](Vienna_Grocery_Stores_preliminary.png)

*Figure 1: Preliminary spatial distribution of grocery store features across Vienna's 23 municipal districts.*

Map data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0; Stadt Wien, [Bezirksgrenzen Wien](https://www.data.gv.at/datasets/2ee6b8bf-6292-413c-bb8b-bd22dbb2ad4b), CC BY 4.0. Data extracted, transformed and visualized in QGIS.


## Grocery Store Density Map

![Grocery Store Density in Vienna, Austria](Vienna_Grocery_Density_Choropleth.png)

*Figure 2: Geographic density of supermarkets and convenience stores across Vienna's 23 municipal districts, based on 1,457 mapped store locations. December 2026.*


## Grocery Store Concentration Heat Map

![Grocery Store Concentration in Vienna, Austria](Vienna_Grocery_Stores_Heatmap.png)

*Figure 3: Relative spatial concentration of supermarkets and convenience stores across Vienna's 23 municipal districts, based on 1,457 mapped store locations and a 750 m smoothing radius. December 2026.*

The heat map complements the district-level choropleth map by revealing local concentrations of grocery stores independently of administrative district averages.

The visualization highlights local clustering patterns that may not be apparent when comparing grocery store density at the district level.

Map data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0; Stadt Wien – Bezirksgrenzen Wien, CC BY 4.0.

Basemap: [OpenFreeMap Liberty](https://openfreemap.org/), © [OpenMapTiles](https://openmaptiles.org/), © OpenStreetMap contributors.


## Data Sources

| Dataset | Source | Features | Licence |
|---|---|---:|---|
| Grocery store locations | OpenStreetMap via Overpass Turbo | 1,459 | ODbL 1.0 |
| District boundaries | Stadt Wien | 23 | CC BY 4.0 |

- Grocery store data: December 9, 2026
- District feature timestamp: November 26, 2026
- [OpenStreetMap](https://www.openstreetmap.org/)
- [Overpass Turbo](https://overpass-turbo.eu/)
- [Vienna district boundaries](https://www.data.gv.at/datasets/2ee6b8bf-6292-413c-bb8b-bd22dbb2ad4b)


## Methodology

The primary analytical method is ranking municipal districts by grocery store density per square kilometre using point-in-polygon analysis in QGIS 3.44.16.

### 1. Data Acquisition

- Extracted supermarket and convenience store locations from OpenStreetMap using Overpass Turbo.
- Selected features classified as `shop=supermarket` or `shop=convenience`.
- Obtained official municipal district boundaries from the City of Vienna's open government data portal.
- Imported both datasets into QGIS.

### 2. Data Preparation and Quality Control

- Inspected attribute tables and spatial distribution.
- Harmonized the coordinate reference systems using EPSG:31256 (MGI / Austria GK East).
- Performed geometry validity checks.
- Investigated potential duplicate records using geometry, store names and address attributes.
- Manually verified potential duplicates through spatial comparison, distance measurements and local knowledge.
- Removed two confirmed duplicate records.
- Reduced the original dataset from 1,459 to 1,457 grocery store features.
- Exported the cleaned point dataset as a GeoPackage.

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

- Ranked all 23 districts by grocery store density in ascending order.
- Assigned rank 1 to the district with the lowest density and rank 23 to the district with the highest density.
- Stored the calculated ranking in the `density_rank` attribute.
- Exported the analytical polygon dataset as a GeoPackage.

### 6. Cartographic Visualization

- Created a choropleth map using grocery stores per square kilometre.
- Applied Natural Breaks (Jenks) classification with five classes.
- Used a sequential blue colour scheme to represent density.
- Labelled districts using their official municipal district numbers.
- Created a custom horizontal bar chart using HTML and CSS within the QGIS print layout.
- Integrated district names, proportional density bars and numerical density values.
- Added a legend, scale bar, geographic north indicator, methodology and source attribution.
- Exported and visually validated the final map.

### 7. Location-Based Heat Map Visualization

- Used the cleaned dataset of 1,457 grocery store locations.
- Applied the QGIS Heatmap renderer to visualize local spatial concentrations.
- Configured a smoothing radius of 750 metres using map units.
- Applied equal weighting to all grocery store locations.
- Created a custom Viridis-inspired continuous colour gradient.
- Used OpenFreeMap Liberty as a simplified geographic background.
- Reduced basemap opacity and disabled distracting basemap labels.
- Added municipal district boundaries and official district identifiers.
- Created a continuous legend representing low to high relative store concentration.
- Designed and exported an A4 landscape map layout.

The heat map serves as a complementary visualization to the district-level density analysis, revealing local clustering patterns independently of administrative district averages.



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

### Recommendation for Urban Planners

Based on geographic grocery store density, Hietzing, Donaustadt, Penzing, Döbling and Liesing are initial candidates for further retail location assessment.

However, low geographic density alone does not establish inadequate grocery store accessibility or unmet retail demand.

Further assessment should incorporate population distribution, residential land use, walking accessibility and existing retail capacity before recommending specific locations for new grocery stores.

### Conclusion

The project demonstrates how open geospatial data, spatial analysis and cartographic visualization can support preliminary urban retail planning and evidence-based decision-making.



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
- ChatGPT for workflow guidance


## GIS Skills Demonstrated

1. Create, edit and maintain geospatial data.
2. Perform spatial analysis.
3. Produce maps and geographic visualizations.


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
