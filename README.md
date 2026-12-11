# Air_Quality_Index_Analysis
Multi-pollutant air quality analysis (PM, CO, NO2, SO2) across 10 Indian cities (2015–2023) using Python, pandas, seaborn, geopandas, and folium to generate 2×2 yearly trend charts and India spatial maps/heatmaps.
# Multi-Pollutant Air Quality Analysis Across 10 Indian Cities (2015–2023)

A Python data science and spatial visualization project analyzing long-term trends and geographic intensity for **PM**, **CO**, **NO2**, and **SO2** across 10 Indian cities from 2015 to 2023, built for clean static chart exports and reproducible workflows without external tile/API dependencies.

## Project Overview

Urban air quality in India reflects a mix of vehicular traffic, industrial activity, power generation, and fuel combustion. This project processes raw station-level monitoring CSV files, standardizes pollutant columns and timestamps, aggregates multi-year metrics, and generates publication-ready visual assets suitable for a portfolio or engineering showcase.

### Relevance to Mechanical Engineering
Combustion chemistry, thermal power, IC engines, and industrial exhaust all link mechanical systems directly to emissions such as $\text{CO}$, $\text{NO}_2$, $\text{SO}_2$, and particulate matter. Combining domain intuition with Python data wrangling and spatial visualization builds strong analytical foundations for energy, emissions, and sustainability-focused engineering work.

## Tech Stack

* **Data Processing:** `pandas`, `numpy`
* **Statistical & Time-Series Plots:** `matplotlib`, `seaborn`
* **Spatial & Boundary Mapping:** `geopandas`, `folium` (`tiles=None` + GeoJSON state boundaries)
* **Export Format:** High-resolution (`300` DPI) `.png` figures via `plt.savefig(..., bbox_inches="tight")`

## Pollutants & Units

| Pollutant | Typical Unit | Primary Sources / Context |
| :--- | :--- | :--- |
| **PM** | $\mu\text{g/m}^3$ | Particulate matter from combustion, dust, and secondary aerosols |
| **CO** | $\text{mg/m}^3$ | Incomplete fuel combustion (transport and local burning) |
| **NO2** | $\mu\text{g/m}^3$ | High-temperature combustion (vehicles, power plants, industry) |
| **SO2** | $\mu\text{g/m}^3$ | Sulfur-containing fuel/coal combustion and industrial processes |

## What Was Built & Analyzed

1. **Batch Station Ingestion & Data Cleaning**
   * Reads station CSV files from a ZIP archive while skipping macOS resource files (`._*`).
   * Dynamically detects date and pollutant columns (`PM`, `CO`, `NO2`, `SO2`).
   * Parses timestamps (with `dayfirst=True` fallback when needed), coerces numeric readings safely, handles missing values (`NaN`), and filters data to **2015–2023**.
2. **2×2 Yearly Multi-Pollutant Line Charts**
   * Compares annual city-level means across four side-by-two panels with tuned figure sizing, legend placement, and `300` DPI PNG export.
3. **Static Multi-Panel Spatial Map of India**
   * Overlays city mean concentrations on Indian state polygons using `geopandas` and `matplotlib` scatter markers/colorbars.
4. **India `SO2` Heatmap (`folium`)**
   * Renders state boundaries from GeoJSON with `tiles=None` and plots normalized `SO2` intensity across cities alongside station markers.

     <img width="2994" height="2045" alt="airquality project" src="https://github.com/user-attachments/assets/aed4ce9c-4bf9-428c-b992-a2dd167286fc" />
     <img width="1028" height="590" alt="air1" src="https://github.com/user-attachments/assets/d6160f2c-578d-491d-993b-24ed9d4f8e5b" />
     <img width="1010" height="590" alt="air3" src="https://github.com/user-attachments/assets/5eab8208-b9bb-4599-b7b1-03293357d616" />
     <img width="1769" height="641" alt="air2" src="https://github.com/user-attachments/assets/5687f98e-2821-4c84-9424-ca8d90cd5492" />

     




## Repository Structure (Example)

```text
├── notebooks_or_scripts/   # Data ingestion, cleaning, line plots, and spatial maps
├── outputs/                # Exported 300-DPI PNG charts for LinkedIn / portfolio
└── README.md
