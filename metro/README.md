# 旧金山中心城区与金门湾连续地图

[城市清单](../metro.json)覆盖西经 122.490° 至 122.380°、北纬 37.735° 至 37.835° 的连续地理范围，连接金门大桥、渔人码头、九曲花街、轮渡大厦、市政广场以及金融区与附近住宅山丘共十三个精细片区。该范围含金门湾北岸和半岛的部分市区。

[来源档案](provenance.json) · [UE5 / Unity 清单](engine-manifest.json) · [高精度 3D Tiles](tileset.json) · [低精度 3D Tiles](tileset-low.json)

## 图层与坐标

采用 6 列 6 行瓦片，从西北角 `r0c0` 起编号。北侧瓦片延伸至金门大桥北桥头，其余各行采用较窄的纬度范围。每个建筑的完整轮廓按源类型、编号及质心分配给唯一瓦片，跨界建筑保留整栋。十三处重点模型只在中、高精度层叠加，以独立的 LoD2 及 LoD3 建筑取代已分配的城市背景轮廓。地标覆盖率按独立实体建筑计算，金门大桥等非建筑构筑物另计。城市背景和精细区的计数分开列于城市清单 `stats`，筛除及权属记录见来源档案。

各瓦片原点为自身 WGS84 中心，米制坐标 X 指东、Y 朝上、Z 指南。合并时按原点换算为城市 ENU，再按城市与瓦片每度经纬线米数之比对 X、Z 缩放。Y 使用 NAVD88 正高。UE5 与 Unity 的坐标转换和层级切换见引擎清单。3D Tiles 使用单一局部切平面，未作大地水准面改正，适用于可视化场景。

## 编译结果

| 图层 | 有效数量 |
| --- | ---: |
| 全城低模建筑 | 98,548 |
| 城市中高模背景建筑 | 97,012 |
| 十三区完整建筑轮廓 | 1,536 |
| 十三区 LoD2 建筑 | 1,390 |
| 独立 LoD3 建筑 | 132 |
| 非建筑精模（全跨度金门大桥、九曲花街、联合广场） | 3 |
| 全域有来源的 ≥100 米独立塔楼 | 100/100 |

十三个连续片区的源轮廓互不重复，建筑地标覆盖率为 132/1,536（8.59%），各精细区均超过 5%。全框内有效建筑覆盖率为 132/98,548（0.134%）。全域原始轮廓只筛除 8 个地下或隧道记录、1 个未核实地上体量的铁路车站记录。两个原带负层级或地铁站标签的实际地上入口根据真实照片与高度依据保留，筛除原因和覆盖权属可查来源档案。

| 重点片区 | 建筑轮廓 | 独立建筑 LoD3 | 建筑覆盖率 |
| --- | ---: | ---: | ---: |
| [civic-plaza](../civic-plaza/README.md) | 54 | 7 | 12.96% |
| [pier-39](../pier-39/README.md) | 42 | 3 | 7.14% |
| [ferry-building](../ferry-building/README.md) | 130 | 16 | 12.31% |
| [golden-gate-south](../golden-gate-south/README.md) | 112 | 6 | 5.36% |
| [salesforce-transbay](../salesforce-transbay/README.md) | 188 | 32 | 17.02% |
| [transamerica](../transamerica/README.md) | 205 | 13 | 6.34% |
| [lombard-street](../lombard-street/README.md) | 67 | 4 | 5.97% |
| [montgomery-market](../montgomery-market/README.md) | 195 | 17 | 8.72% |
| [yerba-buena](../yerba-buena/README.md) | 171 | 9 | 5.26% |
| [rincon-hill](../rincon-hill/README.md) | 38 | 6 | 15.79% |
| [union-square](../union-square/README.md) | 227 | 12 | 5.29% |
| [market-van-ness](../market-van-ness/README.md) | 70 | 5 | 7.14% |
| [russian-hill](../russian-hill/README.md) | 37 | 2 | 5.41% |

