# 旧金山中心城区与金门湾连续地图

[城市清单](../metro.json)覆盖西经 122.490° 至 122.380°、北纬 37.735° 至 37.835° 的连续地理范围，连接金门大桥、渔人码头、市政广场和轮渡大厦四个精细片区。该范围含金门湾北岸和半岛的部分市区。

[来源档案](provenance.json) · [UE5 / Unity 清单](engine-manifest.json) · [高精度 3D Tiles](tileset.json) · [低精度 3D Tiles](tileset-low.json)

## 图层与坐标

采用 6 列 6 行瓦片，从西北角 `r0c0` 起编号。北侧瓦片延伸至金门大桥北桥头，其余各行采用较窄的纬度范围。每个建筑的完整轮廓按源类型、编号及质心分配给唯一瓦片，跨界建筑保留整栋。四处重点模型只在中、高精度层叠加，以独立的 LoD2 及 LoD3 建筑取代已分配的城市背景轮廓。地标覆盖率按独立实体建筑计算，金门大桥等非建筑构筑物另计。城市背景和精细区的计数分开列于城市清单 `stats`，筛除及权属记录见来源档案。

各瓦片原点为自身 WGS84 中心，米制坐标 X 指东、Y 朝上、Z 指南。合并时按原点换算为城市 ENU，再按城市与瓦片每度经纬线米数之比对 X、Z 缩放。Y 使用 NAVD88 正高。UE5 与 Unity 的坐标转换和层级切换见引擎清单。3D Tiles 使用单一局部切平面，未作大地水准面改正，适用于可视化场景。

## 编译结果

| 图层 | 有效数量 |
| --- | ---: |
| 全城低模建筑 | 98,546 |
| 城市中高模背景建筑 | 98,208 |
| 四区建筑轮廓 | 338 |
| 四区 LoD2 建筑 | 300 |
| 独立 LoD3 建筑 | 24 |
| 全跨度 LoD3 金门大桥 | 1 |

四区原始轮廓互不重复，建筑地标覆盖率为 24/338（7.10%），各区均超过 5%。全域背景共筛除 9 个地下或隧道记录、2 个未测高度的铁路车站记录。11 个记录均有原始来源档案及筛除原因。有效高度来源为 83,240 个 OSM 高度或楼层、12,349 个独立资料参考、2,957 个类型和尺寸估计。模型共 177 个背景 GLB、5,571,429 个三角面、426,540,468 字节（约 406.78 MiB），最大单个 GLB 为 15,682,548 字节。对 300 组相邻地形及水面接缝的实测最大差为 0.0675 毫米。

## 数据和精度

- [OpenStreetMap](https://www.openstreetmap.org/copyright)，ODbL 1.0，来源 [BBBike 旧金山快照](https://download.bbbike.org/osm/bbbike/SanFrancisco/SanFrancisco.osm.pbf)；[Overture Maps 2026-12-16.0](https://docs.overturemaps.org/attribution/) 和 [DataSF 城市建筑轮廓](https://data.sfgov.org/api/views/ynuv-fyni.json) 补足真实的缺失轮廓。原始全城合并矢量包含 98,557 个候选轮廓、16,762 段道路中心线及 73 个水体轮廓，保留真实来源编号。采用与各精细片区相同的源记录，逐条核对实际有效轮廓和编译计数。低于 0.1 m² 的轮廓，以及原批量编译器判定地下位置或未测量轨道车站的记录等，按规则筛除并留档。
- [Overture Maps](https://docs.overturemaps.org/attribution/) 的 USGS Lidar 和 Microsoft ML Buildings 补充 11,443 个不带直接高度或楼层的 OSM 建筑高度参考值。源体块交并比不低于 0.80，Microsoft ML 置信度不低于 0.80，非唯一编号未采用。原始数值、GERS 编号、源署名和筛选原因均可由准备脚本再现。各重点区的建筑实测、照片核对和样式参考优先。其他建筑高度根据真实足迹尺寸和用途估算。城市外围低模为简化体块，照片考证仅适用于独立地标及所注明的街坊。
- [USGS 3DEP 1 米裸地 DEM](https://www.usgs.gov/3d-elevation-program) 为地形主源。2023 年采样的 CA_SanFrancisco_B23 地面栅格用 2018 年 1 米数据填补缺测，剩余海上缺测以 USGS 1/3 角秒产品填补。城市格网 1909 × 2167、间距约 5.1 米，范围含外侧采样缓冲；四区保持约 1.02 米源格网，在 76,382 个共有格心处数值完全相同。陡坡处细格与市区粗格之间存在插值差异，城市模式采用统一地面。码头行走面缺测区域根据 OSM 码头轮廓和附近典型标高估算。[ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221) 提供土地覆盖分类。地形和水面均保留真实 OSM 边界。
- [NOAA 9414290](https://api.tidesandcurrents.noaa.gov/mdapi/prod/webapi/stations/9414290/datums.json?units=metric) 的历史平均潮位换算为 NAVD88 +0.969 m。连通海湾和低潮位碎片统一此显示值。与海湾分离的高地水面按各原始水体内部的裸地栅格中位数估计独立平面，水位未实测。来源档案 `waterBodies` 保存逐体原始几何 SHA-256、采样数量、四分位数和判定方法。水下封闭模型、海水缺测栅格及裙边仅用于渲染，无法代表实测水深。
- 金门大桥全桥同享一套高程控制。[USGS 3DEP 点云分类规范](https://www.usgs.gov/ngp-standards-and-specifications/lidar-base-specification-tables) 中桥面 Class 17 的 3,191 个 2023 B23 点云样本按 0.0005° 纬带取中位数，形成 50 个测点，由 OSM 车道中心线横向定位。城市与重点区相同道路标识使用相同控制点插值，拱跨、塔身与悬索按金门大桥的实拍和工程尺度建模。其余一般道路和未专项测量的桥梁采用批量编译器地表或桥面估算。[地标与实拍来源](../golden-gate-south/building/index.json)。

## 复建

从仓库根目录使用安装了 NumPy、Shapely ≥ 2.1、osmium、PyArrow、Rasterio 的 Python 环境。先备齐四区的模型、清单、地标登记与建筑档案。源快照 URL 可能滚动，应使用与来源档案相同的本地缓存，或重新审核新快照。各区的配套脚本负责桥面高程文件及地标资产。

```sh
python3 pipeline/prepare_san_francisco_osm.py --fetch --metro --publish-inventories
python3 pipeline/prepare_san_francisco_raster.py --district all
python3 pipeline/build_overseas_metro.py --city san-francisco --jobs 6
python3 pipeline/build_overseas_metro.py --city san-francisco --verify
npm run provenance:sync
npm run catalog:sync
npm run export:engines
npm run validate
```

`--verify` 无需原始数据。它逐一读取交付的 GLB，校验字节数、SHA-256、顶点、索引、法线、共享材质引用及水面标高，核对所有相邻瓦片的低/低、中/中、低/中、中/低，以及水面边界。容许模型几何接缝差为 1 毫米。此误差衡量序列化后的几何连续性，地图测绘精度取决于真实数据源和模型简化程度。
