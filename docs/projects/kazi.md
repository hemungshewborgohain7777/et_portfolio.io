# Land Use / Land Cover (LULC) Classification: Salzburg

An interactive supervised **Land Use / Land Cover (LULC)** classification map of **Salzburg, Austria** built in **Google Earth Engine (GEE)** using cloud-filtered **Sentinel-2 Level-2A** imagery and a **Random Forest** classifier.

---

## Interactive Map

<iframe
  src="https://ee-hypeets.projects.earthengine.app/view/salzburglulc"
  width="100%"
  height="550"
  style="border: 0; border-radius: 8px;"
  allowfullscreen>
</iframe>

[Open Fullscreen App ↗](https://ee-hypeets.projects.earthengine.app/view/salzburglulc){: target="_blank" rel="noopener" }

---

## Project Overview

* **Area of Interest (AOI):** Salzburg (`ADM2_NAME = 'Salzburg'` from `FAO/GAUL/2015/level2`)
* **Dataset:** Sentinel-2 MSI Level-2A (`2023-01-01` to `2024-01-01`, filtered to `< 1%` `CLOUDY_PIXEL_PERCENTAGE`)
* **Composite:** Median composite clipped to the Salzburg boundary, displayed alongside a False Colour Composite (`B8`, `B4`, `B3`)
* **Algorithm:** Random Forest (`ee.Classifier.smileRandomForest(100)`) trained at `10 m` spatial resolution
* **Input Bands:** `B2`, `B3`, `B4`, `B5`, `B6`, `B7` (Blue, Green, Red, Red Edge 1–3)
* **Basemap:** Satellite (`Map.setOptions('SATELLITE')`)

---

## Land Cover Classes

| Class ID | Land Cover Class | Color |
| :--- | :--- | :--- |
| `0` | Dense Vegetation | `#397f2b` |
| `1` | Waterbody | `#3c60ff` |
| `2` | Settlement | `#ff0303` |
| `3` | Grassland | `#13ff00` |
| `4` | Agriculture | `#ecff32` |

---

## Workflow Summary

1. **Boundary & Basemap Setup:** Filtered the administrative boundary for Salzburg, centered the map on the AOI, and set the default basemap to `SATELLITE`.
2. **Imagery Filtering & Compositing:** Filtered Sentinel-2 scenes from `2023-01-01` to `2024-01-01` with less than `1%` cloud cover and generated a clipped median composite.
3. **Training Data & Sampling:** Merged `15` manually digitized training features per class (`DenseVegetation`, `Waterbody`, `Settlement`, `Grassland`, `Agriculture`) and sampled spectral bands (`B2`–`B7`) at `10 m` scale.
4. **Model Training & Classification:** Trained a 100-tree `smileRandomForest` classifier and classified the composite image.
5. **Cartographic UI:** Added an in-app title (`LULC Map of Salzburg (2024)`), legend panel, approximate scale indicator (`1:30,000`), and north arrow (`▲ N`).

---

## Key Observations

* **Visual Cross-Check with FCC:** Adding the `FCC_Salzburg` (`B8`, `B4`, `B3`) layer lets visitors toggle between the false-colour composite and the classified output to inspect land-cover boundaries against the satellite basemap.
* **Spatial Pattern:** `Settlement` clusters across the central valley and built-up corridors, framed by `Grassland` and `Agriculture`, while `DenseVegetation` dominates the outer forested areas.

---

## Limitations & Next Steps

* **No Quantitative Validation Yet:** The current script classifies the full training set directly without a holdout split. Adding a **70/30 train–test split**, confusion matrix, Overall Accuracy, and Kappa coefficient would provide formal accuracy metrics.
* **Training Sample Size:** Expanding beyond `15` features per class—especially along mixed urban edges—would help reduce local misclassification.
* **Export Resolution:** The commented-out `Export.image.toDrive` block is currently set to `scale: 30` (with `fileFormat: 'GeoTIFF'`); switching it to `scale: 10` would match the Sentinel-2 sampling resolution for post-processing in QGIS.
* **Static Scale Label:** The `Scale: 1:30,000 (Approx)` UI label is fixed text and does not dynamically update when zooming in the interactive app.
