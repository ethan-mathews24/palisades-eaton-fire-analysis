# Geospatial & Environmental (In)Justice Analysis of the Eaton and Palisades Fires (2025)



<p align="center">
  <img src="https://images.foxweather.com/static.foxweather.com/www.foxweather.com/content/uploads/2025/01/668/376/8fce55a2-gettyimages-2192872847-scaled.jpg?ve=1&tl=1" alt="Aerial view of the Palisades Fire burning above Los Angeles" width="600">
  <br>
  <em>Aerial view from a Los Angeles firefighter above the Palisades Fire.</em>
  <br>
  <a href="https://www.foxweather.com/extreme-weather/los-angeles-fire-department-palisades-eaton-california-wildfires">Image source: FOX Weather</a>
</p>



## Purpose of this Repository
This repository explores how satellite imagery can be used to visualize the impacts of the January 2025 Eaton and Palisades Fires in Los Angeles County. Using Landsat 8 surface reflectance data and fire perimeter data, it creates true color and false color images and maps the burn scars alongside the official fire boundaries. It also examines the socio-economic characterstics of the communities that were affected by the fires.

As stated, the analysis has two parts:

- **False Color Analysis:** True and false color image visualization of the fire scars and perimeters using Landsat 8 satellite imagery data. 

- **Environmental Justice Analysis:** Examining the socioedemographic characteristics of fire-affected communities using the CDC/ATSDR Environmental Justice Index.



## Highlights of the Analysis

### **False Color Analysis**

- Exploring and wrangling raster data stored in a .nc file using `xarray` and `rioxarray` 
- Restoring missing information in a geospatial dataset
- Reprojecting vector data to match the raster's CRS 
- Handling outliers and missing values that restrict plotting
- Creating true color and false color images


### **Environmental Justice Analysis**

- Spatially joining datasets to find census tracts intersecting the fire perimeters using gpd.sjoin()
- Geometric clipping with gpd.clip() to isolate census tracts within the fire perimeters
- Creating maps to visualize socioeconomic disparities across both fire areas
- Analyzing environmental justice metrics to understand communities affected by the fires

**Note**:This project was completed for EDS 220: Working with Environmental Datasets at the Bren School of Environmental Science & Management, UC Santa Barbara.



## File Structure 
```
palisades-eaton-fire-analysis
├── images
|   ├── eji_map.png
│   └── false.png
├── LICENSE
├── notebooks
│   ├── ej_analysis.ipynb
│   └── false-color-analysis.ipynb
└── README.md
```

## Repository Contents

  - The `images` folder contains images that were used for the README and the results section.
  - The `notebooks` folder contains two notebooks used for this project: `ej_analysis.ipynb` and `false-color-analysis.ipynb`. Each notebook is titled according to the analysis it was used for. 



## Package Dependencies

- `pandas` - Data manipulation
- `geopandas` - Vector geospatial data handling
- `matplotlib` - Data visualization and plotting
- `numpy` - Numerical operations
- `xarray` - Multi-dimensional array handling
- `rioxarray` -  Geospatial raster data.
- `contextily` - Basemaps



## Results

![](images/false.png)

> The map shows a false color image of the Los Angeles area captured by Landsat 8 on February 23, 2025, overlaid with the perimeters of the Palisades Fire (orange) and Eaton Fire (red)


![](images/eji-map.png)

> The maps above compare the minority population percentile rank of census tracts within each fire perimeter. This percentile rank shows how each tract compares to all other census tracts in the United States, not the percentage of residents who belong to a minority group



## Data Information/Access

**Fire Perimeter Data**
The data was retrieved from the [County of Los Angeles Enterprise GIS](https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about), which was pulled from CAL FIRE's Historical Fire Perimeter Dataset. It was downloaded as two separate shapefiles, one for each fire.


**Landsat 8 Data**
The data was retrieved from the [Microsoft Planetary Computer data catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) and clipped to an area surrounding the fire perimeters. This data should be used for visualization and educational purposes only, and was downloaded from the course's shared Google Drive.

Neither dataset is included in the GitHub repository. They can be accessed through the EDS 220 course shared Google Drive.


**Environmental Justice Index (EJI) Data**
The data was retrieved from the [Environmental Justice Index](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html) (EJI) tool produced by the Centers for Disease Control and Prevention (CDC) and the Agency for Toxic Substances and Disease Registry (ATSDR). The analysis uses 2024 data specific to California. It measures the cumulative impacts of environmental burden on human health and health equity.

This dataset is not included in the GitHub repository and can be accessed [here](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html).


## Authors and Contributors 

- Author: [Ethan Mathews](https://github.com/ethan-mathews24)
- Contributor: [Carmen Galaz García](https://github.com/carmengg)



## References

Centers for Disease Control and Prevention, Agency for Toxic Substances and Disease Registry. (2024, December 2). **EJI data download.** https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html

Los Angeles County. (2025). Palisades and Eaton dissolved fire perimeters (2025) [GIS dataset]. **Los Angeles County Enterprise GIS.** https://egis-lacounty.hub.arcgis.com/datasets/lacounty::palisades-and-eaton-dissolved-fire-perimeters-2025

Microsoft. (n.d.). Landsat Collection 2 Level-2. **Microsoft Planetary Computer.** https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

Galaz García, C. (2025). EDS 220: Working with Environmental Datasets [Course website]. **Master of Environmental Data Science, Bren School of Environmental Science & Management, University of California, Santa Barbara**.** https://meds-eds-220.github.io/MEDS-eds-220-course/
