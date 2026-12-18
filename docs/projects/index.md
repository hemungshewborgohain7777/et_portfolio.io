---
hide:
  - toc
  - navigation
---
<!--
CHECKLIST FOR THIS PAGE:
- [ ] Replace the two placeholder cards (marked [YOUR PROJECT ...]) with your real projects
- [ ] For each project: add a thumbnail image to docs/assets/images/ and update the path below
- [ ] For each project: create a project page by copying sample-project.md
- [ ] For each project: add a nav entry in mkdocs.yml (see the comments there)
- [ ] Delete placeholder cards you don't need yet
-->

# Projects

A selection of my geospatial projects. Click any card to see the full write-up.

<div class="grid" markdown>

<div class="project-card" markdown>
![](../assets/images/Salzburg.png)

**[Cloud-Native Sentinel-2 Workflow: Salzburg](Cloud_Native_Sentinel2_Salzburg.ipynb)**

A cloud-native Earth observation pipeline for Salzburg, Austria. Sentinel-2 scenes were found through a STAC API, loaded lazily into an Xarray data cube, stored as Zarr, and used to derive a false-colour composite and NDVI vegetation map.

`STAC` `Xarray` `Zarr` `Sentinel-2` `NDVI` `Python`

[View Project →](Cloud_Native_Sentinel2_Salzburg.ipynb){ .md-button }
</div>

<div class="project-card" markdown>
![](../assets/images/world.png)

**[World Population Mapping](World_Population_Mapping.ipynb)**

Mapped 2024 country-level population and population density worldwide by joining World Bank population data to world country boundaries. The density map on a logarithmic scale shows that Malta and Bangladesh are the most densely populated countries.

`jupyter` `geopandas` `pandas` `matplotlib` `request`

[View Project →](World_Population_Mapping.ipynb){ .md-button }
</div>

<div class="project-card" markdown>
![](../assets/images/kazirangaflood.png)

**[Flood Susceptibility Mapping of Kaziranga National Park](Flood-Susceptibility.md)**

A GIS-based Weighted Overlay Analysis of flood susceptibility in Kaziranga National Park, Assam. Six terrain, hydrological, climatic and land cover layers from 2017 were combined into a single index and classified into four susceptibility zones.

`Weighted Overlay` `ArcMap` `Google Earth Engine` `Flood Mapping`

[View Project →](Flood-Susceptibility.md){ .md-button }
</div>


<div class="project-card" markdown>
![](../assets/images/lidar2.png)

**[Point-Cloud Classification](point_cloud.md)**

Classified an aerial LiDAR point cloud of a power-line corridor into ground, vegetation, towers, wires and buildings using MicroStation and TerraScan, then generated a DEM and 2 m / 10 m contours from the ground points in TerraModel.

`TerraModel` `TerraScan` `Microstation` `PointCloud` `DEM` `Contour`

[View Project →](point_cloud.md){ .md-button }
</div>


<div class="project-card" markdown>
![](../assets/images/lulc_salz.png)

**[LULC Classification: Salzburg (2024)](kazi.md)**

Performed a supervised Land Use / Land Cover (LULC) classification of Salzburg, Austria using cloud-filtered Sentinel-2 Level-2A imagery (2023–2024) and a 100-tree Random Forest classifier in Google Earth Engine, mapping dense vegetation, waterbody, settlement, grassland, and agriculture with an interactive satellite-basemap web app.

`Google Earth Engine` `Sentinel-2` `Random Forest` `LULC` `Remote Sensing` `JavaScript`

[View Project →](kazi.md){ .md-button }
</div>


<div class="project-card" markdown>
![](../assets/images/drone.png)

**[Drone Processing](Drone-Processing.md)**

Processed drone imagery from Assam, Switzerland, and Karnataka in Pix4D into elevation models and orthomosaics, then draped them in ArcScene for 3D terrain visualisation.

`Pix4D` `Digital Surface Model` `3D Visualisation`

[View Project →](Drone-Processing.md){ .md-button }
</div>

</div>


<!-- mkdocs serve --livereload -->