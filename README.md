# Grocery Store Density and Spatial Distribution in Vienna, Austria

**Project status: Work in progress**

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

The primary analytical method is ranking districts by grocery store density per square kilometre.

Planned workflow:

1. Inspect and clean geospatial datasets.
2. Verify coordinate reference systems and geometry.
3. Count grocery stores within each district.
4. Calculate grocery store density per square kilometre.
5. Rank districts from lowest to highest density.
6. Create and validate geographic visualizations.

## Planned Deliverables

- [x] Data acquisition
- [x] Data import into QGIS
- [x] Preliminary grocery store distribution map
- [ ] Data quality checks
- [ ] Spatial analysis
- [ ] District density ranking
- [ ] Choropleth map
- [ ] Location-based heat map
- [ ] Final results and interpretation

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

The initial dataset contains 1,459 grocery store features, which have not yet been checked for duplicates or completeness.

Grocery store density does not directly measure food accessibility, population demand or walking distances.

The project identifies districts for further retail location assessment rather than definitive locations for new grocery stores.

## Data Licensing

- OpenStreetMap: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- Stadt Wien: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Author

Dominik Schmidt

GIS Portfolio | The Next Move Challenge 2026
