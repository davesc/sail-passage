# Ocean Passage Route Planner — Project Specification (v1)

A tool for planning ocean passages between two lat/lon coordinates. The route approximates a great-circle path while respecting minimum clearance from land and from shallow/submerged navigational hazards, subject to a user-specified waypoint budget. Users iterate on parameters in a web UI and visualize results on an interactive map.

> **Safety notice — must be surfaced in the UI and README.** This tool uses OpenStreetMap-derived data for land and hazard avoidance. OSM marine data is community-contributed, has uneven global coverage, and is **not a substitute for official navigational charts**. Routes produced by this tool are planning aids only. Mariners must verify any route against current official charts and notices to mariners before departure.

## 1. Core Inputs

- **Start position** (lat, lon, decimal degrees)
- **End position** (lat, lon, decimal degrees)
- **Minimum distance from land** (nautical miles)
- **Minimum distance from navigational hazards** (nautical miles)
- **Maximum waypoint count** — integer, *including* start and end (so a value of 2 means a single direct great-circle leg with no intermediate waypoints)

## 2. Core Outputs

- Ordered waypoint list (lat, lon)
- Total route distance, nm (sum of great-circle legs, WGS84 geodesic)
- Great-circle reference distance from start direct to end, nm, and percentage overage
- Per-leg initial true bearing and distance
- Clearance report: minimum actual clearance from land and from hazards along the route, plus which leg and point triggered each minimum
- Interactive folium map
- Export to GPX and GeoJSON for chartplotters / OpenCPN

## 3. Data Sources — OpenStreetMap Only

All data is OSM-derived and cached locally so the planner works offline once initialized.

### 3.1 Land / Coastline

Land polygons from **openstreetmapdata.com** (`land-polygons-complete-4326.zip`, also published as `simplified-land-polygons-complete-3857`). This is a ready-to-use global shapefile generated from OSM `natural=coastline` ways, with coastline topology already validated and polygons assembled — far simpler to consume than raw OSM XML.

- Use the **WGS84 (EPSG:4326)** version for geodesic distance work.
- The "complete" (full-resolution) version is appropriate for coastal passages; a "simplified" version exists for coarser uses.
- Updated regularly from the OSM planet; cache locally and refresh on user demand.
- Refused-coverage region: above |lat| 80° (see §4).

### 3.2 Navigational Hazards

A single unified hazard layer built from an OSM extract filtered to features that represent shallow, submerged, or intertidal obstructions to surface navigation.

**Included OSM tags (v1):**

| Tag | What it represents |
|---|---|
| `natural=reef` | Rock, sandbar, or coral lying permanently beneath the surface and close enough to be a navigation hazard. Includes `reef=coral`, `reef=rock`, `reef=sand`, `reef=artificial`. |
| `natural=shoal` | Area of seabed nearing the surface, exposed at low tide or low water. |
| `natural=rock` + `tidal=yes` | Rock exposed at low tide, covered at high tide. |
| `natural=bare_rock` + `tidal=yes` | As above. |
| `natural=sand` + `tidal=yes` | Sandbar exposed at low tide, covered at high tide. |
| `seamark:type=obstruction` | OpenSeaMap-namespace charted obstruction. |
| `seamark:type=rock` | OpenSeaMap-namespace charted rock. |
| `seamark:type=wreck` | OpenSeaMap-namespace charted wreck. |

These features may appear as nodes, ways, or relations (multipolygons). All are unioned into a single spatial index (shapely + rtree) and queried by geodesic distance. The user's "minimum distance from hazards" constraint applies uniformly to the unioned layer in v1.

**Acquisition strategy:**
- **Per-passage Overpass query (default).** At the start of a planning session, query the Overpass API for the bounding box of the great-circle path ± a generous margin (e.g., the larger of 200 nm or 2× the requested clearance). This keeps downloads small and current. Cache the result keyed by bbox + tag set + a freshness window (e.g., 7 days).
- **Global extract (opt-in).** For users planning many passages or working offline, support loading a pre-downloaded global extract (the OpenSeaMap `world.osm` covers `seamark:*` features; a planet-derived extract covers `natural=reef`, `natural=shoal`, etc. via `osmium tags-filter`). Document the extract recipe in the README.

### 3.3 Data Layout

```
data/
  land/
    land-polygons-complete-4326/   # openstreetmapdata.com shapefile
  hazards/
    cache/                         # Overpass results, keyed by bbox hash
    global/                        # optional pre-downloaded global extract
  cache/
    land_index.pkl                 # pickled rtree + shapely geoms
    hazard_index.pkl
```

