# Healthcare Accessibility Across New Jersey

**Author:** Aaron Castillo  
**Course:** Rutgers University – Command Line GIS PI

## Project Overview

This project examines the geographic distribution of hospitals throughout New Jersey and explores how hospital proximity relates to communities with higher concentrations of residents aged 55 and older.

**Research Question:** How well are hospitals geographically distributed throughout New Jersey, particularly in relation to communities with higher concentrations of residents aged 55 and older?

The analysis combines hospital locations, U.S. Census demographic estimates, and geographic boundaries to examine healthcare accessibility at the Census tract level.

## Data Sources and Preparation

### 1. Hospital Locations

**Source:** Centers for Medicare & Medicaid Services (CMS), Hospital General Information dataset.

The original CMS dataset provided hospital names and addresses. The New Jersey subset contained 78 hospitals. Geographic coordinates were obtained through Esri geocoding and incorporated into the hospital dataset.

The resulting dataset was checked for missing coordinates and duplicate facility IDs. All 78 hospitals had coordinates, and no duplicate facility IDs were identified.

### 2. Demographic Data

**Source:** U.S. Census Bureau, 2024 American Community Survey (ACS) 5-Year Estimates, Table B01001 (Sex by Age).

The analysis used Census tract-level population estimates to calculate the number and percentage of residents aged 55 and older. Estimates were also used to calculate margins of error and coefficients of variation (CV) to evaluate demographic reliability.

Tracts with CV values of 40% or higher were identified as having high sampling variability. Tracts with unavailable or zero-population estimates were handled separately.

### 3. Geographic Boundaries

**Source:** U.S. Census Bureau, 2024 TIGER/Line Shapefiles.

Census tract, county, and county subdivision boundaries were downloaded and used to support geographic analysis. The datasets were projected to a common coordinate system and joined using geographic identifiers and spatial relationships.

## Static Map 1: Population Aged 55 and Older

This choropleth map displays the percentage of each New Jersey Census tract's population aged 55 and older using 2024 ACS 5-Year Estimates.

Tracts with high coefficients of variation and unavailable demographic estimates are distinguished on the map to communicate data reliability.

![Percentage of Population Aged 55 and Older by Census Tract](NJ_Age55_Demographic_Map.png)

## Static Map 2: Hospital Locations and Geographic Coverage

This map displays the locations of 78 New Jersey hospitals and their five-mile geographic buffer zones.

Census tracts are classified based on whether their geographic centroid falls within five miles of at least one hospital.

![Hospital Locations and Five-Mile Geographic Coverage](NJ_Hospital_Accessibility_Map.png)

## Interactive Map: Healthcare Accessibility Across New Jersey

The interactive map combines hospital locations, five-mile buffers, Census tract boundaries, demographic estimates, and hospital coverage classifications.

Users can:
- Hover over Census tracts to view municipality, county, demographic, and coverage information.
- Click Census tracts to view additional demographic details.
- Click hospital markers to view facility information.
- Toggle hospital buffer zones and other map layers.

<iframe src="NJ_Healthcare_Accessibility_Interactive_Map.html" width="100%" height="750" style="border: 1px solid #ccc; border-radius: 6px;"></iframe>

## Methodology and Key Findings

Hospital buffers were created using a five-mile radius around each hospital. Census tract centroids were then used to classify geographic coverage through a spatial join.

The analysis identified:
- 1,711 Census tracts within five miles of a hospital.
- 470 Census tracts outside five miles of a hospital.
- A higher average percentage of residents aged 55 and older in tracts outside the five-mile coverage areas (36.30%) compared with tracts within coverage areas (30.18%).

These findings indicate a geographic association between hospital proximity and the distribution of older residents. They do not establish causation.

**Important Limitation:** Five-mile buffers represent straight-line geographic proximity, not actual driving distance or travel time. Road networks, traffic, and geographic barriers may affect real-world access. Additionally, a tract centroid is an approximation of the location of the tract and does not establish that every resident within it is within five miles of a hospital.

## Conclusion

This project demonstrates how GIS, Census demographic data, and spatial analysis can be combined to examine healthcare accessibility across New Jersey. The results provide a geographic overview of hospital proximity and highlight areas that may warrant further investigation using population-weighted and network-based accessibility methods.
