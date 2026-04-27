# Claude Code Task Breakdown — ocean-router v1

A staged plan for building the project. Each task is sized to be completed and verified in a focused session before moving to the next. Tasks within a phase can usually be done in order; phases must be done in order because later phases depend on earlier ones.

The acceptance criteria for each task are written so they can be checked without running the full system — most are unit-testable or visually verifiable from a small script. Run the full Streamlit UI only after Phase 5.

---

## Phase 0 — Project scaffolding

### 0.1 Repo skeleton
Create the directory layout from §7 of the spec. Add `pyproject.toml` with the dependencies from §8, pinned to current major versions. Add a `.gitignore` covering `data/`, `__pycache__/`, `.venv/`, `*.pkl`, and `configs/local.yaml`. Add an empty `tests/` directory with `conftest.py`.

**Acceptance:** `pip install -e .` succeeds in a fresh venv. `pytest` runs and reports zero tests collected.

### 0.2 Logging and config plumbing
Add a small `config.py` that loads `configs/local.yaml` (gitignored) layered over `configs/default.yaml`. Add a logger configured to write to stderr at INFO by default, DEBUG when `OCEAN_ROUTER_DEBUG=1`.

**Acceptance:** A trivial script that imports the package and logs a message produces output at the expected level depending on the env var.

---

## Phase 1 — Geodesy primitives (`geo.py`)

This module is the foundation for everything else. Get it right and tested before building anything on top.

### 1.1 Distance and bearing
Wrap `pyproj.Geod(ellps='WGS84')` with three functions: `geodesic_distance_nm(p1, p2)`, `initial_bearing_deg(p1, p2)`, and `geodesic_inverse(p1, p2)` returning `(distance_nm, initial_bearing, final_bearing)`. Points are `(lat, lon)` tuples in decimal degrees.

**Acceptance:** Unit tests against known reference values: SFO↔JFK ≈ 2,248 nm, antipodal points ≈ 10,800 nm, zero-distance same-point cases. Bearing tests for cardinal directions from the equator.

### 1.2 Geodesic interpolation
Function `geodesic_points(p1, p2, spacing_nm)` returning a list of `(lat, lon)` tuples sampled along the geodesic from `p1` to `p2` at the given spacing, inclusive of both endpoints. Use `Geod.npts` internally; compute the number of intermediate points from total distance and spacing.

**Acceptance:** Unit test: SFO→JFK at 100 nm spacing produces ~23 points; first and last match endpoints; consecutive distances are all close to 100 nm; the midpoint is meaningfully north of the SFO–JFK rhumb line midpoint.

### 1.3 Antimeridian handling
Function `split_at_antimeridian(points)` taking a list of geodesic-sampled `(lat, lon)` and returning a list of sub-lists, splitting wherever a longitude jump > 180° occurs. Used at render time, never at routing time.

**Acceptance:** Unit tests: a Hawaii→Auckland geodesic sample splits into exactly two sub-lists; a SFO→NYC sample stays as one; a sample crossing the antimeridian exactly at a sample point doesn't drop or duplicate that point.

### 1.4 Polar refusal
Function `validate_endpoints(start, end)` raising a clear exception if either is above |lat| 80°.

**Acceptance:** Unit tests for valid points, just-barely-valid points (|lat| 79.99°), and invalid points.

---

## Phase 2 — Land data (`data_sources.py` part 1, `obstacles.py` part 1)

### 2.1 Land polygon download
In `data_sources.py`, function `download_land_polygons(target_dir)` that fetches the openstreetmapdata.com `land-polygons-complete-4326.zip`, verifies the download (file size > some sanity threshold), and unzips into `target_dir`. Idempotent: skip if already present and a `.complete` marker file exists.

**Acceptance:** Run the function; verify the shapefile is on disk and a subsequent run is a no-op. Don't commit the data.

### 2.2 Land spatial index
In `obstacles.py`, class `LandIndex` with constructor `LandIndex.from_shapefile(path)` that loads polygons into a `geopandas.GeoDataFrame`, builds a `shapely.STRtree`, and pickles the result to a cache file. Method `LandIndex.load(cache_path)` for fast subsequent loads.

**Acceptance:** Loading the shapefile takes <60 s the first time; loading from the pickle takes <5 s.