A first-run bootstrap script downloads the land polygons and builds the spatial index. Hazard data is fetched per-passage by default.

## 4. Leg Semantics

**The user is assumed to navigate each leg along the great-circle (geodesic) path between its two waypoints, not a rhumb line.** This assumption governs every part of the system:

- Distances between waypoints are computed as WGS84 geodesics using `pyproj.Geod.inv`.
- Intermediate points along a leg are generated with `pyproj.Geod.npts` (geodesic interpolation) for all clearance checks, rendering, and exports.
- Clearance along a leg is evaluated at geodesic sample points, not at points interpolated linearly in lat/lon. This matters: a straight line in lat/lon space between two distant waypoints can deviate tens of nm from the actual great-circle track the vessel will sail, and checking the wrong curve produces false-pass or false-fail results.
- The folium map draws each leg as a densified polyline of geodesic sample points so the rendered track matches what the vessel will actually sail.
- GPX and GeoJSON exports include only the waypoints themselves; the receiving chartplotter is expected to navigate great-circle between them. (A "dense-export" option that emits interpolated intermediate points is a v2 nice-to-have for plotters that only do rhumb-line legs.)
- Per-leg bearing reported to the user is the **initial true bearing** from the leg's start waypoint, since great-circle bearing changes continuously along the leg.

Antimeridian handling: internally represent routes as ordered (lat, lon) lists without wrapping logic. At render time, split any leg whose geodesic sample points cross ±180° into two sub-polylines so Leaflet draws them correctly. Refuse routes with endpoints above |lat| 80° in v1 and return a clear error.

## 5. Routing Algorithm

Two-phase, with a fast path for open-ocean passages. Every distance and every clearance check uses the geodesic leg semantics defined in §4.

### Phase 0 — Direct-path check
Sample the geodesic from start to end at **min(clearance_nm / 4, 1 nm)** spacing. If every sample meets both clearance constraints, skip to Phase 2 with the raw geodesic sample points as the candidate path.

### Phase 1 — Obstacle-avoiding feasible path
When the direct path is blocked:

1. Build a **latitude-adaptive grid** of candidate nodes covering the bounding box of the direct geodesic ± a margin. Grid spacing shrinks with |latitude| to keep node separation roughly constant in nm. Nodes failing either clearance check are discarded.
2. Add start and end as special nodes, connected to their k-nearest legal grid neighbors.
3. Edges connect each node to its 8–16 nearest legal neighbors. **Edge cost is the WGS84 geodesic distance between the two endpoints, and each edge is validated by sampling its geodesic path** at the clearance-based spacing; edges with any sample violating clearance are discarded.
4. Run **A\*** with geodesic distance to the goal as the admissible heuristic.

Grid resolution is a tunable parameter; default to ~30 nm at the equator, configurable in the UI.

### Phase 2 — Waypoint reduction
The Phase 1 path typically has many more nodes than the waypoint budget. Reduce using a **clearance-aware Douglas-Peucker variant** that respects geodesic legs:

1. Start with the full path.
2. Iteratively remove the interior waypoint whose removal (a) least increases total geodesic distance *and* (b) leaves the resulting geodesic legs still clearance-legal when sampled at the clearance-based spacing.
3. Stop when the waypoint count equals the budget.

If no legal simplification to the budget exists, return the best legal route that uses the minimum number of waypoints ≥ budget, and surface a warning: *"Waypoint budget too tight; minimum feasible is N."*

## 6. Web UI (Streamlit)

Single-page layout:

- **Persistent banner at top:** the safety notice from the top of this spec.
- **Left sidebar:** all inputs (start, end, both clearances, max waypoints, grid resolution advanced setting, hazard data refresh button), plus Save/Load named parameter sets.
- **Main panel:** folium map showing
  - start (green), end (red)
  - great-circle reference line from start direct to end (dashed gray)
  - computed route (solid blue), with each leg drawn as a densified geodesic polyline and numbered waypoint markers
  - land polygons (tan)
  - hazard features (orange) with popups showing the OSM tag(s) that classified them
  - a translucent clearance buffer around the route
