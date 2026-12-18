# Tech Vitality Index: U.S. County Explorer

**[Live demo](https://akhilavg1425.github.io/Tech-vitality-map/)**

An interactive D3 choropleth that asks where economic opportunity and digital access cluster across U.S. counties.

## Features

- Recolor the map by median income, bachelor's degree %, tech employment %, broadband access % or unemployment %
- Top-20 ranking chart that updates with the selected variable
- Hover for county details, click to pin, scroll to zoom, drag to pan
- Summary panel with national average, highest and lowest values

## Data

- U.S. Census Bureau ACS 5-Year Estimates (2022): income, education
- BLS QCEW and LAUS (2022): tech employment share, unemployment
- FCC broadband data
- County boundaries: [us-atlas](https://github.com/topojson/us-atlas) TopoJSON

Attribute values are stored in `data.js` for 60 selected counties. Other counties are drawn in gray as "no data".

## Tools

D3.js v7, TopoJSON, JavaScript, HTML/CSS.

## Run locally

Open `index.html` through any static server (`python -m http.server`). D3 and the county boundaries load from a CDN.

## Author

Akhila Vattaluri Gangireddigari, UW–Madison.
