# Land Use / Land Cover (LULC) Classification: Salzburg

An interactive supervised **Land Use / Land Cover (LULC)** classification map of **Salzburg, Austria** built in **Google Earth Engine (GEE)** using cloud-filtered **Sentinel-2 Level-2A** imagery and a **Random Forest** classifier.

---

## Interactive Map

<iframe
  src="YOUR_SALZBURG_APP_URL"
  width="100%"
  height="550"
  style="border: 0; border-radius: 8px;"
  loading="lazy"
  allowfullscreen>
</iframe>

[Open Fullscreen App ↗](YOUR_SALZBURG_APP_URL){: target="_blank" rel="noopener" }

---

## Project Overview

* **Area of Interest (AOI):** Salzburg (`ADM2_NAME = 'Salzburg'` from `FAO/GAUL/2015/level2`)
* **Dataset:** Sentinel-2 MSI Level-2A (`2023-01-01` to `2024-01-01`, filtered to `< 1%` `CLOUDY_PIXEL_PERCENTAGE`)
* **Composite:** Median composite clipped to the Salzburg boundary (also displayed as a False Colour Composite using bands `B8`, `B4`, `B3`)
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
3. **Training Data & Sampling:** Merged manually digitized training geometries (`DenseVegetation`, `Waterbody`, `Settlement`, `Grassland`, `Agriculture`) and sampled spectral bands (`B2`–`B7`) at `10 m` scale.
4. **Model Training & Classification:** Trained a 100-tree `smileRandomForest` classifier and applied it across the composite image.
5. **Cartographic UI:** Added an in-app title, legend panel, approximate scale indicator, and north arrow for standalone viewing.
