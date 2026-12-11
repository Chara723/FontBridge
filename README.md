<div align="center">
  <img src="icon.png" width="108" height="108" alt="FontBridge Icon" />
  <h1>FontBridge</h1>
  <p><strong>Android 分应用字体桥接模块 × 内置字体测试台 × 纯 Kotlin 离线造字工坊</strong></p>

  <p>
    <a href="https://github.com/Chara723/FontBridge/releases">
      <img src="https://img.shields.io/github/v/release/Chara723/FontBridge?include_prereleases&style=flat-square&color=4442D6" alt="Release" />
    </a>
    <img src="https://img.shields.io/badge/Android-API%2029%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android API 29+" />
    <img src="https://img.shields.io/badge/LSPosed%20%2F%20Vector-Compatible-6366F1?style=flat-square" alt="LSPosed" />
    <img src="https://img.shields.io/badge/APK-~4%20MB%20%7C%2016%20KB%20Aligned-0EA5E9?style=flat-square" alt="Size" />
    <img src="https://img.shields.io/badge/Kotlin-Pure%20Native%20Engine-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  </p>

  <p>
    <a href="#-核心特性">核心特性</a> •
    <a href="#-离线造字工坊">造字工坊</a> •
    <a href="#-快速上手">快速上手</a> •
    <a href="#-常见问题">常见问题</a> •
    <a href="ABOUT.md">关于项目</a>
  </p>
</div>

---

## ✨ 简介

**FontBridge** 是一款面向现代 Android（API 29+）的轻量级全能字体工具套件。它最初用于解决第三方应用硬编码自带字体、无视系统全局字库与可变字重的问题；如今已演进为集 **LSPosed 分应用换字引擎**、**专业字体测试台** 与 **纯 Kotlin 离线 OpenType / VF 造字工坊** 于一体的完整方案。

所有 OpenType / TrueType 与可变字体（`gvar`）造字引擎均由纯 Kotlin 本地实现，同时内置可选的 16 KB 页对齐轻量 Native 重定向组件（约 200 KB）用于按需接管 Flutter / XWeb / 小程序等非原生引擎，安装包依然精简至 **~3–4 MB**。

<!--
## 📸 界面预览
上传实机截图到仓库的 screenshots/ 目录后，去掉外层的注释符号即可自动展示：

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="screenshots/home.png" width="200" alt="主页概览" /><br /><sub>主页自检与字体预览</sub></td>
      <td align="center"><img src="screenshots/apps.png" width="200" alt="应用配置" /><br /><sub>单应用字重与混排</sub></td>
      <td align="center"><img src="screenshots/lab.png" width="200" alt="字体测试台" /><br /><sub>内置字体测试台</sub></td>
      <td align="center"><img src="screenshots/studio.png" width="200" alt="造字工坊" /><br /><sub>离线造字工坊</sub></td>
    </tr>
  </table>
</div>
-->

---

## 🚀 核心特性

### 1. 分应用字体桥接引擎（LSPosed / Vector）
无需勾选「系统框架」，仅对目标应用生效，未配置的软件默认放行：

| 功能模块 | 说明 |
| :--- | :--- |
| **正向 · 跟随系统** | 无需导入字库，自动劫持 X (Chirp)、Gemini / Google 全家桶 (Google Sans)、Discord (gg sans) 等内置字库，严格按页面请求的 `1–1000` 字重映射至手机当前系统字体。 |
| **反向 · 自定义 & 中英混排双槽位** | 支持为相机、相册、阅读器等指定任意 `.ttf` / `.otf` 字库；基于安卓原生 `Typeface.CustomFallbackBuilder` 支持**主槽（中文）+ 副槽（纯英数）双槽叠加混排**，双槽位均支持独立可变字重偏移。 |
| **可变字体默认字重调节** | 单应用支持 `100–900` 滑块与 `±20` 步进微调，按偏移量同步调整正文与粗体粗细、完整保留排版层级；静态字体自动识别并跳过。 |
| **水土不服专治项** | 支持单应用 **字号缩放（85%–115%）**（内置防重复叠加保护）与 **禁止伪粗体（Fake Bold）**，彻底解决换字后撑破按钮或静态字体强行描边糊字问题。 |
| **精准放行与保护** | 内置 `cmap` 字符表快检自动保护 PUA 图标字体；支持单应用 **放行字体关键字白名单**（如 `icon, clock, digit`）及 **等宽字体（Monospace）** 独立三态控制。 |