### 2.3 Geodesic distance to land
Method `LandIndex.distance_to_land_nm(point)` returning the geodesic distance from the query point to the nearest land polygon. Use the STRtree to find candidate polygons within a generous bounding-box envelope first, then for each candidate compute the true geodesic distance from the query point to the polygon's nearest point. **Do not** use planar lat/lon distance — at high latitudes this is wrong by a large factor.

Implementation note: shapely's `nearest_points` gives you the planar-nearest point on each candidate polygon; pass that result through `geo.geodesic_distance_nm` to get the true distance. For polygons very close to the query point this is accurate enough; for far polygons the planar nearest point may not be the true geodesic nearest point, but those are pruned by the envelope step anyway.

**Acceptance:** Unit tests with hand-picked points: a point 100 nm off the California coast returns ~100 nm; a point in the middle of the Pacific returns >1,000 nm; a point on land returns ~0 nm.

### 2.4 Geodesic clearance check along a leg
Method `LandIndex.leg_clearance_nm(p1, p2, sample_spacing_nm)` returning the minimum land clearance along the geodesic from `p1` to `p2`, sampled at the given spacing. Returns `(min_clearance_nm, worst_point)` where `worst_point` is the `(lat, lon)` where the minimum occurred.

**Acceptance:** Unit test: a leg from a point 50 nm offshore to another point 50 nm offshore that passes 5 nm from a headland correctly reports ~5 nm minimum; the worst point is near the headland.

---

## Phase 3 — Hazard data (`data_sources.py` part 2, `obstacles.py` part 2)

### 3.1 Overpass client
In `data_sources.py`, function `fetch_hazards_overpass(bbox, tag_filters, cache_dir)` that builds an Overpass QL query for the given bounding box and tag set, sends it to a configurable Overpass endpoint, parses the response into shapely geometries (using `osmium` or `pyosmium`), and caches by a hash of `(bbox, tag_filters)` with a freshness TTL. Honor Overpass rate limits with backoff.

The tag filter set is fixed for v1 — see the table in spec §3.2 — but pass it as a parameter for testability.

**Acceptance:** Run for a small bbox around the Florida Keys; verify the result contains some `natural=reef` features and is cached; second run returns from cache without a network call.

### 3.2 Hazard spatial index
Class `HazardIndex` analogous to `LandIndex`, built from the Overpass result. Same nearest-point + geodesic-distance pattern as §2.3.

**Acceptance:** Mirror the `LandIndex` tests with hand-picked hazard locations.

### 3.3 Combined obstacle interface
Class `Obstacles` wrapping both indexes with method `Obstacles.leg_legal(p1, p2, land_clearance_nm, hazard_clearance_nm, sample_spacing_nm)` returning `(is_legal, min_land_clearance, min_hazard_clearance, worst_point)`. This is the single hot-path call routing will use.

**Acceptance:** Unit tests covering: leg far from everything (legal), leg too close to land (illegal, blames land), leg too close to a reef (illegal, blames hazard), leg too close to both (illegal, blames whichever is worse).

---

## Phase 4 — Routing (`routing.py`)

This is the largest phase. Build it incrementally and test each piece.

### 4.1 Phase 0 — direct path check
Function `try_direct_path(start, end, obstacles, land_clearance, hazard_clearance)` that samples the geodesic at `min(min_clearance / 4, 1) nm` spacing and returns the sampled path if all samples are legal, or `None` if blocked.

**Acceptance:** Cape Town → Rio (open ocean) returns a path. SFO → Tokyo with 50 nm clearance returns `None`.

### 4.2 Latitude-adaptive grid
Function `build_grid(bbox, target_spacing_nm_at_equator)` returning a list of candidate `(lat, lon)` nodes. Latitude spacing is fixed (target spacing in degrees of latitude), longitude spacing scales as `target / cos(lat)` to keep node separation roughly constant in nm.

**Acceptance:** Unit test: at the equator, longitude spacing equals latitude spacing in degrees; at 60°N, longitude spacing is ~2× latitude spacing.

### 4.3 Filter grid by clearance
Function `filter_legal_nodes(nodes, obstacles, land_clearance, hazard_clearance)` dropping nodes that fail either clearance check at the node itself.

**Acceptance:** For a small grid over the Florida Keys, verify roughly the expected nodes are dropped (anything on land or on a reef).

