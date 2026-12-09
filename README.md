# City Sandbox (web build)

A web build of *City Sandbox*, a city simulation sandbox on real maps: Ulaanbaatar and its mountains, Moscow inside the MKAD ring road, Lower Manhattan, and Amsterdam, in 3D on real ground.

**Play:** https://cafet007.github.io/ub-map/

## What's in it

- **Real cities on real ground.** All of Ulaanbaatar (about 41 × 31 km) and Moscow (about 33 × 41 km) on real terrain, with about 280,000 buildings sorted by type and every road by class.
- **Views.** Land use, Plain, Roads, Elevation with contours, Slope, Night, and Strike.
- **Wind and water layers.** Switch them on over any view. Hourly January 2025 wind steered by the valleys and the city. Water flowing over the real ground, with rain, river floods, storm drains, and dams that can be breached. Both keep running in the background.
- **Strikes.** Named weapons by their publicly reported charge. The blast follows measured explosion scaling:
  - Buildings are shielded by those in front and by hills.
  - Long blocks fall a section at a time, and falling rubble brings down neighbours.
  - Streets funnel the blast, and fragments break windows farther out.
  - Fires spread between buildings with the wind.
- **Fast simulations.** The heavy simulation loops run as compiled WebAssembly alongside the engine.

This is a game model, not a forecast or a weapons calculator.

Use a desktop browser with WebGL 2, such as Chrome, Edge, Firefox, or Safari 16.4+. The first visit downloads about 55 MB, and the page reloads once to enable background loading.

## Data

- Map data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL), via [OpenMapTiles](https://openmaptiles.org/) and [OpenFreeMap](https://openfreemap.org/).
- Elevation: [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) (Mapzen, AWS Open Data), built from SRTM, GMTED2010, and ETOPO1.
- Weather: [Open-Meteo.com](https://open-meteo.com/) (ERA5 reanalysis, CC BY 4.0).
- Water works: © OpenStreetMap contributors via the Overpass API (ODbL).

This repository contains only the exported site. The source code is kept in a separate private repository.