### 2. 原创内置字体测试台（Font Lab）
从首页「当前系统字体」卡片或字体库即可直达，无需额外安装第三方测试软件：
- **系统四族切换**：测试系统字体时提供 **综合 / 无衬线 / 衬线 / 等宽** 4 栏独立视角。
- **下拉样文切换**：默认清爽展示苏轼《赤壁赋》，支持一键切换**极限压力测试**、**国 あ G 8**、**易混字符与标点**。
- **可变字重与字号交互测试仪**：`100–1000` 字重滑块 + `12–56sp` 字号滑块 + 斜体预览 + 自定义输入。
- **九级渐进字重对比卡**：单行 `国 / あ / G / 8` 从 `100→900` 渐增，支持下拉自由选择字体库内任意字库上下贴脸对比。
- **全档位与多语种梯度**：内置 `100–900` 标准命名梯度、中日韩英数正斜体双梯度及默认折叠的全字符精细示例。

### 3. 字体库、效率管理与高定制外观
- **主题包自动解包**：支持直接导入 `.ttf` / `.otf` / `.ttc`，以及小米 `.mtz` / 华为 `.hwt` / `.zip` 主题包（自动提取内部字库，多字库支持勾选）。
- **完整 OpenType 信息面板**：展示家族名、轮廓格式、UPM / 字形数、`cmap` 字符数、表数量及等宽分格的 `hhea` / `OS/2 Typo` 垂直度量；支持反向查看引用应用并一键批量迁移字体。
- **高效应用管理**：支持一键接管已安装推荐应用、批量多选配置（跟随系统 / 自定义 / 取消 / 批量强停）、已配置置顶、长按快捷菜单（强停并启动 / 启动 / 强停 / `speed-profile` 优化 / 应用信息）。
- **三项自检与内置拦截日志**：首页直观亮出「模块激活 / Root 权限 / 规则同步」三盏灯；内置无后台驻留、零耗电的实时拦截日志诊断页，支持分色筛选与一键复制。
- **双风格外观与数据备份**：提供 **Material / Miuix** 双界面风格、6 种主题模式（含莫奈动态取色）、15 种强调色、9 套调色板、AMOLED 纯黑、悬浮胶囊底栏、磨砂、Android 13+ AGSL 液态玻璃、80%–110% 界面缩放、4 套自适应矢量图标切换与「隐藏桌面图标」；支持 `.zip`（含字库完整备份）与 `.json`（轻量配置）一键还原。

---

## 🔧 离线造字工坊

内置纯 Kotlin 手写的 SFNT 封装器与 OpenType `gvar`（含 IUP 未引用点插值）编解码引擎，手机端离线数秒即可生成成品，生成后自带**修改前 / 后实时对比预览**（VF 成品支持当场拖动字重滑块验收），一键送测、一键入库，并支持导出 `.ttf` 或直接打包小米 `.mtz` 与华为/荣耀 `.hwt` 字体包：

- **无损精修（静态 & VF 通吃）**：UPM 无损缩放（80%–120%）、全局字距（`hmtx`）、垂直基线与行高（`hhea` / `OS/2`）、VF 默认字重轴（`fvar`）、`OS/2` 标称字重与显示名称重写（`name` 表），全程不碰笔画轮廓，100% 保留可变轴。
- **VF 拆解与静态提炼 VF**：
  - **VF 拆解单字重**：解析 `fvar / avar / gvar`，从可变字体中精准冻结提取任意字重为独立静态 `.ttf`。
  - **静态提炼 VF**：基于同拓扑分轴外扩计算全点差值并写入 `fvar + gvar + STAT`，将任意静态 TrueType 单字重炼成无级可变字体（`wght 100–900`）。
- **保 VF 中英文脱钩合并**：自由勾选拉丁字母、数字、西文标点或日文假名写入主字库，自动按 UPM 比例对齐；主字库未改动汉字的轮廓与 `gvar` 100% 零损保留，副字库支持双 VF 轴映射或静态字体自动合成同步可变轴。
- **保 VF 单字魔改**：支持同字库自取或跨字库借字（内置「倒置 `1 → l`」等快捷预设），支持旋转 180°、水平镜像、垂直翻转、缩放、X/Y 微调、自动贴齐基线及批处理队列；主字库为 VF 时同步变换 `gvar` 向量，全字重无缝联动。
- **静态分轴加粗 / 减细**：X 轴与 Y 轴独立轮廓外扩/收缩，内置密集汉字防粘连保护、内孔防塌陷、斜接限制与 `hmtx` 字宽自动补偿。

