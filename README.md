# Orbit Planner

Pick an orbit for a satellite mission from plain-language requirements, then check it: 3D orbit view, the view from the satellite (with real 2026 NASA imagery), passes over a place, power and eclipses, downlink budget, and a Lab with precise propagation, manoeuvres, attitude, coverage grids, collision screening and orbit determination.

Open `index.html` (served over HTTPS, e.g. GitHub Pages). Everything runs in the browser; no build step.

- Earth imagery: NASA Blue Marble and Black Marble (NASA Earth Observatory); live imagery from NASA GIBS (HLS, VIIRS).
- Satellite models: NASA 3D Resources.
- SGP4: satellite.js (MIT), see LICENSE-satellite.js.md.

Results are first-pass estimates for concept studies, not validated mission analysis.
