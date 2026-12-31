# 旧金山市政广场 · Civic Center Plaza

本区块覆盖 WGS84 范围 `[-122.4214, 37.778, -122.4149, 37.7818]`。核心为市政厅前的广场、Van Ness Avenue、战争纪念建筑群、博物馆、中央图书馆及法院等实际地理要素。采用旧金山市县 FIPS 06075 作为上级行政标识，Civic Plaza 为开放世界分块名称。

| 资产 | 数量 |
| --- | ---: |
| 去重后真实建筑候选及 LoD1 | 54（45 OSM + 9 DataSF） |
| LoD2 | 47 |
| LoD3 真实建筑 | 7 |
| 精模占比 | 12.96% |
| 真实道路段 | 88 |
| 地面高程 | 12.574–28.681 m NAVD88 |
| 全部 GLB 文件 | 24.42 MiB |

## 建筑实景考证

- [旧金山市政厅](building/san-francisco-city-hall.json)，依据美国国会图书馆 HABS 记录、旧金山市政厅官方资料及实拍高位照片，采用 93.726 m 总高、86 英尺穹顶起拱直径、191 英尺起拱标高。重现花岗岩柱廊、四座凹入采光庭、屋顶铜皮、大型鼓座与镀金装饰。
- [战争纪念歌剧院](building/war-memorial-opera-house.json)及[退伍军人楼](building/war-memorial-veterans-building.json)，两座独立建筑依据城市文保档案、实拍照片与公共工程屋顶资料，均建有大尺度双柱、拱形凹窗、石阶与暗色金属屋盖。歌剧院另有较高的西部舞台设备塔。
- [亚洲艺术博物馆](building/asian-art-museum.json)，原中央图书馆，依据 2020 年 5 月的高位公开照片、2017 年地面照片和规划文件，建模连续拱窗及菱形格栅、暗灰斜屋面、实际不对称 L 形屋面、下沉大内庭、局部玻璃顶及右后侧成组屋面机电设备。Christopher Michel 的 2020 年参考照片 EXIF GPS 海拔 103 m，对应相机坐标处 USGS NAVD88 地面 16.448 m。名义离地约 86.55 m，按当地 MSL 至 NAVD88 +0.969 m 修正约 87.52 m，属于约计航拍高度，原始 EXIF 未经测绘校准。
- [旧金山中央图书馆](building/san-francisco-main-library.json)，依据图书馆及建筑师资料、Larkin Street 和 Market Street 实景照片，建模白色花岗岩、四个主立面大格栅玻璃开间、现代侧翼及直径约 18.29 m 的中庭采光结构。
- [比尔·格雷厄姆市政礼堂](building/bill-graham-civic-auditorium.json)，采用实际照片的三座大型拱形窗、门廊雨棚以及市政屋顶修缮文件证明的八角高屋面和四座机房。
- [厄尔·沃伦大厦](building/earl-warren-building.json)，依据 HABS 记录及实景照片，重建临 McAllister Street 的历史石材立面、连续拱窗、三座门洞。其北侧较现代的州办公楼保留为独立背景建筑。

[照片及来源记录](building/references/reviewed.json)列有作者、原始出处、许可证、可见地理与构造特征及高度证据。市政厅 2006 年航照和 2016 年高位夜景的确切拍摄高度未知。所有参考影像只作形体、材质和灯光位置观察，模型以独立几何制作；档案逐一记录比例估算部位及模型范围。

## GIS 数据与高程

- [完整轮廓清单](building/references/footprint-inventory.json)记录 OSM、Overture 和 DataSF 三源去重、原始标识和所有入选轮廓。BBBike OpenStreetMap 快照为 2026-12-26T00:00:00Z，SHA-256 `a6ba5f921ff87542eaca87cc3b676e374aaf9c67bbbd88e82895a94c6d03db7e`，ODbL 1.0。DataSF Building Footprints（PDDL 1.0）历史模型补入 9 个独立候选，包括小型构筑物和低矮平台。Overture 2026-12-16.0 的 47 个原始候选参与去重，没有额外入选。
- 区块按原建筑质心选择，保留跨越边界的完整真实轮廓。已按照源类型过滤纯建筑构件、屋面和地下记录，未额外剔除有效小型或低矮轮廓。实际编译 54 个，排除精模重叠 7 个。
- USGS 3DEP 1 m 裸地 DEM，垂直基准 NAVD88。由 1 m 栅格范围内的实测地面采样确定地标基座，[地形及矢量数据出典](building/references/source-lineage.json)包含输入哈希。ESA WorldCover 2021（CC BY 4.0）用于地表材质。
- 这里为内陆市政广场，不含真实水域或航道。共享地理模型保留海面参考高程 0.969 m NAVD88，但本区块无水面 GLB，也不提供巡船航路。
- 35 个建筑高度来自 OSM 原始标签，16 个来自公开测量或 DataSF 中位高度资料，余下 3 个使用类型估算。USGS 裸地不能推导建筑物高度。背景保留四种有本区依据的风貌原型，分别为现代/石材商务 26、公共建筑及低矮广场构筑物 13、教育 3、住宅与住宿 5。

## 交互核验

本地 Three.js/WebGPU 浏览器实际加载七座建筑、全域视图、昼夜模式、四种共享夜间 LED 模式、街区驾车与步行、广场低空巡飞。预设低空飞行全航程 101 点采样离地高度约 79–82 m。地标中心高程取 USGS 真实轮廓周边可用测点中位数，模型带 2.8 m 地下基础。地面路径取 OSM 实际街道路段并校核地形。

七座精模共 321,522 个三角面，均在单模型预算内。核验环境显示 60 FPS，无浏览器控制台错误或警告。建筑结构未达到测绘级 BIM 精度，屋顶细节、部分精确尺寸及未直接可见的构造依设计资料和照片比例推定。

## 复建

仓库根目录运行，依赖 Python、NumPy、Shapely 2.2、PyArrow 27、osmium 4.4、rasterio。原始开放 GIS 输入按固定哈希缓存；滚动更新的源地址若变化，须使用同一快照或重新审计。

```bash
python3 pipeline/prepare_san_francisco_osm.py --fetch --publish-inventories
python3 pipeline/prepare_san_francisco_raster.py --district civic-plaza

r=north-america/united-states/california/san-francisco/civic-plaza
python3 pipeline/build_sf_civic_plaza_landmarks.py
python3 pipeline/build_sf_civic_plaza.py
python3 pipeline/scout_building_references.py --region-dir "$r" \
  --osm-zip raw-sources/san-francisco/civic-plaza/osm/civic-plaza.zip
python3 pipeline/build_sf_civic_plaza.py --styles

python3 pipeline/build_region.py --region-dir "$r" \
  --osm-zip raw-sources/san-francisco/civic-plaza/osm/civic-plaza.zip \
  --dem-json raw-sources/san-francisco/civic-plaza/raster/dem.json \
  --ground-json raw-sources/san-francisco/civic-plaza/raster/ground.json \
  --landcover-json raw-sources/san-francisco/civic-plaza/raster/landcover.json

npm run provenance:sync -- --region-dir "$r"
npm run export:engines -- --region-dir "$r"
npm run validate -- "$r"
```

引擎导入信息见 [engine-manifest.json](engine-manifest.json)，OGC 3D Tiles 入口 [tileset.json](tileset.json)，SHA-256 档案索引 [building/index.json](building/index.json)。