---

## 📋 环境要求

- **系统版本**：Android 10+（API 29 及以上，实测兼容至 Android 17 / ColorOS 17）
- **Root 权限**：Magisk / KernelSU / APatch（用于将规则与字库原子同步至 `/data/fonts/anyfont_custom/`）
- **Hook 框架**：LSPosed（1.9.2+ / 2.x）或 Vector

---

## ⚡ 快速上手

1. **安装与授权 Root**：安装 APK 后打开 FontBridge 并授予 Root 权限（KernelSU / APatch 用户请在管理器的「超级用户」列表中手动开启）。
2. **勾选模块作用域**：在 LSPosed / Vector 中启用 **FontBridge**，直接勾选你想修改字体的目标应用即可（**无需勾选「系统框架」**）。
3. **配置换字规则**：
   - 替换海外软件内置字体 → 在「应用」页将对应软件设为 **跟随系统**（或点击顶栏魔法棒一键接管已安装的推荐应用）；
   - 指定专属字库 / 混排 → 先在「字体库」导入 `.ttf` / `.otf` / `.mtz` / `.hwt`，再将目标软件设为 **自定义**。
4. **即时生效**：在应用配置页点击 **强停并启动**（或长按应用列表项选择）即可立即验收，无需重启手机。

---

## ❓ 常见问题

<details>
<summary><strong>为什么某些 App 顶栏的品牌文字（如 Telegram / YouTube 左上角 Logo）没有变化？</strong></summary>

这类位置通常是由开发者直接绘制的静态矢量图片（Vector Drawable / SVG Logo），并非走系统文字渲染管线的文本控件，因此任何字体模块都不会改动它。可在单应用配置中临时关闭「图标字体自动保护」复核；若依然不变即可确认为图片 Logo，排查完毕请记得重新开启保护。
</details>

<details>
<summary><strong>开启「拦截日志诊断」会后台耗电吗？</strong></summary>

不会。日志页没有任何后台常驻服务，仅在你打开页面或点击「刷新」时按需执行一次 `logcat` 抓取；平时关闭「输出详细调试日志」时，每个被接管的应用仅在冷启动时写入 1 条状态记录，开启详细日志也内置了去重与上限保护，对续航和流畅度基本零影响。
</details>

<details>
<summary><strong>为什么 KernelSU / APatch 下点击保存提示配置同步失败？</strong></summary>

KernelSU 与 APatch 默认不会对未授权应用弹出 Root 授权窗。请打开 Root 管理器，在超级用户列表中找到 **FontBridge** 手动打开开关，再返回首页点击三项自检栏中的「Root 权限」或「规则同步」即可。
</details>

<details>
<summary><strong>造字工坊里的「轮廓外扩 / 双字库合并 / VF 提炼」支持 .otf 字体吗？</strong></summary>

「无损精修」（UPM 缩放、字距、基线、行高、重命名）同时支持 TrueType (`.ttf`) 与 OpenType CFF (`.otf`)；涉及笔画几何轮廓重建的功能（分轴加粗减细、VF 拆解与提炼、双字库合并、单字魔改）目前专精于 TrueType (`.ttf` / `glyf`) 字库。
</details>

---

## 🔐 隐私与安全声明

- **本地离线运行**：所有核心换字、字库解析、测试预览、造字运算与本地备份均 **100% 在设备本地执行**，不收集、不上传任何个人数据或设备标识。
- **最小化网络权限**：网络权限仅用于访问公开 GitHub API（静默缓存开发者名片及检查 GitHub Releases 更新），自动检查更新可在「设置」中随时关闭。
- **可审计存储路径**：同步配置与导入字库均明文存放于 `/data/fonts/anyfont_custom/`，不修改 `/system` 分区文件，禁用或卸载模块后即刻恢复原状。

---

## 👤 开发者与反馈

- **维护者**：[HOSHIZUKI (@Chara723)](https://github.com/Chara723)
- **详细介绍与架构**：请查阅 [ABOUT.md](ABOUT.md)
- **下载与更新日志**：前往 [GitHub Releases](https://github.com/Chara723/FontBridge/releases)
- **问题反馈与建议**：欢迎在 [GitHub Issues](https://github.com/Chara723/FontBridge/issues) 提交复现步骤、目标应用包名以及「拦截日志诊断」中复制的日志片段。

> 如果 FontBridge 让你的手机字体体验更顺眼了一点，欢迎点一颗 ⭐ Star 支持！
