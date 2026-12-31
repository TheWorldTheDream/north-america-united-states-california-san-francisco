# Transamerica and the northern Financial District

The district includes the redwood grove behind 600 Montgomery, the north side of the California Street skyline and the eastern edge of Chinatown. WGS84 bounds are `[-122.4055, 37.792, -122.3995, 37.7963]`. Coordinates are local metres, east / up / south, with NAVD88 elevations. Grades vary from 3.00 to 31.23 m. There are 104 road ribbons and no mapped surface water in this block.

The low layer retains **205** complete footprints selected by centroid. The high view combines 192 background buildings with 13 independently identified towers, one replacement per source polygon. This covers all 13 entries from the city’s 100 m inventory in this block and exceeds the 11 required by the 5% rule. See the [registry](landmarks/registry.json) for rank, OSM ID and anchor, the [building ledger](building/index.json) for SHA-256 digests and each individual dossier for the evidence behind the geometry.

## What was checked

- The [Pyramid dossier](building/transamerica-pyramid.json) records nine views, including the elevated 555 California view, a close-up of the window reveals and night lighting. [NASA’s historical drawing](https://ntrs.nasa.gov/api/citations/19730005703/downloads/19730005703.pdf#page=18) informed the taper, corner framing and spire. The [ASCE renovation account](https://www.asce.org/publications-and-news/civil-engineering-source/article/2024/10/28/san-franciscos-iconic-transamerica-pyramid-completes-massive-renovation/) and [lighting designer](https://lobsintl.com/project/transamerica-pyramid-center/) informed the service wings and internally lit cap. The 31,622 class 1 returns within the outline peak at 259.66 m above the centroid grade. The modeled top is 260 m. Arcade braces, recessed precast bays, ribbed spire and service fins are geometry.
- Other distinct profiles include the stepped roof plates of One Embarcadero Center, the paired towers and enclosed bridges at 345 California, the faceted bronze curtain wall of 555 California and the curved bays, street arches and mansard of 580 California. Photographs were inspected as evidence only. Camera heights remain unconfirmed unless recorded. Window spacing, lighting schedules, decorative figures and planting are approximate.
- Two published values differ substantially from the 2023 point cloud. [Two Transamerica Plaza](https://www.skyscrapercenter.com/building/two-transamerica-plaza/32343) uses 110.3 m and 20 floors, corroborated for height by the [owner](https://www.shvo.com/portfolio/transamerica-pyramid-center/). OSM gives 74 m and 19 floors. The highest sampled return is 79.90 m above grade. [Hilton Financial District](https://www.skyscrapercenter.com/building/san-francisco-hilton-hotel-financial-district/17634) uses 111.3 m and 30 floors. OSM gives 111 m and 32 floors. The highest sampled return is 95.29 m. These discrepancies remain unresolved. Class 1 includes unclassified objects and may miss narrow roof structures.
- The 130 OSM heights include estimates from levels. The other 75 use documented values or proxies including 17 untagged buildings estimated at the 85th percentile of inset LiDAR returns. The small bakery kiosk uses a single-storey estimate consistent with one return. Low-rise brick and stone are library proxies. Archetype names describe the render material family and do not establish actual occupancy.

## Sources and rebuild

[Footprint inventory](building/references/footprint-inventory.json) records the SHA-256 of the archived extract, with 204 OSM records via BBBike (26 December 2026, ODbL) and one supplemental Overture footprint (release 2026-12-16.0). See [terrain hashes](building/references/terrain-source.json) for USGS 3DEP B23 1 m ground and ESA WorldCover 2021 v200, [point-cloud hashes](building/references/lidar-source.json) for the 2023 B23 acquisition, and [manifest](manifest.json) for full attribution. Restore the matching cached sources when rolling URLs change.

Run at the repository root with the geospatial dependencies installed. The reviewed building dossiers and city tower inventory are inputs. The first and third commands rebuild shared city source caches.

```sh
python3 pipeline/prepare_san_francisco_osm.py --fetch --metro
python3 pipeline/prepare_san_francisco_extensions.py --slug transamerica
python3 pipeline/prepare_san_francisco_extensions.py --tall-parts
python3 pipeline/prepare_san_francisco_raster.py --district transamerica --lidar-support
python3 pipeline/build_san_francisco_transamerica.py --all
region=north-america/united-states/california/san-francisco/transamerica
npm run provenance:sync -- --region-dir "$region"
npm run export:engines -- --region-dir "$region"
npm run validate -- "$region"
```

Use [engine-manifest.json](engine-manifest.json) for Unity metres and UE5 centimetres or [tileset.json](tileset.json) for OGC 3D Tiles 1.1. The default camera is northeast of the district to see the spire and the transfer truss together.
