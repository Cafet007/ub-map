# Ulaanbaatar Map — World After Impact (web build)

A web build of *World After Impact*, a city simulation sandbox. It shows the whole of Ulaanbaatar and its surrounding mountains in 3D.

**Play:** https://cafet007.github.io/ub-map/

## What's in it

- **The city on real ground.** About 41 × 31 km on real terrain: the Tuul valley, the hillside ger districts, and Bogd Khan Mountain.
  - The **Relief** button sets ground height to 1× (true scale), 2× (default), or 3×.
- **Buildings by type.** About 280,000 buildings, sorted into homesteads and gers, apartments, offices, shops, schools, health, industry, and culture. Types are inferred from places, land use, and size.
- **Roads by class.** About 7,950 km of roads, from highways to footpaths and rail.
- **View modes.** The map key's **View** menu switches between Land use, Plain, Roads, Elevation (with 50 m contours), Slope, and Night.
- **Levels of detail.** Wide views use a light overview of the city. Full detail loads for the area around a close view.

Use a desktop browser with WebGL 2, such as Chrome, Edge, Firefox, or Safari 16.4+. The first visit downloads about 22 MB, and the page reloads once to enable background loading.

## Data

- Map data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL), via [OpenMapTiles](https://openmaptiles.org/) and [OpenFreeMap](https://openfreemap.org/).
- Elevation: [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) (Mapzen, AWS Open Data), built from SRTM, GMTED2010, and ETOPO1.

This repository contains only the exported site. The source code is kept in a separate private repository.
