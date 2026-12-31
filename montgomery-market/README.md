# 旧金山蒙哥马利街与市场街 · Montgomery–Market Financial District

San Francisco County, California (06075) · WGS84 extent `-122.4055,37.7875,-122.3995,37.792`.

A continuous Financial District block centered on Montgomery Street, Market Street, Kearny Street and Sansome Street. The block preserves all 195 independent physical building outlines selected by centroid from the frozen city OSM archive, with 143 clipped road ways and no sourced open water. The 17 verified 100 m+ towers are individually reconstructed as LoD3 shells using explicitly observed features. The adjacent 555 Market Street has a separately verified 94.8 m architectural height and remains in the background geometry. [CVU / Skyscraper Center](https://www.skyscrapercenter.com/building/555-market-street/32341). Their exact rankings are recorded in the city tower inventory and each registry entry.

## 地理来源与质量检查

- [Footprint inventory](building/references/footprint-inventory.json): all 195 OSM candidates, exact source identifiers, geometry hashes, and reproducible geographic selection. OSM ODbL, frozen source archive and attribution recorded in [source-lineage.json](building/references/source-lineage.json).
- [USGS LiDAR EPT](https://s3-us-west-2.amazonaws.com/usgs-lidar-public/CA_SanFrancisco_1_B23/ept.json) classification 1 returns and USGS 1m bare-earth NAVD88 terrain. Each tall building dossier records its near-footprint LiDAR elevation percentiles, point counts, roof profile assumptions, independently published architectural height, exact source footprint and separate modeled peak. Noisy classification 7/18 is excluded. The underlying DEM is combined with ESA WorldCover 2021 landcover.
- 106 source building-part features correspond to nine parent footprints (parts are not counted as extra buildings). The source-tagged components for the Russ Building and 333 Bush Street enable the actual stepped volume and crown to be retained. The independent source of the architectural height remains distinguished from LiDAR roof-return estimates.
- 17 independent actual towers are audited by building name and source rank. Fifteen buildings have independently viewed Commons photographs with authors and licenses verified against the Commons metadata API; four additional photographs per building were individually reviewed for 33 New Montgomery and 71 Stevenson Street from CTBUH. Protected photographs are reference-only and never redistributed or embedded in GLBs. Elevated roof photos have no calibrated camera heights; no verified ≤100m AGL photographic claim is made.
- 195 LoD1, 178 nonoverlapping LoD2 and 17 separate LoD3 buildings (8.72% physical density). Each LoD3 includes independently modeled façade apertures, real architectural relief, recessed glazing, observed materials, actual foundation pivots and geometry. The 17 LoD3 files range from 26,072 to 99,750 triangles. Nine originally lighter tower assets have independently modeled continuous metallic sashes, actual ribbon-window divisions, projecting stone sill profiles and photographed roof/crown details. In particular the rounded 88 Kearny corner cap follows the location of the highest interior 3DEP samples, the arched 33 New Montgomery clock crown preserves its photographed adjoining faces, and 71 Stevenson retains its pitched roof ribs and gable ventilation grille. Narrow member dimensions are estimated from the published photographs. The eight previously conforming landmark GLBs retain their original SHA-256.

| City tower rank | Building | Architectural height |
| ---: | --- | ---: |
| 12 | [575 Market Street](building/575-market-street.json) | 174.7 m |
| 15 | [44 Montgomery Street](building/44-montgomery.json) | 172.3 m |
| 17 | [One Sansome Street](building/one-sansome-street.json) | 168.0 m |
| 20 | [McKesson Plaza](building/mckesson-plaza.json) | 161.2 m |
| 24 | [One Montgomery Tower](building/one-montgomery-tower.json) | 152.4 m |
| 25 | [333 Bush Street](building/333-bush-street.json) | 150.9 m |
| 40 | [Russ Building](building/russ-building.json) | 132.6 m |
| 54 | [595 Market Street](building/595-market-street.json) | 125.0 m |
| 56 | [101 Montgomery](building/101-montgomery.json) | 123.0 m |
| 65 | [33 New Montgomery](building/33-new-montgomery.json) | 116.5 m |
| 68 | [Shell Building](building/shell-building.json) | 115.2 m |
| 76 | [88 Kearny Street](building/88-kearny-street.json) | 110.6 m |
| 78 | [180 Montgomery Street](building/180-montgomery-street.json) | 109.8 m |
| 80 | [100 Montgomery Street](building/100-montgomery-street.json) | 108.5 m |
| 93 | [71 Stevenson Street](building/71-stevenson-street.json) | 103.0 m |
| 96 | [KPMG Building](building/kpmg-building.json) | 100.6 m |
| 99 | [225 Bush Street](building/225-bush-street.json) | 100.0 m |

Camera fly-through follows the Market Street corridor, with nominal 78–86m above-ground altitude at start/end; the centerline avoids all real building outlines by at least 16.23m. Each building focus camera has a separately selected line of sight through the 195 source building polygons and conservative source-tagged heights. The driving camera uses Montgomery Street (minimum clearance 7.06m); walking follows Market Street (12.45m). No water route is configured because no source channel or water polygon is present.

## 重建

After preparing the source archive, actual OSM building parts and 3DEP raster/point-cloud evidence:

```bash
REGION=north-america/united-states/california/san-francisco/montgomery-market
RAW=raw-sources/san-francisco/montgomery-market
python3 pipeline/build_sf_montgomery_market_landmarks.py
python3 pipeline/build_sf_montgomery_market_cameras.py
python3 pipeline/build_sf_montgomery_market.py
python3 pipeline/scout_building_references.py --region-dir "$REGION" --osm-zip "$RAW/osm/montgomery-market.zip"
python3 pipeline/build_sf_montgomery_market.py --styles
python3 pipeline/build_region.py --region-dir "$REGION" --osm-zip "$RAW/osm/montgomery-market.zip" \
  --dem-json "$RAW/raster/dem.json" --ground-json "$RAW/raster/ground.json" \
  --landcover-json "$RAW/raster/landcover.json"
npm run provenance:sync -- --region-dir "$REGION"
npm run export:engines -- --region-dir "$REGION"
npm run validate -- "$REGION"
```

All 17 independent SHA-256 architectural dossiers and the batch footprint provenance accompany the [Unity / UE5 descriptor](engine-manifest.json) and [OGC 3D Tiles 1.1 tileset](tileset.json). The region validator passed with a total GLB payload of 68.16 MiB after the photo-based refinement. Headless browser QA exercised all 17 landmark focus controls, the four night-light presets, three LODs, drone, drive and walk modes at 60 fps with zero reported console errors or warnings. Final source-based focus estimates found a clear centerline for all 17 camera viewpoints. The refined nine asset focus views and separate façade/crown close-ups were checked in headless Chrome with zero console errors or warnings. Task browser and local server were closed.
