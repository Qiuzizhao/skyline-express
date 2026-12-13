# 驶向天际线 · Skyline Express

**[在线体验 ↗](https://qiuzizhao.github.io/skyline-express/)**　[从落日出发](https://qiuzizhao.github.io/skyline-express/#sunset)　[下载单文件 HTML](https://github.com/Qiuzizhao/skyline-express/raw/refs/heads/main/index.html)

青海号从海上驶来，沿着高架弯道穿过玻璃塔楼和街边夜市。等车窗外重新出现海面，远处的灯塔已经亮了。

这趟旅程约 **4 分 16 秒**。你可以跟着电影镜头看完全程，也可以随时坐到窗边，或者把列车停在半空，沿着街道自己逛。

## 选一站上车

| 出发时间 | 沿途风景 |
| --- | --- |
| [00:00 · 跨海](https://qiuzizhao.github.io/skyline-express/#t=0) | 列车沿海上弯桥驶向城市，天际线从云下展开。 |
| [01:06 · 车窗](https://qiuzizhao.github.io/skyline-express/#t=66) | 坐进车厢，看站台从窗边掠过。 |
| [01:38 · 公园](https://qiuzizhao.github.io/skyline-express/#t=98) | 越过花树和玻璃花房，俯看沿线街区。 |
| [02:03 · 夜市](https://qiuzizhao.github.io/skyline-express/#t=123) | 暮色里，金鱼灯和街边的招牌陆续亮起。 |
| [03:18 · 灯塔](https://qiuzizhao.github.io/skyline-express/#t=198) | 告别高楼，沿着河口与小岛回到外海。 |

## 第一次乘坐

建议用电脑上的 Chrome 或 Edge，开启硬件加速。等画质选项出现后，点击 **高清** 或 **超清**，画面和配乐会一起开始。第一次看可以先选高清，按 `H` 隐藏界面，再按 `F` 全屏。

> **手机兼容性**　网页启动时会在设备上生成沿线模型并准备光影效果。部分手机可能长时间停在「正在准备旅程」，目前建议使用电脑体验。

## 镜头与操作

| 按键 | 视角 | 怎么玩 |
| --- | --- | --- |
| `1` | 跟随列车 | 拖动旋转视角，滚轮拉近或拉远 |
| `2` | 车厢视角 | 切换窗边、过道或车头前望，拖动环视 |
| `3` | 电影运镜 | 双击画面跳到下一段，拖动进度条定位 |
| `4` | 自由探索 | 拖动环视，`W A S D` 移动，`Q` 下降，`E` 上升，按住 `Shift` 加速 |

- **播放**　空格暂停或继续。电影模式下按 `,` 或 `.` 逐帧后退或前进。
- **画面**　`L` 切换白昼与落日，`R` 在高清、超清和流畅之间切换。
- **声音**　`M` 开关声音。电影模式配乐为ヨルシカ《老人と海》，其他视角可以听到车轮、海浪和鸟鸣。

## 离线体验与技术

下载 [`index.html`](https://github.com/Qiuzizhao/skyline-express/raw/refs/heads/main/index.html) 后，直接用支持 WebGL 2 的浏览器打开即可。文件约 18 MB，已内嵌脚本、贴图、配乐与环境音，无需安装依赖或启动服务器。

这个仓库提供可直接运行的单文件发布版。列车、建筑和街道由 JavaScript 生成，Three.js 与 WebGL 2 实时渲染场景，自定义 GLSL 着色器负责海面、玻璃反射和光影。
