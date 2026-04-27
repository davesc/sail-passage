# ocean-router

Plan blue-water passages between two lat/lon coordinates with land and reef avoidance, a waypoint budget, and an interactive map for iteration.

> **Safety notice.** This tool uses OpenStreetMap-derived data for land and hazard avoidance. OSM marine data is community-contributed, has uneven global coverage, and is **not a substitute for official navigational charts**. Routes produced by this tool are planning aids only. Always verify any route against current official charts and notices to mariners before departure.

## What it does

Given a start position, end position, minimum clearance from land, minimum clearance from shallow/submerged hazards, and a maximum waypoint count, the planner returns a route that:

- Stays at least the requested clearance away from land at every point along every leg.
- Stays at least the requested clearance away from charted reefs, shoals, wrecks, and obstructions (from OSM `natural=*` and `seamark:*` tags).
- Approximates a great-circle path between start and end, minimizing total geodesic distance under the clearance constraints.
- Uses no more than the user-specified number of waypoints.

Each leg is assumed to be sailed as a great circle (geodesic on WGS84), which matches how most modern chartplotters navigate between waypoints.

The Streamlit UI lets you iterate on parameters and see the route, clearances, and stats update on a folium map until you're satisfied. Export to GPX or GeoJSON for loading into a chartplotter or OpenCPN.

## Install

Requires Python 3.11 or newer.

```bash
git clone <repo-url> ocean-router
cd ocean-router
pip install -e .
```

System-level dependencies for `rtree` and `shapely` (libspatialindex, GEOS) may need to be installed separately on some platforms — see their docs.

## First-run setup

The bootstrap script downloads the global land polygons (~1 GB unzipped) and builds a spatial index. Run once after install:

```bash
python scripts/bootstrap_data.py
```

Hazard data (reefs, shoals, wrecks, obstructions) is fetched per-passage from the Overpass API on demand and cached locally for 7 days. No global hazard download is required for normal use.

## Run the UI

```bash
streamlit run app.py
```

Open the URL Streamlit prints (typically <http://localhost:8501>).

## Using the planner

1. Enter start and end positions in decimal degrees.
2. Set your minimum land clearance (nm) and minimum hazard clearance (nm). Typical blue-water values: 5–10 nm land, 1–3 nm hazard. Reduce for coastal work; increase for night passages or areas with poor chart coverage.
3. Set the maximum waypoint count (including start and end). 8–15 is reasonable for most passages; more waypoints let the route hug the shortest path more tightly at the cost of more turns to navigate.
4. Click **Recompute**. The map shows your route in blue, the great-circle reference in dashed gray, land in tan, and hazards in orange.
5. Adjust parameters and recompute until you like the result.
6. Click **Export GPX** or **Export GeoJSON** to save the waypoints for your chartplotter.

If the planner reports *"Waypoint budget too tight; minimum feasible is N"*, increase your max waypoints to at least N or relax a clearance constraint.

## Data sources

All routing data comes from OpenStreetMap.

- **Land**: pre-built global land polygons from [openstreetmapdata.com](https://osmdata.openstreetmap.de/data/land-polygons.html), derived from OSM `natural=coastline` ways. WGS84 (EPSG:4326), full resolution.
- **Hazards**: OSM features queried via the Overpass API with these tag filters:
  - `natural=reef` (always-submerged reefs, including coral, rock, sand, and artificial)
  - `natural=shoal` (areas exposed at low tide)
  - `natural=rock` / `bare_rock` / `sand` with `tidal=yes` (intertidal features)
  - `seamark:type=obstruction` / `rock` / `wreck` (OpenSeaMap-tagged charted hazards)

Coverage in well-cruised waters (Caribbean, Mediterranean, South Pacific atolls, Australia, East Asia, Northwest Europe) is generally good. Coverage in less-trafficked oceans (parts of the southern Indian Ocean, remote South Atlantic) can be sparse. The UI shows the safety notice prominently regardless of region.

### Optional: offline global hazard extract

If you plan many passages or work without internet access, you can pre-download a global hazard extract instead of relying on per-passage Overpass queries. The recipe uses [osmium](https://osmcode.org/osmium-tool/):

```bash
# Download the OSM planet (~80 GB compressed PBF)
wget https://planet.openstreetmap.org/pbf/planet-latest.osm.pbf

# Filter to just the hazard tags (output ~100-300 MB)
osmium tags-filter planet-latest.osm.pbf \
  natural=reef,shoal \
  'natural=rock,bare_rock,sand and tidal=yes' \
  seamark:type=obstruction,rock,wreck \
  -o data/hazards/global/hazards.osm.pbf

# Tell ocean-router to use it
echo "hazards_source: global" >> configs/local.yaml
```

## Project layout

See [`docs/architecture.md`](docs/architecture.md) for a full description. In brief:

```
src/ocean_router/
  geo.py            # WGS84 geodesic math, antimeridian helpers
  data_sources.py   # land polygon loader, Overpass client
  obstacles.py      # spatial indexes, distance queries
  routing.py        # direct check, A* search, waypoint reduction
  viz.py            # folium rendering
  io_export.py      # GPX, GeoJSON
app.py              # Streamlit entry point
```

## Out of scope (v1)

The planner deliberately ignores: weather, wind, currents, tides, seasonal ice, vessel performance, fuel/range, multi-stop passages, AIS traffic, and real-time notices to mariners. It is a geometric route planner, not a weather router. The architecture is designed to accept these as additional layers in future versions.

## License

The ocean-router code is released under the [MIT License](LICENSE).

Note that the data this tool consumes is licensed separately. OpenStreetMap data (used for both land polygons and hazard features) is © OpenStreetMap contributors and licensed under the [Open Database License (ODbL)](https://www.openstreetmap.org/copyright). If you redistribute routes, derived datasets, or visualizations produced by this tool, you must attribute OpenStreetMap and comply with the ODbL's share-alike terms for any derived database. Using the tool to plan your own passages does not by itself create a redistribution obligation.

## Acknowledgments

Built on data from OpenStreetMap contributors and OpenSeaMap. Land polygons courtesy of openstreetmapdata.com.
