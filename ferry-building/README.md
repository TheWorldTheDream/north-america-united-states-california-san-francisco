# 旧金山 · 渡轮大厦与内河码头金融区

本区块为 San Francisco County（FIPS `06075`）的实际街区，边界 `[-122.3995, 37.792, -122.388, 37.7986]`，完整覆盖渡轮大厦、Embarcadero 金融区、历史铁路总部及相邻码头。约 1.01 × 0.73 km。坐标采用 WGS84 / ENU Y-up，垂直基准 NAVD88。区块外的实体由旧金山整城背景负责，不能将此示范区的精模比例视为全城比例。

## 来源与保留的足迹

- BBBike 旧金山 OSM 快照 2026-12-26T00:00:00Z（ODbL-1.0），Overture 2026-12-16.0（ODbL-1.0 的 Microsoft ML 建筑子集），以及 DataSF 2010 历史建筑足迹补充（PDDL-1.0）。输入归档 130 个独立候选轮廓（119 OSM、1 Overture、10 DataSF），逐个源 ID、重复合并关系、原始数据哈希及保留规则记录于 `building/references/footprint-inventory.json`。LoD1 保留全部 130、LoD2 保留 115，16 座独立精模替换 15 个真实 OSM 建筑轮廓，精模比例 12.31%。One Market Plaza 的 Spear 与 Steuart 塔共享一个原始母轮廓，分别按独立建筑分部建模；六层共同裙房仅生成一次。历史 DataSF 的低于 0.1 m 的几何及小型附属轮廓仍保留，按公开数据高度建模，不计为精模。
- USGS 3DEP 1 m 裸地 DEM（公有领域）及 ESA WorldCover 2021 v200（CC BY 4.0）。2023 年供应的 San Francisco B23 USGS 数据优先，缺失位置用 2018 年来源补充，NAVD88/原生 1 m 采样后连续地形范围约 −2.4–8.2 m。水位 0.969 m 为 NOAA 参考海平面高程，并非实时潮位。码头平台缺失高程经 OSM 分类和局部甲板数据估计。
- 地标模型通过独立真实建筑轮廓校准。Hyatt 与三座 Embarcadero Center 办公楼按实际 OSM `building:part` 的各层平面联合建模，严格保留楔形及不同高度的阶梯冠；101 California 使用实际圆柱塔楼及裙房轮廓。渡轮大厦采用 659 英尺长端面、钟塔公开尺寸资料的公开出处及实际各级塔楼 OSM 部件；NPS 记录钟塔 235 英尺，业主和国会图书馆 245 英尺，本模型采用后者 74.676 m。Southern Pacific 与 Audiffred 根据许可照片/公开历史资料复建，未取到实测建筑本体高度的参数明确记录为估计。
- 开放照片来源包括 Wikimedia Commons 的 Bay Bridge 高位滨海图、Embarcadero 高位实拍、Ken Lund 的 Southern Pacific 照片及美国国会图书馆 Highsmith 近景。各精模同时逐栋目视核对 CTBUH、Portman 设计方与 NoeHill 历史建筑外景，专业照片仅用于建筑事实参考，全部照片像素均未经分发或贴图。新增塔楼采用 CVU 专业建筑照片逐栋实际目视核对；Wikimedia 开放照片下载本轮受到 429 限流，使用已保存的 Bay Bridge 开放高位照片核对 One Market Plaza 双塔，原像素均未复制至模型。实际拍摄 AGL 未独立确认，不能标为已验证低于100m的航拍。低空场景的模拟航线在湾面上方约84m。
- 全部高度/楼层数、照片出处、材质和灯光说明见 `building/` 档案。三座 EC 楼有公开资料记录的季节性建筑轮廓灯（约17,000盏覆盖四座楼），模型采用可调暖灯细条表示各级转角与顶部轮廓。窗口发光及其余灯具位置为外观近似。

## 可复建精模与输出

渡轮大厦、旧金山凯悦酒店、Two/Three/Four Embarcadero Center、101 California、Southern Pacific Building 和 Audiffred Building 保留原精模；补建 Spear Tower、Steuart Tower、50 California、100 Pine Center、One California、One Maritime Plaza、388 Market 和 150 California，完整覆盖本区公开资料确认的 12 座 ≥100 米独立塔楼。新增八座依据真实建筑分部、CVU 的尺度与实际相片逐栋生成有凹入玻璃、三维窗梃的立面。One Maritime Plaza 的外露多层 X 支撑和抬高广场、388 Market 的圆角楔形红色石材与上部住宅阳台、150 California 的退台与屋顶尖杆，以及双塔、竖肋和水平层带的不同结构均在模型中表达。全部建筑模型按独立来源记录在 building/。背景模型仍使用确定性材质原型，未将类别推断据为实测建筑用途。模型均使用真实 ENU 米制平面及地基裙脚。

在部署准备好的 NumPy、Shapely 2.2、osmium、rasterio Python 环境下运行（地形共享依赖安装方式参见 `pipeline/prepare_san_francisco_raster.py`）。原始许可数据无需提交至 Git。

```sh
python3 pipeline/prepare_san_francisco_osm.py --fetch --metro --publish-inventories
python3 pipeline/prepare_san_francisco_extensions.py
python3 pipeline/prepare_san_francisco_extensions.py --tall-parts
python3 pipeline/prepare_san_francisco_raster.py --district ferry-building
python3 pipeline/build_san_francisco_ferry_landmarks.py
python3 pipeline/scout_building_references.py --region-dir north-america/united-states/california/san-francisco/ferry-building --osm-zip raw-sources/san-francisco/ferry-building/osm/ferry-building.zip
python3 pipeline/finalize_san_francisco_ferry_references.py
python3 pipeline/build_san_francisco_ferry_towers.py
python3 pipeline/build_region.py --region-dir north-america/united-states/california/san-francisco/ferry-building --osm-zip raw-sources/san-francisco/ferry-building/osm/ferry-building.zip --dem-json raw-sources/san-francisco/ferry-building/raster/dem.json --ground-json raw-sources/san-francisco/ferry-building/raster/ground.json --landcover-json raw-sources/san-francisco/ferry-building/raster/landcover.json
npm run provenance:sync -- --region-dir north-america/united-states/california/san-francisco/ferry-building
npm run export:engines -- --region-dir north-america/united-states/california/san-francisco/ferry-building
npm run validate -- north-america/united-states/california/san-francisco/ferry-building
```

展现入口 `viewer.html?region=north-america/united-states/california/san-francisco/ferry-building&lod=high`。支持三档 LOD、四种灯光和地图、步行、驾车、低空飞行及水上观景模式。