### 4.4 Build edge list
Function `build_edges(legal_nodes, k_neighbors, obstacles, land_clearance, hazard_clearance, sample_spacing_nm)` connecting each node to its `k` nearest neighbors and filtering edges whose geodesic path violates clearance. Use a spatial index over the nodes for the k-NN step.

**Acceptance:** Unit test on a small synthetic grid with one obstacle: edges that cross the obstacle are pruned, others survive.

### 4.5 A\* search
Function `astar_search(start, end, nodes, edges)` with geodesic distance as both edge cost and heuristic. Standard A\* on a `networkx` graph or a hand-rolled heap implementation. Returns the path as a list of `(lat, lon)`.

**Acceptance:** On a synthetic grid where the optimal path is known, A\* returns it.

### 4.6 Phase 1 wrapper
Function `find_feasible_path(start, end, obstacles, land_clearance, hazard_clearance, grid_resolution_nm)` that orchestrates 4.2–4.5: build grid over the appropriate bbox (great-circle bbox + margin), filter, build edges, snap start and end to nearest legal grid neighbors, run A\*. Return the path or raise an "infeasible" error if no path exists.

**Acceptance:** SFO → Tokyo with 50 nm clearance returns a path that bends south of the Aleutians.

### 4.7 Clearance-aware waypoint reduction
Function `reduce_waypoints(path, max_waypoints, obstacles, land_clearance, hazard_clearance, sample_spacing_nm)` implementing the iterative greedy simplifier from spec §5 Phase 2. At each step, compute for every interior waypoint the cost of removing it (= new total geodesic distance after removal) **only for waypoints whose removal still leaves the resulting two-leg replacement clearance-legal**. Remove the cheapest removable waypoint. Repeat until count == max_waypoints, or until no further legal removals exist.

If no further legal removals exist and the count still exceeds the budget, return the current path along with a warning indicating the minimum feasible waypoint count.

**Acceptance:** Unit tests: a long zig-zag path through clear water reduces to 2 waypoints (start and end) cleanly; a path through a tight channel preserves the channel waypoints because removing them creates an illegal leg.

### 4.8 End-to-end `plan_route`
Top-level function `plan_route(start, end, land_clearance_nm, hazard_clearance_nm, max_waypoints, obstacles, grid_resolution_nm=30)` that runs Phase 0 → Phase 1 (if needed) → Phase 2, and returns a `Route` dataclass containing waypoints, total distance, great-circle distance, percentage overage, per-leg stats, min clearances, worst points, compute time, and any warnings.

**Acceptance:** Run the open-ocean and SFO→Tokyo cases end to end; sanity-check the outputs.

---

## Phase 5 — Visualization and export (`viz.py`, `io_export.py`)

### 5.1 Folium map rendering
Function `render_route_map(route, obstacles, bbox)` returning a folium `Map` object with: start/end markers, dashed great-circle reference, solid blue route polyline (densified to geodesic samples), numbered waypoint markers, land polygons (tan), hazard features (orange) with popups showing the OSM tags, and a translucent clearance buffer around the route.

Use `geo.split_at_antimeridian` on every leg's sample list before rendering so transpacific routes draw correctly.

**Acceptance:** Render the SFO → Tokyo route to a standalone HTML file; visually confirm the route draws across the Pacific without wrapping the globe.

### 5.2 GPX export
Function `route_to_gpx(route)` returning a GPX string with one `<rte>` containing one `<rtept>` per waypoint. Use `gpxpy`.

**Acceptance:** Output validates against the GPX 1.1 schema; loads correctly into OpenCPN (manual check).

### 5.3 GeoJSON export
Function `route_to_geojson(route)` returning a GeoJSON FeatureCollection with a LineString of the waypoints and Point features for each waypoint. Properties include leg distances, bearings, and the route-level stats.

**Acceptance:** Output passes through `geopandas.read_file` round-trip without errors.

---

## Phase 6 — Streamlit UI (`app.py`)

### 6.1 Layout shell
Build the layout from spec §6: persistent safety banner, sidebar inputs, main map area, stats and per-leg tables below, action buttons. Wire up `@st.cache_resource` on the land index loader.

**Acceptance:** UI loads, all controls render, no recompute happens until the button is pressed.

### 6.2 Wire up `plan_route` and the map
On Recompute, call `plan_route`, render with `viz.render_route_map`, embed the folium HTML via `streamlit-folium`, populate the stats and per-leg tables. Surface warnings (waypoint budget, infeasible) as `st.warning` or `st.error` boxes.

