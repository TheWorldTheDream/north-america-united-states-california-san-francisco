# 旧金山 · 芳草地 / San Francisco — Yerba Buena

范围 `[-122.4065,37.7807,-122.3995,37.7875]`。完整原始清单 172 个轮廓，171 个地上有效建筑轮廓，其中 9 座有独立 LoD3 模型（5.26%，按全部原始清单计算为 5.23%）。一个停车轮廓 OSM way/256029752 标注 `layer=-1`，无独立地上建筑证据，保留来源记录但不建地上模型。Yerba Buena/Moscone 真实地面车站出入口则依据公开照片确认，并采用完全匹配的 Overture / USGS LiDAR 8.4 m 高度。全部有效足迹原始边界保留。

## 九座实际百米高楼

| 建筑 | 来源建筑高度（m） | 实景特征 |
|---|---:|---|
| Four Seasons Private Residences at 706 Mission | 155.5 | 浅色纵向竖肋、深色玻璃嵌条、菱形裙楼格栅 |
| St. Regis Museum Tower | 147.5 | 浅色预制网格及蓝绿色窗、玻璃顶部 |
| San Francisco Marriott Marquis | 132.9 | 层叠翼楼、石材竖肋及弧形玻璃 Jukebox 顶部 |
| 140 New Montgomery | 132.7 | Art Deco 浅色陶土石材感立面、窗间竖肋、上层退台及顶部塔尖 |
| 415 Natoma | 132.6 | 深色玻璃与金属竖肋、交叠退台及逐步收窄的上部斜面 |
| The Paramount | 127.4 | 中央高塔、阶梯形翼楼、水平阳台和伸出檐口 |
| Four Seasons Hotel & Residences | 121.3 | 不规则塔楼轮廓、蓝绿色玻璃网格及平屋顶 |
| Hyatt Regency Downtown SOMA | 114.0 | 斜向粉米色大体量、窄窗和顶部设备台 |
| InterContinental San Francisco | 103.6 | 蓝绿色玻璃幕墙、白色竖肋、退台裙楼 |

塔楼清单、排名、高度来源、实际 OSM tower part、原始数据 SHA-256、建筑特征与公开照片均逐座记录。未实测的窗格、冠部、屋顶细部等均有近似说明。415 Natoma 的 Commons 开放照片摄于施工期，完工形态另与施工方公开照片核对，只作事实参考；无外部照片像素进入三维资产。照片视点高度未知时如实记录。

相邻 Paramount 较低建筑 way/436648857 基于 USGS 3DEP 内缩 5 m 采样的中位值修正为 24.1 m，避免把相接塔楼的高程误用于低楼。

## 复建

来源 OSM / Overture 与 USGS 1 m 裸地、ESA WorldCover。NAVD88 正高，区域水位参数 0.969 m。完整出处和数据摘要见 [source-lineage.json](building/references/source-lineage.json)。

```sh
r=north-america/united-states/california/san-francisco/yerba-buena
raw=raw-sources/san-francisco/yerba-buena
python3 pipeline/build_sf_yerba_buena_metadata.py
python3 pipeline/build_sf_yerba_buena_landmarks.py
python3 pipeline/build_sf_yerba_buena_metadata.py --audit
python3 pipeline/scout_building_references.py --region-dir "$r" --osm-zip "$raw/osm/yerba-buena.zip"
python3 pipeline/build_sf_yerba_buena_metadata.py --styles
python3 pipeline/build_region.py --region-dir "$r" --osm-zip "$raw/osm/yerba-buena.zip" \
  --dem-json "$raw/raster/dem.json" --ground-json "$raw/raster/ground.json" --landcover-json "$raw/raster/landcover.json"
npm run provenance:sync -- --region-dir "$r"
npm run export:engines -- --region-dir "$r"
npm run validate -- "$r"
```

[照片参照](building/references/reviewed.json)、[建筑档案](building/index.json)、[UE5 / Unity](engine-manifest.json)、[OGC 3D Tiles 1.1](tileset.json)。
