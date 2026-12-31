# 旧金山俄罗斯山 · 九曲花街

范围 `[-122.41975, 37.8012, -122.418, 37.8032]`，涵盖 Hyde Street 至 Leavenworth Street 的完整八弯街道及两侧实际建筑街坊。旧金山市县 FIPS 06075。

- 67 个有效来源建筑轮廓（66 OSM、1 Overture）；保留全部实际屋面轮廓，四座独立住宅以 LoD3 替换，实际覆盖率 5.97%。九曲花街公共园林与阶梯单独制作，未计入建筑覆盖率。
- USGS 3DEP 1m DTM、2023 年点云与实际 OSM 道路中心线，NAVD88 米制高程。中心线长约 195.63m、落差 32.83m；行车轨迹沿真实弯道采样。横断面宽 3.9m，误差与道路剖面记录见 `building/references/road-profile.json`。
- 红砖车道、混凝土花坛边缘、花卉及陡坡阶梯参考开放实拍照片。住宅屋面颜色由 NAIP 航空正射影像逐栋读取标量并转换为材质色值，未嵌入照片。2016 年实拍无人机图片名义 AGL 约 59.2m，垂直基准与 EXIF 误差未校准。
- 1040号玻璃花房、1033–1037号 Anchorage Place、1025号 John S. Bolles 住宅，以及 1001–1011号交叉口住宅的外形、比例、玻璃与屋顶详见 SHA-256 档案。未测绘的结构、立面、园林和夜景灯光经过审慎估算。

## 复建

使用已核对的公开地理源快照，详见 `building/references/footprint-inventory.json`、`building/references/road-profile.json` 与 manifest。原始点云、影像和地理数据放在 git 忽略的 raw-sources 缓存中。支持 Python 3.12、NumPy 与 Shapely 2.1+。

```bash
p=north-america/united-states/california/san-francisco/lombard-street
r=raw-sources/san-francisco/lombard-street
python pipeline/prepare_san_francisco_extensions.py --slug lombard-street
python pipeline/prepare_san_francisco_raster.py --district lombard-street
python pipeline/build_san_francisco_lombard.py
python pipeline/build_region.py --region-dir "$p" --osm-zip "$r/osm/lombard-street.zip" --dem-json "$r/raster/dem.json" --ground-json "$r/raster/ground.json" --landcover-json "$r/raster/landcover.json"
npm run provenance:sync -- --region-dir "$p"
npm run catalog:sync
npm run export:engines -- --region-dir "$p"
npm run validate -- "$p"
```
