# RIDE DASH · EVA 仪表

九号 Ninebot 仪表主题，1:1 复刻 RIDE DASH OS v0.5-EVA 原型：尖顶蜂巢网格、上下斜纹警示带、自绘切角斜体数字、档位双线六边形。

作者：**小刘不柒糖** · [@wsxlma](https://github.com/wsxlma) · 协议 GPL-3.0-only

![preview](preview.jpg)

| 动能回收（功率带负号 · 蜂巢内收） | 氮气「超載」页 |
| :---: | :---: |
| ![regen](shots/regen.jpg) | ![nitro](shots/nitro.jpg) |

## 规格

| 项 | 值 |
| :--- | :--- |
| 主题 ID | `ride_dash_eva`（离线导入后为 `hot.local.ride_dash_eva`） |
| 版本 | 1.7.3 |
| 最低 App 版本 | 1.7.0 |
| 外观 | 深色 |
| 屏幕 | 全部（5 寸 / 4.3 寸 / 7 寸 / 极核 / 手机全屏） |
| 依赖 | 无贴图、无外部资源，单文件源码 |

能力位：`reactive` / `navigation` / `mapBackdrop` / `continuousDynamic` / `usesGear` / `nitroOpaqueTakeover`。自定义静态壁纸未支持（`customWallpaper: false`）。

## 安装

1. **本地导入**：App 内「主题画廊 → 主题市场 / 导入」选择 `RIDE-DASH-v1.7.3.ndtheme` 或 `.zip`。
2. **Git 仓库导入**：填入本仓库地址（支持分支 / Tag / 子目录）。
3. **官方市场**：向 [`zyfzsi/NinebotDash-Themes`](https://github.com/zyfzsi/NinebotDash-Themes) 的 `repos/` 提交一个注册 JSON 即可，无需提交源码。

## 画面元素

- **主界面**：档位色蜂巢底网 + 持续流动波；车速为自绘切角数字（幽灵零补位）；功率、输出/量程条、续航、氢罐（氮气余量）、档位六边形、胎压与同步曲线底栏。
- **蜂巢配色**：底色跟随当前档位（A/E/D/S/X1/X2/R/N 各自一色），换挡时新档位色额外闪烁一次，之后回落到该档位的常态色。
- **动能回收**：绿色蜂巢由外圈向内收拢；功率显示带负号。
- **氮气**：全屏「超載」页，车速一镜到底放大，顶部 2 条、底部 3 条斜纹警戒带（钝角交叉），警戒线斜度按档位区分，蜂巢明显向外扩散。
- **状态页**：开机自检、警告（功率/速度接近上限）、驻车（整车断电或 P 档）三种全屏状态。
- **5 寸实机**：自动避开顶部 44px 状态栏与右上 `642..844 × 44..260` 悬浮框。九号原车顶栏自带「蓝牙 / 信号 / 时间」，主题不再重复绘制，左上角改为主电压读数（沿用原时钟字号与斜切），电量块标题左对齐到同一竖线；极核 / 全屏等没有原车顶栏的屏幕仍由主题自绘时钟、信号与蓝牙。

## 目录

```text
ride-dash-theme/
├── theme.json           # Schema v1 清单
├── RideDashTheme.swift  # 主题源码（FluxVM 热加载入口）
├── preview.jpg          # 848×480 预览图
├── LICENSE
└── NOTICE
```

## 本地校验

```bash
python3 Tools/theme_pkg.py validate ./ride-dash-theme
python3 Tools/theme_pkg.py pack ./ride-dash-theme -o ./RIDE-DASH-v1.7.3.ndtheme
```

## 变更记录

- **1.7.3**：顶部状态行去重。九号屏幕隐藏与原生顶栏重复的时间 / 信号 / 蓝牙，原时钟位改为主电压大号读数（`--V` 占位），整列电量标题左对齐；无原车顶栏的极核 / 全屏保持原样。更新主界面与回收预览图。
- **1.7.2**：全局改用宿主内置 MECHA 字体（Chakra Petch Bold）；蜂巢网格几何缓存 + 波命中单元表（1.7.1）。
- **1.7.0**：迁移到 NinebotDash v1.7.0 基线（Build 33），适配新版 5 寸避让区与档位只读九号 BLE；修复能量回收功率无负号、氮气退出瞬间黑屏；`nitroOpaqueTakeover` 按 `activeMix >= 0.62` 判定，退出时叠底淡出。
- **1.6.8**：字号整体 1.15 倍（氮气页 1.10 倍）、全档位蜂巢配色、警戒带改为上二下三、回收蜂巢内收。

## 协议

GPL-3.0-only，含 Section 7 附加条款，详见 `LICENSE` 与 `NOTICE`。