- **Below the map:** stats table (total distance, great-circle reference distance, % overage, min land clearance, min hazard clearance, waypoint count, compute time) and a per-leg table (leg #, from, to, initial bearing, distance).
- **Action buttons:** Recompute, Export GPX, Export GeoJSON, Save parameter set.

Streamlit caching (`@st.cache_resource`) on the loaded land index so re-runs are fast. Hazard data is cached per-bbox with a freshness TTL. Route computation is not cached so parameter tweaks always recompute.

## 7. Project Structure

```
ocean-router/
  data/                            # see §3.3
  src/
    ocean_router/
      __init__.py
      geo.py                       # pyproj wrappers, geodesic interpolation, antimeridian helpers
      data_sources.py              # land polygon loader, Overpass client, OSM tag filtering
      obstacles.py                 # unified land + hazard spatial index, distance queries
      routing.py                   # direct-check, A* graph build + search, simplification
      viz.py                       # folium rendering with densified geodesic legs
      io_export.py                 # GPX, GeoJSON writers
      config.py                    # parameter set save/load
  app.py                           # Streamlit entry
  scripts/
    bootstrap_data.py              # first-run land-polygon download + index build
  configs/                         # saved user parameter sets (YAML)
  tests/
  pyproject.toml
  README.md
```

## 8. Dependencies

`pyproj`, `shapely`, `rtree`, `geopandas`, `requests` (Overpass), `osmium` or `pyosmium` (planet-extract path), `folium`, `streamlit`, `gpxpy`, `pyyaml`, `numpy`. Python 3.11+.

## 9. Test Cases

- **Open-ocean, direct:** Cape Town → Rio de Janeiro. Expect Phase 0 success.
- **Major landmass avoidance:** San Francisco → Tokyo with 50 nm land clearance. Direct geodesic clips the Aleutians; route must bend south.
- **Antimeridian crossing:** Hilo, HI → Auckland, NZ. Render correctly without a globe-wrapping line.
- **Coastal, tight:** Gibraltar transit with 2 nm land clearance.
- **Reef avoidance:** A passage through the Tuamotus or Great Barrier Reef region. Route must avoid `natural=reef` features.
- **Shoal avoidance:** A passage near Nantucket Shoals or the Bahama Banks where `natural=shoal` features dominate.
- **Mixed hazards:** A passage that requires avoiding a mix of `natural=reef`, `seamark:type=wreck`, and `seamark:type=obstruction` features.
- **Caribbean reef gauntlet — Key West, FL → Puerto Barrios, Guatemala.** Start ≈ (24.55°N, 81.78°W), end ≈ (15.73°N, 88.60°W). The direct great circle is impossible: it crosses Cuba near its western end and then the Yucatán peninsula. Even after routing around those landmasses, the corridor through the western Caribbean is dense with reef and shoal features — Cay Sal Bank, the reefs off western Cuba, the Cayman ridges, the Belize Barrier Reef, and the Gulf of Honduras shoals. This case exercises (a) Phase 1 obstacle-avoidance against multiple landmasses in series, (b) hazard avoidance against many overlapping `natural=reef` and `natural=shoal` features along the route, (c) waypoint-budget pressure (a clean route through this corridor needs more turns than open-ocean cases), and (d) the choice of whether to pass north or south of Cuba — the planner should select the shorter feasible option given the clearance constraints. Recommended parameters for the canonical run: 5 nm land clearance, 2 nm hazard clearance, 12 max waypoints.
- **Infeasible budget:** San Francisco → Tokyo with max waypoints = 2 and 50 nm clearance. Expect the warning path.
- **Polar refusal:** Endpoints above 80° return a clear error.
- **Geodesic-vs-rhumb sanity:** A high-latitude leg (e.g., 50°N, 160°W → 50°N, 140°W). Verify clearance is checked along the geodesic (which bulges north) and not along the lat/lon straight line.
- **Sparse-coverage region:** A passage in an area known to have thin OSM marine tagging (e.g., parts of the southern Indian Ocean). Verify the planner runs to completion and the UI surfaces the safety notice prominently.
- **Determinism:** Same inputs produce identical waypoints across runs (with hazard cache pinned).

## 10. Out of Scope (v1)

User-supplied hazard files, GEBCO bathymetry / shallow-water derivation, NOAA ENC integration, layered hazard model with per-layer clearance overrides, weather and wind routing, currents, tides, seasonal ice edge, vessel performance polars, multi-stop passages, fuel/range constraints, real-time NAVTEX or notices-to-mariners ingestion, AIS traffic. The architecture is designed to accept these as additional data sources or cost terms in a future v2.
