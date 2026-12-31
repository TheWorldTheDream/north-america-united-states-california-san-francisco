# 旧金山 · Salesforce 与 Transbay 金融区

本区块覆盖经纬度 `[-122.3995, 37.785, -122.392, 37.792]` 的城市核心连续范围，北接渡轮大厦区块。完整建筑候选为 188 个，来自冻结的 OpenStreetMap（187 个）和 Overture（1 个）数据。经逐栋审计，范围内确认高度 100 米及以上的 31 座独立塔楼均已完成 LoD3 精模，另有一座 Salesforce 交通中心及空中公园精模。LoD1 保留全部 188 个完整源轮廓，LoD2 为 154 个源轮廓，34 个源轮廓由精模替换。独立地标覆盖率为 32/188（17.02%）。

One Rincon Hill 与 The Harrison 是两个有各自真实建筑部件的独立塔楼，使用同一个 OSM 父级地块。101 Second Street 是一座由四个 OSM 相连体量组成的建筑，四层玻璃中庭的约 20.3 m 高程由 USGS 点云与业主资料核对。以上均按真实物理建筑计数。

32 座独立档案见 [building/index.json](building/index.json)，照片观察、作者与使用条件见各个 `building/<slug>.json`。原图仅用于核对建筑形制和可见材料，区域资产采用原创三维几何与共享 PBR 材质。照片中若没有明确的 AGL 高度记载，则写为未知。Salesforce Tower 2022 年塔冠俯视照片 EXIF 提供的是海拔 377.7 米，不能据此认定为低空 100 米以内摄影。其他高位参考包括空中公园、Salesforce Tower 楼内和 Twin Peaks。

## 基础数据与高程

- © OpenStreetMap contributors（ODbL-1.0）/ BBBike，快照 2026-12-26T00:00:00Z，SHA-256 `a6ba5f921ff87542eaca87cc3b676e374aaf9c67bbbd88e82895a94c6d03db7e`。
- Overture Maps Buildings 2026-12-16.0（ODbL-1.0），按照与 OSM 重叠程度进行去重。实际选取规则、稳定源 ID 与轮廓哈希在 [footprint-inventory.json](building/references/footprint-inventory.json)。
- USGS 3DEP 1 m 裸地高程采用 NAVD88 正高，所有模型以相同高程基准 ENU Y-up 米制落地；海面参考高程 0.969 m NAVD88。本区存在实际坡度，完整保留 DEM；点云外轮廓只用于核对高楼屋顶、冠部和塔身剖面。
- ESA WorldCover 2021 v200（CC BY 4.0），用于地表材质分配。
- Salesforce 交通中心 OSM 建筑标签为负一层（实际建筑亦含地下铁路层）。经建筑师照片、地面街道与屋面公园核对，使用有依据的地上建筑覆写，保留整个真实主体轮廓。空中公园顶层步行路线、草坪、采光顶、实际穿街通道为 OSM 几何所示；个别树木及铺装细节为照片引导的近似重建。公开建筑师资料提供屋面高度 70 英尺，此处建模为 21.336 m。
- 建筑高度采用 CVU/CTBUH 公布建筑顶高及工程设计资料。实测点云高度可能包括设备、天线及相邻构件。以每座档案中的实际来源和计量口径为准。Central Plaza（way/159280395）按 CVU 建筑顶高 96.9 m 修正，The Metropolitan（way/945361247）按 OSM 部件标记与 3DEP 屋顶回波修正为 85 m；两座均保留完整背景轮廓。原始快照存放在 ignored `raw-sources/` 中。

## 重建

从项目根目录执行下列命令。Python 需要 NumPy、Shapely 和 osmium，并使用冻结的原始数据。

```bash
python3 pipeline/prepare_san_francisco_osm.py --fetch --metro
python3 pipeline/prepare_san_francisco_extensions.py --slug salesforce-transbay
python3 pipeline/prepare_san_francisco_raster.py --district salesforce-transbay
python3 pipeline/build_san_francisco_salesforce_core.py
python3 pipeline/build_san_francisco_salesforce_eight.py
python3 pipeline/build_sf_transbay_north.py
python3 pipeline/build_sf_transbay_south_landmarks.py
python3 pipeline/configure_sf_transbay_south_landmarks.py
python3 pipeline/finalize_san_francisco_salesforce_core.py
python3 pipeline/finalize_san_francisco_salesforce_eight.py
python3 pipeline/assemble_san_francisco_salesforce_transbay.py
python3 pipeline/build_region.py \
  --region-dir north-america/united-states/california/san-francisco/salesforce-transbay \
  --osm-zip raw-sources/san-francisco/salesforce-transbay/osm/salesforce-transbay.zip \
  --dem-json raw-sources/san-francisco/salesforce-transbay/raster/dem.json \
  --ground-json raw-sources/san-francisco/salesforce-transbay/raster/ground.json \
  --landcover-json raw-sources/san-francisco/salesforce-transbay/raster/landcover.json
npm run provenance:sync -- --region-dir north-america/united-states/california/san-francisco/salesforce-transbay
npm run export:engines -- --region-dir north-america/united-states/california/san-francisco/salesforce-transbay
npm run validate -- north-america/united-states/california/san-francisco/salesforce-transbay
```

UE5、Unity 和 OGC 3D Tiles 1.1 清单均处于区块根目录。
