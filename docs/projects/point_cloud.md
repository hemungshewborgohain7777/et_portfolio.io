---
title: "Point Cloud Classification"
cover: docs/assets/images/project1-cover.png
tags: [LiDAR, Point Cloud Classification, MicroStation, TerraScan, TerraModel, DEM, Contours]
---

# Point Cloud Classification

![Project cover](../assets/images/lidar3.png)

## Overview

This project classifies an aerial LiDAR point cloud covering a power-line corridor. The goal was to separate the points into meaningful classes (ground, vegetation, towers, wires and buildings), remove unnecessary points, and use the classified ground points to generate a DEM and contours.

**Tools:** Bentley MicroStation, TerraScan, TerraModel

## What is LiDAR?

LiDAR (Light Detection and Ranging) measures distances with laser pulses. The result is a dense 3D point cloud of the terrain and the objects on it.

## Setup

1. Open MicroStation and set up the panel, using **View 1** and **View 2**.
2. Change the seed file to **3D** for proper visualisation.
3. Install **TerraScan** and **TerraModel**: go to *Utilities → MDL Application*, search for each tool by name and click **Load**.

- **TerraScan** is used for reading points and point classification.
- **TerraModel** is used for building models (DEM, DSM, DTM and contours) from point clouds.

## Step 1: Load the Point Cloud and Set the Display

Go to *File → Read Points* and select the LiDAR files for the area of interest. Then go to *View (TerraScan) → Display mode* and set:

- **View 1:** Color by **Elevation**
- **View 3:** Color by **Class**

![Display by elevation vs. class](../assets/images/lidar1.png)
![Display by elevation vs. class (After Classification)](../assets/images/lidar2.png)


## Step 2: Reset Existing Classes

The file may already be classified, so go to *Classify → Routine → By class* and move points **from any class to Class 1 (Default)**. This makes every point unclassed and the classification starts from scratch.

## Step 3: Classify the Points

- **View Laser** moves parts of the top view into the front view (set *Apply to: View 3* first).
- **Model tool** classifies points below or above a level, inside drawn boxes, or as single points.
- **Define class** creates a class for each feature.

**Ground:** *Classify → Routine → Ground* classifies the whole ground surface in one run. Towers, wires and buildings are then classified one by one with the tools above.

### Vegetation

Vegetation is extensive and continuous, so I used a macro (*Tools → Macro → Classify by height from ground*) instead of manual selection:

| Class | Height above ground |
|---|---|
| Low vegetation | 0–1 m |
| Medium vegetation | 1–2 m |
| High vegetation | 2–100 m |

Set the **Ground class** to the ground class you created, **From class** to 1 – Default, and **To class** to the matching vegetation class. Then go to *Run → Run on loaded points → OK*.

## Step 4: Quality Check

Before building models, check that the points are classified correctly. Draw lines over the point cloud in the top view with **Place Smart Line**, then run **Travel Path** from *View Laser* on each line and watch the result in View 3. Correct any errors you find.

## Results

![3D visualisation by class](../assets/images/lidar3.png)

The power-line towers and wires are separated cleanly from the ground and vegetation:

![Tower with wire](../assets/images/lidar4.png)

## DEM and Contours (TerraModel)

1. Go to *Model → Create editable layer* and select **Ground** as the model class.
2. Name the surface (here, "DEM") in the *Surface Settings* dialogue box.
3. Use **Display Shaded Surface** (6th option) to generate the DEM.

### Challenge: Low-Point Errors

The ground points were generated with the *Routine* method, which left errors in the DEM. They show up as sudden drops from a high elevation to a very low one. These usually come from **low points in the point cloud** rather than real features in the area of interest. I checked them in the **front view** and corrected them.

![Corrected DEM](../assets/images/lidar5.png)

### Contours

Use **Display Contours** (1st option), untick **Minor contours**, and set **Basic contours** to **2 m** and **Major contours** to **10 m**.

![Final DEM and contours](../assets/images/lidar6.png)

## Key Takeaways

- Classified a LiDAR power-line corridor into ground, vegetation (three height classes), towers, wires and buildings.
- Used a macro for vegetation instead of manual selection.
- Validated the classification with travel-path checks in the front view.
- Fixed low-point errors that distorted the DEM.
- Produced a DEM and contours (2 m basic, 10 m major) from the classified ground points.