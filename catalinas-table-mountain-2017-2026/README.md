# Catalinas — Table Mountain buffelgrass (2017 & 2026)

Hand-digitized buffelgrass (*Cenchrus ciliaris*) polygons in the Table Mountain
area of the Santa Catalina Mountains, near Pima Canyon, Tucson AZ.

Digitized 2026-06-22 from imagery of two epochs and exported from Google Earth
(`bg-2017-26.kmz`). Source colors (white = 2017, red = 2026) did not survive the
KMZ export, so provenance is recovered from the Google Earth style group each
placemark carried and is now stored explicitly per feature.

## Files
- `bg-2017-2026.geojson` — all 216 polygons, one FeatureCollection, CRS84 (lon/lat).

## Provenance model (important)
The two epochs are **additive, not a time series of the same features**:

- **`source_year: 2017`** (136 polygons, ~16.72 ac) — base distribution from 2017 imagery.
  Original KML style group `m_ylw-pushpin`.
- **`source_year: 2026`** (80 polygons, ~19.50 ac) — *additional* patches: expansions or
  newly-detected stands seen in the more recent imagery. Original style group `msn_ylw-pushpin`.

**The absence of a 2026 polygon does NOT mean a 2017 patch disappeared.** The 2026
set records only what was newly digitized; it is not a re-survey of the 2017 stands.
Each polygon is therefore kept as a **discrete record with its own provenance** — 2026
expansions are not merged into or dissolved against the 2017 patch they may have grown from.

## Per-feature properties
| property | meaning |
|---|---|
| `id` | `tm-<year>-<NNN>` stable identifier |
| `source_year` | `2017` or `2026` — imagery epoch / provenance |
| `provenance` | `base` (2017) or `addition` (2026) |
| `imagery` | source imagery label |
| `digitized` / `digitized_by` | `2026-06-22` / `aaryno` |
| `source_file` | `bg-2017-26.kmz` |
| `kml_style_group` | original Google Earth style group (audit trail) |
| `region` | `Santa Catalina Mtns — Table Mountain` |
| `area_acres` | polygon area (equirectangular approx.) |

## Spatial note
This dataset sits just north of the 2010 hand-digitized coverage in
`../2010-googlemap-by-hand/` (which maxes at ~lat 32.365); there is no meaningful
spatial overlap, so the datasets are kept separate rather than consolidated.
