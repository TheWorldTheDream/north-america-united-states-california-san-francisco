# 旧金山 · 金门大桥南岸与普雷西迪奥

本区块覆盖金门大桥南端、波因特堡、游客中心及滨海的暖屋书店，地理范围为 `[-122.481, 37.805, -122.4704, 37.812]`。行政归属为旧金山县市（FIPS 06075），区块是全城可连续加载的一部分。

六座独立建筑采用经目视核验的真实建筑照片和实际 OSM 轮廓制作 LoD3 精模。

- 波因特堡（Fort Point），19 世纪砖砌海防堡垒，三层拱廊、开放庭院、窄炮孔和屋顶炮台。
- 圆屋咖啡馆（Round House Cafe），1938 年圆形流线型现代主义餐厅，外挑红色檐口、红色窗框和沿窗露台。
- 金门大桥游客中心（Welcome Center），橙色钢结构预制展馆，平屋顶、条形天窗和深凹玻璃门窗。
- 桥边咖啡馆（Bridge Cafe），独立的小型 Art Deco 建筑，圆角红色遮檐、长条玻璃窗和上部圆形百叶通风孔。
- 金门大桥管理大楼（Toll Plaza Administration Building），1937 年建成并于 1965 年增建二层，保留服务车库、外挑檐口和收费广场附属遮棚及收费亭。
- 暖屋咖啡书屋（Warming Hut），1909 年旧仓库改建，浅色水平木板外墙、斜屋顶、竖长多格木窗和木门。

整座金门大桥独立登记为桥梁精模。依据官方工程尺寸、OSM 实际轴线、桥塔与锚地轮廓以及 USGS 分类激光点云中的 50 个桥面标高站点，生成双塔、主缆、吊索、钢桁架、六车道、步行道、桥下保护网和波因特堡钢拱。钢构细节以开放近摄照片为参照，采用阶梯状桥塔门洞、装饰性折纹、铆钉与钢板拼接、工字钢断面、桁架横梁、双吊索夹具和行人栏杆等真实三维几何，橙红涂层为哑光介电 PBR。完整桥梁模型跨出本区块的北边界，其北端地形由旧金山全城连接层提供。桥梁不计入建筑 LoD3 覆盖率。灯光布置参考实际夜景照片，色彩与亮度为实时引擎模拟。

## 数据与精度

共有 112 个有效去重建筑轮廓，来源为 OSM 108 个、Overture 1 个、DataSF 3 个。6 座独立 LoD3 建筑占 5.36%。精模使用实际 ID 替换 20 个原始轮廓，包括六座建筑、管理楼附属收费设施九个构件和南端桥梁五个构件；余下 92 个轮廓为 LoD2。建筑类型以本地历史低层建筑为准，使用三种适用的项目基础生成形制。缺失标高时采用匹配的历史市政高度资料；其他建筑依据已观察的低层建筑用途和轮廓尺度估算，高度来源逐项记录。

地形使用 USGS 3DEP 裸地高程数据，采用 NAVD88 高程基准。NOAA 9414290 的参考平均海面为 0.969 m。该静态海面不代表实时潮水，未将海域填补像元解释为实测水深。世界地类数据使用 ESA WorldCover 2021。高位照片用于核验桥、堡垒与屋顶关系，照片离地高度未获证实，因而不标注为 100 m 以下无人机实测。

建筑的结构事实、实际照片作者、拍摄日期、许可、细节近似说明和模型 SHA-256 见 [building/index.json](building/index.json) 及单体档案。原始照片不随模型分发；共享 PBR 材料及模型几何为独立制作。

## 在仓库根目录复建

使用 Python（NumPy、Shapely 2.1+、osmium、rasterio）、Node.js。原始数据准备命令及许可见清单和全城文档；忽略目录中的 OSM 提取包、栅格和归档来源均有 SHA-256。已提交的 `building/references/model-geometry.json` 保存实际地标轮廓、局部地形采样和全桥桥面数据，几何生成不依赖在线照片。

```bash
p=north-america/united-states/california/san-francisco/golden-gate-south
r=raw-sources/san-francisco/golden-gate-south

python3 pipeline/prepare_san_francisco_osm.py --fetch --metro
python3 pipeline/prepare_san_francisco_raster.py --district golden-gate-south
python3 pipeline/build_sf_golden_gate_south.py
python3 pipeline/configure_sf_golden_gate_south.py
python3 pipeline/scout_building_references.py --region-dir "$p" \
  --osm-zip "$r/osm/golden-gate-south.zip" --online
python3 pipeline/configure_sf_golden_gate_south.py --styles-only
python3 pipeline/build_region.py --region-dir "$p" \
  --osm-zip "$r/osm/golden-gate-south.zip" \
  --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" \
  --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```

全桥桥面配置由本区块配置脚本同步输出至 `raw-sources/san-francisco/metro/bridge-road-decks.json`，供全城路网使用同一高程曲线。
