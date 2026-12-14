# Labour's Share of GDP (2024) – Interactive Web Map

An interactive choropleth web map of **labour's share of GDP** by country, built with **Leaflet.js** for the Advanced Cartography course.

**🌍 Live map: <https://bilalahmad533.github.io/Advance-cartography/>**

![Map preview](assets/preview.png)

## Features

- **Choropleth map** in four classes (30–40 %, 40–50 %, 50–60 %, 60–70 %) plus a class for countries without reported data
- **Hover and click**: country label, info panel with the value and a progress bar, popup and zoom to the country
- **Country search** with autocomplete
- **Five basemaps**: OpenStreetMap, Carto Light, Carto Dark, Esri World Imagery, Esri Light Gray
- **Fill-opacity slider** and **light/dark theme**
- Keyboard shortcut: `Esc` clears the selection
- Responsive layout for desktop and mobile

## Data

| | |
|---|---|
| Indicator | Labour share of GDP (UN SDG indicator 10.4.1), field `SL_EMP_G20` |
| Coverage | 245 countries and territories |
| Format | GeoJSON, WGS 84 (`data/labour_share_gdp_2024.geojson`) |
| Processing | joined, clipped and exported in QGIS |

A value of 0 is shown as unreported data.

## Run locally

The map loads its GeoJSON with `fetch`, so open it through a local web server rather than by double-clicking the file:

```bash
git clone https://github.com/BilalAhmad533/Advance-cartography.git
cd Advance-cartography
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Project structure

```
Advance-cartography/
├── index.html    web map: layout, styling and Leaflet logic
├── data/         labour_share_gdp_2024.geojson
├── assets/       logo and preview image
└── archive/      earlier Leaflet basics course exercise (not used by the map)
```

## Tech stack

`Leaflet 1.9.4` · `JavaScript` · `HTML/CSS` · `QGIS` · `GeoJSON`

## Author

**Bilal Ahmad** – Geoinformatics student