**Acceptance:** Run a small passage end to end through the UI.

### 6.3 Save/load parameter sets
Buttons to save the current sidebar inputs to a named YAML file in `configs/` and to load a saved set back into the sidebar. Last-loaded set is remembered across sessions.

**Acceptance:** Save a config, restart Streamlit, reload it, verify all inputs come back.

### 6.4 Export buttons
GPX and GeoJSON download buttons that call the `io_export` functions and serve the result via `st.download_button`.

**Acceptance:** Click each, get the file, open in OpenCPN / a GeoJSON viewer.

---

## Phase 7 — Test cases from spec §9

Each becomes a pytest case in `tests/test_passages.py` (parametrized where useful). Most assert on route properties (waypoint count, total distance bounds, min clearances) rather than exact waypoint coordinates, to stay robust to small algorithm tweaks.

Order them roughly by how much they exercise:

1. **Polar refusal** — fast, tests input validation.
2. **Geodesic-vs-rhumb sanity** — fast, tests leg semantics (4.x).
3. **Open-ocean direct (Cape Town → Rio)** — tests Phase 0.
4. **Major landmass avoidance (SFO → Tokyo)** — tests Phase 1.
5. **Antimeridian crossing (Hilo → Auckland)** — tests rendering and routing across ±180°.
6. **Coastal tight (Gibraltar)** — tests fine-grained land clearance.
7. **Reef avoidance (Tuamotus or GBR)** — tests hazard avoidance with `natural=reef` only.
8. **Shoal avoidance (Nantucket Shoals or Bahama Banks)** — tests `natural=shoal` handling.
9. **Mixed hazards** — tests the unified hazard layer with multiple tag sources.
10. **Caribbean reef gauntlet (Key West → Puerto Barrios)** — the integration showpiece. Use parameters from spec §9: 5 nm land, 2 nm hazard, 12 max waypoints. Assert: route is legal end to end, total distance is within ~30% of the great-circle distance, route does not pass over Cuba or the Yucatán, route stays clear of the Belize Barrier Reef polygon.
11. **Infeasible budget (SFO → Tokyo, 2 waypoints, 50 nm clearance)** — tests the warning path.
12. **Sparse-coverage region (southern Indian Ocean)** — tests that a thin-data area still produces a route, and that the safety notice still surfaces.
13. **Determinism** — run two passages with identical inputs and a pinned hazard cache, assert identical waypoint output.

For the cases that require live Overpass data, mark them with a `@pytest.mark.network` marker and skip by default. CI runs only the offline cases. A separate `pytest -m network` run exercises the full set against a snapshotted hazard cache committed under `tests/fixtures/hazards/`.

**Acceptance:** All offline tests pass in CI. Network tests pass locally against the fixture cache.

---

## Phase 8 — Documentation

### 8.1 Architecture doc
Write `docs/architecture.md` covering the data flow, the routing algorithm at a higher level than the spec, and the key invariants (geodesic legs everywhere, safety notice always visible, hazard cache TTL).

### 8.2 README polish
Verify the README from `/mnt/user-data/outputs/README.md` works as written: every command runs, every screenshot matches reality, every link resolves.

### 8.3 Skill notes for future sessions
Add `docs/notes-for-claude.md` capturing things that surprised you during the build (e.g., "shapely's planar nearest_points on long polygons can pick a planar-nearest point that isn't the geodesic-nearest — handle this by densifying long polygon edges before query"). This file is for future Claude Code sessions working on the codebase.

---

## Notes on doing this work with Claude Code

A few practices that pay off on a project of this shape:

- **Write the test for each piece before the implementation.** Especially for `geo.py` and `obstacles.py`, where it's easy to write code that looks right and silently uses planar distance somewhere. A passing test against a hand-computed reference value is the only way to be sure.
- **Don't trust the routing output until you've visually inspected at least one case.** Render to a standalone HTML file early (Phase 5.1) and look at it. Bugs in the geodesic-vs-rhumb distinction are obvious on a map and invisible in the numbers.
- **Cache the Overpass results into committed fixtures as soon as you have a working query.** This makes the integration tests reproducible and fast, and protects against Overpass downtime.
- **The Caribbean reef gauntlet is your acceptance test for the whole system.** When that one produces a sensible route end to end without manual fiddling, you're done with v1.
