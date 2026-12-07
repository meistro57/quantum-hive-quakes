# 🌍 Quantum Hive Quakes

**The Earth as a hive. Every earthquake a pulse through the planet.**

[![Launch the globe](https://img.shields.io/badge/Launch-Live%20Globe-f2a93b?style=for-the-badge)](https://meistro57.github.io/quantum-hive-quakes/)
[![Report an issue](https://img.shields.io/badge/GitHub-Issues-9b7bea?style=for-the-badge)](https://github.com/meistro57/quantum-hive-quakes/issues)

## [Explore the live globe →](https://meistro57.github.io/quantum-hive-quakes/)

Quantum Hive Quakes is an interactive, browser-based earthquake explorer from **Quantum Minds United**. It turns publicly reported earthquake events from the United States Geological Survey (USGS) into a three-dimensional globe of honeycomb continents, glowing seismic markers and violet tectonic plate boundaries.

The goal is to make global seismic activity approachable, visual and explorable without requiring a dedicated application or account.

## Features

- **Interactive 3D globe:** rotate, zoom and explore Earth with mouse or touch controls.
- **Live USGS data:** automatically requests an updated feed every 60 seconds following a successful fetch.
- **Four observation windows:** all reported events in the past hour or day, magnitude 2.5+ over the past week, or magnitude 4.5+ over the past month.
- **Magnitude filtering:** adjust the minimum magnitude displayed.
- **Magnitude and depth colour modes:** switch between two colour scales to examine different properties of the same events.
- **Seismic spikes and hexagonal pulses:** larger magnitudes produce taller visual markers; recent events have animated pulse rings.
- **Tectonic plate boundaries:** toggle the violet boundary overlay.
- **Timeline replay:** scrub or play through the currently loaded observation window.
- **Drill-down regions:** click a continent to fly in and reveal country borders and names; click a country to zoom closer; inside the United States, click a state. Breadcrumbs, <kbd>Esc</kbd> or a double-click on the ocean take you back out.
- **Regional stats and list:** while zoomed in, the headline, statistics and event list cover only the focused continent, country or state.
- **Event details:** select an earthquake from the globe or list and follow its link to the original USGS event page.
- **Summary statistics:** number of filtered events, largest magnitude and count within the previous 24 hours.
- **Responsive Hive-inspired design:** honey-amber accents, dark backgrounds and a compact mobile control panel.

## How it works

```text
USGS GeoJSON feed
        ↓
Browser fetch and event parsing
        ↓
Magnitude / depth / time filtering
        ↓
Three.js globe and interactive event markers
```

All application logic runs in the browser. The repository contains a single `index.html` file with embedded styles, scripts and geographic geometry.

### Technology

| Component | Implementation |
| --- | --- |
| 3D rendering | Three.js r147 and OrbitControls |
| Application | HTML, CSS and vanilla JavaScript |
| Earthquake data | USGS GeoJSON summary feeds |
| Geographic geometry | Embedded land and tectonic boundary coordinates; country borders from [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth 1:50m) and US states from [us-atlas](https://github.com/topojson/us-atlas), both loaded from jsDelivr |
| Hosting | GitHub Pages-compatible static site |
| Preferences | Browser localStorage (minimum magnitude) |

Three.js, its controls and the border data are loaded from jsDelivr; fonts are loaded from Google Fonts. No API key, application server, database or build step is required.

## Run locally

Clone the repository and serve it using Python's built-in HTTP server:

```bash
git clone https://github.com/meistro57/quantum-hive-quakes.git
cd quantum-hive-quakes
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a modern WebGL-capable browser. Internet access is required for the external scripts and live feed.

## Data and interpretation

Earthquake observations come from the [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/) via its [GeoJSON summary feeds](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php).

- Event counts depend on the selected feed and filters; they are not a complete catalogue of all seismic activity.
- Marker height and colour are visualization choices, not physical representations of ground displacement or seismic energy.
- USGS event parameters may be revised as additional observations become available.
- The renderer caps displayed globe markers at 12,000 events.
- The application includes a fallback reader for `quakes.json`, but no snapshot file is currently shipped in the repository. If the live feed cannot be reached, an offline error may be displayed.
- Regional counts include quakes on land plus those within roughly 250 km (about 155 mi) of the nearest coast, so offshore events near Japan, Chile or Alaska count toward that country. Events in open ocean only appear in the world view.
- Russia is counted in Europe west of 60°E and in Asia east of it.
- This is an educational and exploratory visualization, **not an earthquake prediction system or an emergency warning service**. Consult official authorities for alerts and safety information.

## Ideas for future development

Potential extensions, not implemented features:

- Historical earthquake archives and longer replay windows.
- Downloadable filtered event data.
- Comparing regions side by side.
- State and province borders beyond the United States.
- Optional seismic sonification.
- Automated feed and browser health checks.

## Feedback

Found a bug or have an idea for the globe? [Open a GitHub issue](https://github.com/meistro57/quantum-hive-quakes/issues/new).

## About

Part of the **Quantum Minds United** collection of exploratory software projects, where scientific data meets curiosity, experimentation and interactive visualization.

**Built by [Meistro](https://github.com/meistro57) and the QMU workshop.**
