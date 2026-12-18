# Orbit Planner

Pick an orbit for a satellite mission from plain-language requirements, then check it: 3D orbit view, the view from the satellite (with real, recent satellite imagery and radar), passes over a place, power and eclipses, downlink budget, and a Lab with precise propagation, manoeuvres, attitude, coverage grids, collision screening and orbit determination.

Open `index.html` (served over HTTPS, e.g. GitHub Pages). Everything runs in the browser; no build step.

Live at https://orbit-planner.github.io

- Earth imagery: NASA Blue Marble and Black Marble (NASA Earth Observatory); live imagery from NASA GIBS (HLS, VIIRS) and the EOX Sentinel-2 cloudless mosaic (CC BY-NC-SA 4.0).
- Sentinel-2 (10 m) and Sentinel-1 radar (10 m): ESA Copernicus, via Microsoft Planetary Computer. ALOS-2 PALSAR-2 mosaic: JAXA. NISAR and Sentinel-1 OPERA: NASA / NASA-ISRO, via NASA Earthdata.
- Aerial photos where the national survey publishes them: swisstopo, basemap.at, PDOK (Netherlands), IGN France, IGN Spain (PNOA), GSI Japan, NSW Spatial Services, USDA NAIP.
- Satellite models: NASA 3D Resources.
- SGP4: satellite.js (MIT), see LICENSE-satellite.js.md.

Also in this version: zoom and pan in the sensor close-up with a live scale bar; a swipe divider between optical and radar of the same ground; "Look at any spot" (newest free optical and radar for any latitude and longitude, the next fly-overs of the imaging satellites and the cloud forecast); "Locate now" for Sentinel-2, Landsat 8/9, Sentinel-1, NISAR, ALOS-2/4 and NOAA-20/21 (live from CelesTrak elements); today's space weather from NOAA SWPC in the Lab; and the 62 concept animations of the Concept Sprint in the Passes, Power, Lab, Compare and Learn tabs (`assets/concepts`).

- Orbital elements: CelesTrak. Space weather: NOAA SWPC. Cloud forecasts: Open-Meteo.com (CC BY 4.0).

Results are first-pass estimates for concept studies, not validated mission analysis.
