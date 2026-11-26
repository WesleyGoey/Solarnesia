<div align="center">

# ☀️ Solarnesia

**A GIS analysis of where Indonesia should build solar power plants (PLTS), and how many districts those plants could reach.**

![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54)
![Jupyter](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=flat&logo=jupyter&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=flat&logo=geopandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=flat&logo=scikit-learn&logoColor=white)
![Folium](https://img.shields.io/badge/Folium-77B829?style=flat&logo=leaflet&logoColor=white)

</div>

> Computer Graphics project (AFL 2, IMT01303501) at **Universitas Ciputra Surabaya** · Odd semester 2026/2027 · Team of 3

## Overview

Indonesia has strong solar potential, but many districts are still far from the electricity grid. Solarnesia combines solar potential data from the Global Solar Atlas, administrative boundaries, and the locations of all 7,217 districts (kecamatan) from BPS to answer two questions: which locations suit a solar plant best, and which districts would be within reach of one.

## Key Results

| Metric | Result |
| --- | --- |
| Solar data points on land | 3,802 of 4,962 (1,160 ocean points removed) |
| Candidate plant sites | 513 |
| Solar hubs after clustering | 480 (31 of them combine several sites) |
| Districts within 25 km of a hub | **2,806 of 7,217 (38.9%)** |
| Districts outside the 25 km reach | **4,411 (61.1%)**, candidates for off-grid microgrids |

## Analysis Pipeline

1. **Load data**: 4,962 solar points with PV output (PVOUT) and temperature, 34 province and 519 regency boundaries, and 7,217 district points.
2. **Land masking**: a spatial join with regency boundaries removes points in the sea.
3. **Site selection**: keep points with PVOUT ≥ 1,430 kWh/kWp (the 75th percentile) and average temperature ≤ 27.5 °C.
4. **Hotspot clustering**: DBSCAN with a 5 km radius (in EPSG:3857) merges nearby sites into one hub, so the same area does not get two substations.
5. **Service buffer**: a 25 km radius around each hub, based on PLN's 20 kV medium-voltage distribution lines, with a latitude correction for Mercator distortion.
6. **Reach analysis**: a spatial join counts which districts fall inside a buffer.
7. **Interactive map**: every layer is drawn on one Folium map.

## Interactive Map

The notebook renders a Leaflet map (via Folium) with switchable layers:

- Province choropleth of average solar potential
- 513 candidate sites and the 5 km hub footprints, with a popup for each hub
- 25 km distribution corridors
- Reached and off-grid districts as clustered markers
- Street, satellite, and OpenStreetMap basemaps, plus minimap, fullscreen, and distance measuring tools

## Tech Stack

| | |
| --- | --- |
| Language | Python, Jupyter Notebook |
| Geospatial | GeoPandas, Shapely, mapclassify |
| Clustering | scikit-learn (DBSCAN) |
| Data | pandas, NumPy |
| Visualization | Folium (Leaflet), Matplotlib |

## Getting Started

```bash
git clone https://github.com/WesleyGoey/Solarnesia.git
cd Solarnesia
pip install -r requirements.txt notebook
jupyter notebook solarnesia_afl2.ipynb
```

Run all cells. The map appears in the notebook and is also saved to `outputs/solarnesia_interactive_map.html`.

`solarnesia_afl2 comment.ipynb` contains the same analysis with line-by-line explanations (in Bahasa Indonesia).

## Data

| File | Contents |
| --- | --- |
| `data/indonesia_solar_data.csv` | Solar grid points with PVOUT and temperature (Global Solar Atlas) |
| `data/indonesia_provinces.geojson` | Province boundaries |
| `data/indonesia_kabupaten.geojson` | Regency and city boundaries |
| `data/indonesia_kecamatan.csv` | District locations (BPS) |

## Team

| Member | Contributions |
| --- | --- |
| Wesley Goeinawan ([@WesleyGoey](https://github.com/WesleyGoey)) | Project setup and datasets, analysis notebook, README |
| Stevanus Ivan Santoso ([@Gee123a](https://github.com/Gee123a)) | Clustering and 25 km reach analysis, Folium map and basemaps, annotated notebook |
| Nicholas Gerwin Mawardji ([@nikiwoi](https://github.com/nikiwoi)) | Notebook updates |
