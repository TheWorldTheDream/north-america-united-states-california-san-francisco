# 旧金山 · 联合广场与剧院街

范围 `[-122.4119,37.7844,-122.4065,37.79]`。包括联合广场、Powell Street、Geary Street剧院街、Market Street部分历史商业街区，所在旧金山市县代码 FIPS 06075。

- 227个有效原始OSM建筑轮廓，保留全部来源建筑。12座独立照片核实建筑LoD3，建筑覆盖率5.29%。其中Hilton I和II是同一裙楼上的两个独立实体塔楼，均记录实际建筑部件ID；独立的联合广场公共景观不计入建筑覆盖。
- 7座高度至少100m的已核实建筑，另有Beacon Grand、Flood Building、Curran Theatre、Toni Rembe Theater及Apple Union Square五座实景精模。
- USGS 3DEP 1 m DTM和2023年点云，NAVD88正高米制基准；所有精模实际坐标、源足迹、高度、照片作者许可和未测参数逐一见 `building/`。
- 真实公共广场边界、双色花岗岩铺装、棕榈花坛、历史德威纪念柱，按公开地理数据及实际照片重建。树冠位置、花坛断面、石雕和夜间照明为近似。
- 采用原始照片的事实建筑信息独立制作几何和材质，照片不会写入GLB。区块包括UE5、Unity与OGC 3D Tiles 1.1可用的导出描述文件。

## 复建

使用匹配的地理数据快照、USGS raster、已审计照片资料及Python 3.12 / NumPy / Shapely 2.1+。原始照片、点云和 PBF 不随区块资产分发。

```bash
p=north-america/united-states/california/san-francisco/union-square
r=raw-sources/san-francisco/union-square
python pipeline/prepare_san_francisco_extensions.py --slug union-square
python pipeline/prepare_san_francisco_raster.py --district union-square
python pipeline/build_sf_union_square_towers.py
python pipeline/build_sf_union_square_heritage.py
python pipeline/configure_sf_union_square.py
python pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/union-square.zip" --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run catalog:sync
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```
