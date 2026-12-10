# Mainstem Chum Seine Areas (Toomey 2010)

Interactive web map of the 2010 mainstem chum seine areas on the Columbia River (WDFW Region 5).

**Live map:** https://stevevanderploeg-wdfw.github.io/Chum-Seine-Areas/

## Features
- Satellite, topo, light, and dark basemaps (all Esri, no API key needed)
- Inset locator map: the red box (or dot, when zoomed in close) shows where the current view is
- Click a site in the list to zoom to it; links like `#Bay` open straight to that site
- Popups show the area (m² and acres) and the perimeter
- Toggle the polygon, GPS track, and label layers
- Download both layers as GeoJSON

## Data
Source: `SGS_Reaches.gdb`
| File | Feature class |
|---|---|
| `data/seine_tracks.geojson` | `MainstemChum_Seine_Areas_Toomey_2010` (GPS tracks, 18 lines) |
| `data/seine_polygons.geojson` | `MainstemChum_Seine_Areas_Toomey_2010_Polygons` (18 polygons) |

Notes:
- The polygon feature class has no name field. Each polygon got the name of the GPS track that matches its boundary exactly (same geometry and length).
- Display names are cleaned up: a trailing `-` is removed and `Suvey` is corrected to `Survey`. The original GPS name is kept in the `ident` field.
- Area and length are calculated in UTM Zone 10N (EPSG:32610).
