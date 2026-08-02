# Tumamoc Hill — buffelgrass drone treatment area (2025)

Polygons on Tumamoc Hill, Tucson AZ, delineating the area considered for **drone (DRG)
herbicide treatment** of buffelgrass (*Cenchrus ciliaris*). 82 polygons, **90.31 acres**,
partitioned into **three treatment regions**.

## What these polygons are — and are not

Treat these as the **potential treatment area (AOI)**, not as a confirmed buffelgrass map.
They bound *where the drones may operate*; they do not say that every square metre inside is
buffelgrass, and they carry no within-polygon detail at all.

The operational decision is made at a finer grain than this dataset, by mapping **within** the
AOI:

| class | drone action |
|---|---|
| **buffelgrass** | **treat** |
| **saguaro** | **do not treat** — avoidance |
| **palo verde** | **do not treat** — avoidance |
| other non-buffelgrass | **do not treat** — avoidance |

So this AOI is the **outer bound / clip mask** for that mapping effort, and the non-BG classes
are the ones that actually gate the sprayer. A polygon here means "in scope", not "spray it".

## Provenance

- **Imagery:** Resource Mapping Hawaii orthoimagery, **1.5 cm** GSD, manned aircraft,
  flown **2024-11-05**.
- **Method:** three mappers digitized buffelgrass **independently**; a polygon is retained
  only where **≥2 of 3 mappers agreed**. This is a consensus layer, not one mapper's work.
- **Source file:** `Tumamoc_DRGTargets_buffelgrass2025.kmz` (ArcGIS export, layer id
  `TumDRG_bgtargets_2025`), included here verbatim.

**Note the year mismatch:** the layer is named *2025* and these are 2025 treatment targets,
but the imagery they were digitized from is **November 2024**. This is a target set derived
from 2024 imagery, not a 2025 survey.

## Files

| file | contents |
|---|---|
| `Tumamoc_DRGTargets_buffelgrass2025.kmz` | original as received, unmodified |
| `bg-drg-targets-2025.geojson` | all 82 polygons, CRS84 (lon/lat) |
| `bg-drg-regions-2025.geojson` | 3 features — one per region, geometry = that region's **core polygon only** |
| `bg-drg-aoi-2025.geojson` | 3 features — one per region, geometry = **all** of that region's polygons dissolved; use this as the clip mask |

`bg-drg-aoi-2025.geojson` is the file to clip annotations against. The dissolve merges
nothing (44 polygons → 44 parts for `r-northeast`) because the polygons are already mutually
disjoint — it exists to give one geometry per region rather than 44.

### Geometry validity

The `r-south` core (`ID_00036` / `tum-drg-2025-046`) arrived from ArcGIS with a **ring
self-intersection** at `-111.004587, 32.209502`. It is a zero-area pinch, repaired here with
`shapely.make_valid`; area is unchanged to within 1e-6 m² (143512.400 m² before and after).
All 82 geometries are now OGC-valid, so clipping and intersection against this AOI will not
error. The original invalid ring is preserved in the KMZ.

## The three regions

The source layer's `Priority` field is **also the region label** — this was verified, not
assumed: for all 82 polygons, the priority of the nearest large polygon equals the polygon's
own priority (0 mismatches). So priority and region are the same partition, and the dataset
splits cleanly into three spatially disjoint groups running SW → NE across the hill.

| `region_id` | priority | polygons | acres | core polygon | core acres |
|---|---|---|---|---|---|
| `r-south` | 2 | 37 | 36.944 | `ID_00036` | 35.599 |
| `r-central` | 0 | 1 | 16.133 | `ID_00081` | 16.133 |
| `r-northeast` | 1 | 44 | 37.235 | `ID_00067` | 34.205 |

Each region is **one large core stand plus small satellite patches**. The cores carry nearly
all the area (86.0 of 90.3 ac); the 79 satellites average 0.05 ac (median ~105 m², i.e.
individual plants and clumps — what 1.5 cm imagery buys you).

Structural facts worth knowing before using these (all confirmed with Shapely on a local
equirectangular projection, not eyeballed):

- **The cores do not contain the satellites.** Of the 79 satellites, **0 fall fully inside a
  core**, 2 clip a core edge, and 77 are fully outside. They hug the cores: **median 15.6 m**
  edge-to-edge from the nearest core, **max 135 m**. A ~150 m buffer of the three cores covers
  the entire dataset.
- **The three regions are effectively disjoint.** Pairwise intersection is 223 m² (`r-central`
  × `r-northeast`), 0.1 m² (`r-central` × `r-south`) and 0 (`r-northeast` × `r-south`, which
  share a boundary) — **0.055 ac of overlap in total, 0.06 % of the area.** Summing the three
  regions double-counts by that much and no more.
- **The interior holes are negligible.** The two cores that have one contribute 0.005 ac and
  0.0001 ac; `r-central` has none. Dark patches visible inside the polygons in a Google Earth
  render are ground showing through translucent fill, **not** cutouts — there are no
  meaningful no-data holes to honour.
- **`r-central` is the odd one.** It is a single polygon, the only priority-0 feature, and
  geometrically much coarser than the others — 101 vertices over 424 × 301 m, versus 894 and
  1084 vertices for the other two cores, and the only core with no interior hole. It is
  probably a treatment *block* / flight boundary rather than a digitized extent. Under the
  AOI reading above this does not change how the file is used, but **confirm with Stephen
  Ambagis before quoting any of these acreages as mapped buffelgrass.**

## Per-feature properties

| property | meaning |
|---|---|
| `id` | `tum-drg-2025-NNN` stable identifier — ordered by priority (0,1,2), core first within each region, then by `source_id` |
| `source_id` | original KML placemark id (e.g. `ID_00036`) — audit trail |
| `priority` | source `Priority` field, `0` / `1` / `2` |
| `region_id` / `region` | `r-south` / `r-central` / `r-northeast` and its display name |
| `role` | `core` (the 3 large stands) or `satellite` |
| `dist_to_core_m` | distance from polygon centroid to its region's core edge (`0` for cores) |
| `area_acres` | acreage **as carried in the source layer** — authoritative |
| `area_acres_computed` | recomputed from geometry, equirectangular approx. (see below) |
| `imagery` / `mapping_method` / `source_file` / `target_year` | provenance, constant per feature |

`bg-drg-regions-2025.geojson` features additionally carry `polygon_count`,
`satellite_count`, `acres_total`, `acres_core`, `max_satellite_dist_m`, and a `bbox` covering
the region's core **and** its satellites — that bbox is the right extent to drive a
region-scoped map view.

## Accuracy note on computed area

`area_acres_computed` uses a local equirectangular projection and the shoelace formula, not a
geodesic or UTM computation (no GDAL/geopandas on the machine these were built on). It agrees
with the source `Acres` to **0.3 %** at worst (max delta 0.104 ac, on the 35.6 ac core) and to
~0.3 % on the 90.31 ac total. **Use `area_acres` for anything that reports numbers**;
`area_acres_computed` exists as a consistency check on the geometry.

## Spatial context

Tumamoc Hill; full dataset extent ~1045 × 1333 m, bbox
`-111.011955, 32.207069` → `-111.000863, 32.219126` (WGS84). Unrelated to and spatially
disjoint from the other datasets in this repo (`../catalinas-table-mountain-2017-2026/`,
`../2010-googlemap-by-hand/`), which are in the Santa Catalina Mountains.