[百米塔楼完整清单](../tall-building-inventory.json)以 OSM/Overture 实体编号、独立塔部轮廓和 CVU / The Skyscraper Center 公开高度逐项核实。100 座塔楼均有独立的 LoD3 资产、唯一 `tallBuildingRank` 和建筑档案；共用同一裙房的实际独立塔楼保留其 `towerPartId`，裙房几何及原始轮廓仅计一次。15 组疑似错标高度经过实际资料或 USGS 地面归一化点云复核，12 个相关高度参考更新至城市来源档案。Sutro Tower 和桥梁支承结构作为非建筑，不占用塔楼建筑名额。各区 `building/` 保留独立的照片观察、尺度、材质、灯光及 SHA-256。未独立确认的照片 AGL 未标为已证实低空航拍。

有效批量高度来源为 83,054 个 OSM 高度或楼层、12,576 个独立资料参考、2,918 个类型和尺寸估计。旧金山专用背景样式校准 2,506 个无直接高度资料的住宅、附属房等类型估高，保留有源高度值及 57 个实际 OSM 外墙颜色标签。依据旧金山规划局 [General Plan 的城市形态](https://generalplan.sfplanning.org/I5_Urban_Design.htm)、[Parkside 历史背景说明](https://archives.sfplanning.org/documents/4976-parkside-statement%20march%202008.pdf) 与 [Sunset 建筑摄影调研](https://sfplanning.s3.amazonaws.com/default/files/Preservation/sunset_survey/PicturesquePeriodRevivalHD.pdf)，采用浅色灰泥、木饰面、淡彩、石材、砖及玻璃色调保持本地城市特征；未知单栋配色为类型近似。33 个具有明确 OSM 斜顶类型及适合平面条件的建筑生成真实坡屋面，总高取源值，屋面起伏为估算。没有足够记录的屋顶保留简单体量。

整城共 179 个背景 GLB、5,732,486 个三角面、374,483,208 字节（约 357.14 MiB），300 组相邻地形及水面接缝实测最大差为 0.0675 毫米。UE5/Unity 与静态高精度 3D Tiles 保留全部 135 地标；340 个最终引用 GLB 逐文件 SHA-256 校验通过。

[编码对比档案](encoding-audit.json)记录 46 个非空背景建筑 GLB 的 6,910,829 个顶点色改用 [glTF 2.0 标准](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) `COLOR_0` normalized RGBA8。实际逐数组验证位置、法线、UV 与索引字节完全一致，RGB 最大线性误差 0.001953602，建筑背景节省 55,285,860 字节。36 片道路改用连续共顶点条带并校正朝上绕序，最小采样点间距从 3.0 米改为 3.5 米，14 米地面插值间隔及 16,762 条原始道路源中心线保留，另节省 11,261,104 字节。全部城市发布文件合计约 0.938 GB。

## 数据和精度

- [OpenStreetMap](https://www.openstreetmap.org/copyright)，ODbL 1.0，来源 [BBBike 旧金山快照](https://download.bbbike.org/osm/bbbike/SanFrancisco/SanFrancisco.osm.pbf)；[Overture Maps 2026-12-16.0](https://docs.overturemaps.org/attribution/) 和 [DataSF 城市建筑轮廓](https://data.sfgov.org/api/views/ynuv-fyni.json) 补足真实的缺失轮廓。原始全城合并矢量包含 98,557 个候选轮廓、16,762 段道路中心线及 73 个水体轮廓，保留真实来源编号。采用与各精细片区相同的源记录，逐条核对实际有效轮廓和编译计数。低于 0.1 m² 的轮廓，以及原批量编译器判定地下位置或未测量轨道车站的记录等，按规则筛除并留档。
- [Overture Maps](https://docs.overturemaps.org/attribution/) 的 USGS Lidar 和 Microsoft ML Buildings 补充 11,443 个不带直接高度或楼层的 OSM 建筑高度参考值。源体块交并比不低于 0.80，Microsoft ML 置信度不低于 0.80，非唯一编号未采用。原始数值、GERS 编号、源署名和筛选原因均可由准备脚本再现。各重点区的建筑实测、照片核对和样式参考优先。其他建筑高度根据真实足迹尺寸和用途估算。城市外围低模为简化体块，照片考证仅适用于独立地标及所注明的街坊。
- [USGS 3DEP 1 米裸地 DEM](https://www.usgs.gov/3d-elevation-program) 为地形主源。2023 年采样的 CA_SanFrancisco_B23 地面栅格用 2018 年 1 米数据填补缺测，剩余海上缺测以 USGS 1/3 角秒产品填补。城市格网 1909 × 2167、间距约 5.1 米，范围含外侧采样缓冲；十三个精细区保持约 1.02 米源格网，在 160,936 个共有格心处，DEM、ground 和土地覆盖逐格完全一致。陡坡处细格与市区粗格之间存在插值差异，城市模式采用统一地面。码头行走面缺测区域根据 OSM 码头轮廓和附近典型标高估算。[ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221) 提供土地覆盖分类。地形和水面均保留真实 OSM 边界。
- [NOAA 9414290](https://api.tidesandcurrents.noaa.gov/mdapi/prod/webapi/stations/9414290/datums.json?units=metric) 的历史平均潮位换算为 NAVD88 +0.969 m。连通海湾和低潮位碎片统一此显示值。与海湾分离的高地水面按各原始水体内部的裸地栅格中位数估计独立平面，水位未实测。来源档案 `waterBodies` 保存逐体原始几何 SHA-256、采样数量、四分位数和判定方法。水下封闭模型、海水缺测栅格及裙边仅用于渲染，无法代表实测水深。
- 金门大桥全桥同享一套高程控制。[USGS 3DEP 点云分类规范](https://www.usgs.gov/ngp-standards-and-specifications/lidar-base-specification-tables) 中桥面 Class 17 的 3,191 个 2023 B23 点云样本按 0.0005° 纬带取中位数，形成 50 个测点，由 OSM 车道中心线横向定位。城市与重点区相同道路标识使用相同控制点插值，拱跨、塔身与悬索按金门大桥的实拍和工程尺度建模。其余一般道路和未专项测量的桥梁采用批量编译器地表或桥面估算。[地标与实拍来源](../golden-gate-south/building/index.json)。

- 九曲花街使用真实 OSM way/402111597 曲线与 USGS 1 米地面栅格的 157 个中心及两侧采样点，长度约 195.632 米、道路中心高程下降约 32.825 米。侧向采样为地面估计而非实测路缘。程序生成红砖材质与真实宽度 3.9 米的道路条带，两档城市地形沿该条道路范围统一约束至路面下 0.15 米，周边山丘继续使用实测地形。本次重编的红砖道路几何与前一版逐字节一致。157 个控制点的实际路面与地基相差 0.15 米，最大误差 0.000015 米；没有测点被地形覆盖。金门大桥全部 50 个源高度控制点保留，49 个处于已映射车道范围内，重编前后的桥面最大高度误差均为 0.09001 米，余一测点位于 OSM 车道末端外、用于接端插值。城市驾驶入口读取该完整弯道轨迹。

## 复建

从仓库根目录使用安装了 NumPy、Shapely ≥ 2.1、osmium、PyArrow、Rasterio 的 Python 环境。先备齐十三区的模型、清单、地标登记与建筑档案，按各区 README 生成所有真实百米塔。源快照 URL 可能滚动，应使用与来源档案相同的本地缓存，或重新审核新快照。各区的配套脚本负责桥面高程文件及地标资产。

```sh
python3 pipeline/prepare_san_francisco_osm.py --fetch --metro --publish-inventories
python3 pipeline/prepare_san_francisco_extensions.py
python3 pipeline/prepare_san_francisco_extensions.py --tall-parts
python3 pipeline/prepare_san_francisco_raster.py --district all
python3 pipeline/build_overseas_metro.py --city san-francisco --jobs 6
python3 pipeline/build_overseas_metro.py --city san-francisco --verify
npm run provenance:sync
npm run catalog:sync
npm run export:engines
npm run validate
```

`--verify` 无需原始数据。它逐一读取交付的 GLB，校验字节数、SHA-256、顶点、索引、法线、共享材质引用及水面标高，核对所有相邻瓦片的低/低、中/中、低/中、中/低，以及水面边界。容许模型几何接缝差为 1 毫米。此误差衡量序列化后的几何连续性，地图测绘精度取决于真实数据源和模型简化程度。
