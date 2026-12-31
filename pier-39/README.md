# 美国旧金山市 · 渔人码头 39 号码头

重点场景范围 `[-122.414, 37.807, -122.408, 37.812]`，覆盖 Pier 39 商业码头、Pier 41 客运码头、港池及 Embarcadero 北段。该边界用于重点场景制作，所在旧金山市县 FIPS 为 `06075`（[美国人口普查局](https://www.census.gov/quickfacts/table/PST045214/06075)）。

- 42 个有效建筑轮廓，来源为 39 个 OSM、1 个 Overture 与 2 个 DataSF 补充轮廓，保留小型附属建筑。3 座独立 LoD3 精模，5% 覆盖门槛为 3 座，实际 7.14%。
- 旧金山湾水族馆、Fog Harbor Fish House 所在建筑与 Pier 39 M 栋分别按真实轮廓、街景实拍及 USGS NAIP 正射影像制作。餐饮商户与同栋其他用途不重复计数。
- USGS 3DEP 1 m DTM 为原始地面基准，采用 NAVD88 米制高程。2023 年点云用于屋顶尺度推断。真实 OSM 固定码头及浮码头轮廓约束缺失甲板高度估计；海面参考 NOAA 9414290 的 0.969 m NAVD88 均值。
- 海面与码头水陆边界来自 OSM，客运航线由真实 ferry 中心线裁切。实际灯具、地面关系、屋顶和街景特征记录于 `building/`。光照为模拟效果，摄影离地高度未测。

## 复建

完整地理数据来源与 SHA-256 见 `manifest.json`、`building/references/footprint-inventory.json` 和 `building/index.json`。OSM 2026-12-26 快照、Overture 2026-12-16.0 和 DataSF 历史建筑补足需保留匹配缓存，若发布源更新，应重新核对轮廓与对应坐标。

本区块的 `building/references/style-overrides.json` 保留照片复核和点云推断尺度；自动 scout 可另行重新获取照片候选。需 Python 3.12、NumPy、Shapely 2.1+，地理预处理还需 osmium、PyArrow、rasterio 等相关依赖。复建时保留已审核的 registry 和样式记录。

```bash
p=north-america/united-states/california/san-francisco/pier-39
r=raw-sources/san-francisco/pier-39
python pipeline/prepare_san_francisco_osm.py --fetch --metro --publish-inventories
python pipeline/prepare_san_francisco_raster.py --district pier-39
python pipeline/build_san_francisco_pier39.py
python pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/pier-39.zip" --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run catalog:sync
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```

建模照片作者、许可、观察内容和未测参数见各自建筑档案与 `building/references/reviewed.json`。原始照片、点云、栅格与地理快照均未随区块资产分发。
