Task 4: Geospatial Data Analysis
Project overview
This beginner project demonstrates how spatial thinking can help a fictional retail business identify areas for possible expansion. It follows the supplied tutorial's concepts: vector and raster data, spatial relationships, spatial joins, and common GIS tools.
Workbook contents
Project Overview: question, methods and limitations.
Demand Zones: sample customer activity and sales by demand-zone point.
Existing Stores: sample locations of current stores.
Spatial Analysis: distance to nearest store, nearby-store count and coverage gap.
Expansion Ranking: illustrative priority score and ranked zones.
Findings & Actions: interpretation and next steps.
GIS Concepts: vector, raster, spatial joins and tools from the tutorial.
Schematic Map: scatter plot showing demand-zone and existing-store points.
Data transparency
No downloadable dataset was supplied with the tutorial. This workbook uses synthetic sample data for educational practice. Coordinates are fictional X/Y grid units, not latitude/longitude. The map is schematic and does not represent real towns, roads, boundaries or store locations.
Method
Represent demand zones and existing stores as vector points.
Calculate straight-line Euclidean distance from each demand-zone point to its nearest store.
Count stores within a 3.5-unit radius.
Flag potential coverage gaps by comparing demand level and distance to stores.
Create an illustrative priority score using customer visits (60%) and nearest-store distance (40%).
Important limitations
The scores are a learning demonstration, not real-world recommendations. A real site-selection study needs verified coordinates, real sales/customer data, road-network travel times, competitor locations, demographics, rental costs and field validation. This workbook does not process raster imagery, LiDAR, NetCDF/HDF, GeoTIFF, GeoParquet or run QGIS/PostGIS/GeoPandas; those are explained as concepts from the tutorial.
How to use
Open Geospatial_Data_Analysis_Task4.xlsx, review the overview, inspect input data and analysis sheets, then view the ranking and schematic map. Upload this workbook and README to one public GitHub repository.
