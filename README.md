# San Francisco — TheWorld 3D 城市资产

TheWorld 的旧金山城市子仓，挂载目录为 `north-america/united-states/california/san-francisco/`。13 个详细区块覆盖金融区、Transbay、联合广场、金门大桥、市政中心、渔人码头、俄国山和九曲花街，接入 36 个连续城市瓦片。

- [在线城市地图](https://theworldthedream.github.io/viewer.html?region=north-america/united-states/california/san-francisco&lod=high&theme=dusk&lang=zh)
- [城市清单](metro.json) · [区块目录](index.json) · [百米楼宇名录](tall-building-inventory.json) · [照片考证](photo-audit.json)
- [连片复建与验收](metro/README.md) · [UE5 / Unity](metro/engine-manifest.json) · [3D Tiles](metro/tileset.json)

13 个详细区块全部达到 5% 建筑精模门禁，1,536 个有效源足迹中有 132 座独立 LoD3 建筑（8.59%）。经公开建筑高度名录与实际地理数据核实的 100 座建筑高度至少 100 米的独立楼宇均已注册，金门大桥、九曲花街及联合广场纪念柱另列为非建筑地标。135 个模型共记录 356 条照片参考（270 个不同来源链接）。

完整连片范围包含 98,548 个有效建筑轮廓，全城建筑精模覆盖率约 0.134%。真实地面高程约 -6.01 至 284.14 米，采用 USGS 3DEP 裸地 DEM 和 NOAA 潮位基准。照片地面高度无法核实的参考均保留未知标记，九曲花街约 59.2 米的无人机离地高度来自 EXIF 与 DEM 换算估计。

完整构建管线、共享材质与分发指南位于 [TheWorld 主仓](https://github.com/TheWorldTheDream/TheWorldTheDream.github.io)。数据与建筑资产来源、各自许可和 SHA-256 记录见相应区块清单及 `building/`。
