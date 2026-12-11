# 关于 FontBridge

## 🌱 项目缘起

在 Android 上折腾全局自定义字体（尤其是精致的可变字体 VF）时，常常会遇到三类割裂的体验：

1. **内置字库“各自为政”**：越来越多海外与现代应用（如 X、Gemini、Google 全家桶、Discord、Instagram 等）在安装包内打包了自家品牌字体，彻底无视用户辛苦换好的系统全局字库。
2. **一刀切带来的副作用**：某些系统级场景（例如相机水印、相册编辑）需要保留原厂字体以维持构图与排版，而另一些应用换字后又会出现字号偏大、静态字体被系统强行伪加粗糊成一团、或等宽/图标字体被误伤的问题。
3. **调字与造字工具链割裂**：想验一验可变字体 100–900 各档字重有没有断层、查一下 `hhea` / `OS/2` 基线参数、或者想把两套中英字库脱钩合并、微调个别容易混淆的字符（例如把 `1` 倒置替换小写 `l`），往往得在手机端装好几个功能残缺的测试/改字软件，或者切回电脑跑 Python 脚本。

**FontBridge** 的诞生就是为了把这三件事收拢到同一个克制、轻量、高完成度的应用里——既能做安静稳定的底层字体桥接模块，也能随时化身口袋里的字体实验室与造字工坊。

---

## 🎯 设计哲学

- **精准介入，不碰系统框架**
  模块不在 `android` 系统框架内常驻，所有 Hook 均严格限定在用户主动勾选并配置规则的宿主进程中。通过 `/data/fonts/anyfont_custom/config.json` 原子同步配置，绕开老旧 `XSharedPreferences` 在新版 Android（Android 10+ 至 Android 17 及后续版本）与 LSPosed / Vector 下的权限隐患。
- **尊重排版层次与字重语义**
  换字不是粗暴地把全屏刷成同一个字重。FontBridge 拦截所有主流 `Typeface` 构建入口并提取原始请求的 `1–1000` 字重与斜体属性，让标题、正文、副标题维持原有层次；即便用户调整了全局字重偏移，依然以相对偏移量保住排版节奏。
- **纯 Kotlin 原生引擎，拒绝臃肿**
  为了兼顾体积、速度与新一代 Android 的 16 KB 页面兼容性，FontBridge 没有引入沉重的跨语言运行时或第三方 `.so` 库，而是用纯 Kotlin 从零实现了 SFNT 容器读写、`glyf`/`loca`/`hmtx`/`cmap`/`name` 编解码，以及支持 IUP 插值的 OpenType `gvar` 可变轮廓引擎。在集成整套造字工坊与测试台的前提下，APK 依然控制在约 4 MB 左右。
- **审美克制，细节可控**
  从默认干净的 Material 风格、可选的 Miuix 卡片与 Android 13+ AGSL 液态玻璃，到反复推敲圆形安全区留白的 4 套自适应矢量图标与「隐藏桌面图标」，尽量把选择权交还给用户，而不是把花哨特效强加在默认状态里。

---

## 🧩 架构速览

```text
io.github.fontbridge
├── hook/
│   └── FontHookEntry.kt        # Xposed 入口：Typeface/Paint/TextView 拦截、双槽混排、缩放与伪粗体过滤
├── core/
│   ├── OpenTypeInspector.kt    # OpenType 二进制快检（cmap 图标识别、fvar/head/hhea/OS/2/maxp/name 解析）
│   ├── SfntFont.kt             # 纯 Kotlin SFNT 容器与表编解码器（glyf/loca/hmtx/cmap/fvar/STAT/name）
│   ├── GvarCodec.kt            # OpenType gvar 编解码器（TrueType IUP 插值、复合字形评估、RLE 增量压缩）
│   ├── FontStudioEngine.kt     # 离线造字引擎（无损精修、VF 拆解/提炼、保 VF 合并、保 VF 单字魔改、分轴外扩）
│   ├── SystemFontDetector.kt   # 基于 TextRunShaper 的当前系统主字库实时探测
│   └── LauncherIconManager.kt  # 4 套 activity-alias 图标热切换与桌面隐藏管理
├── data/
│   ├── PrefsManager.kt         # 规则管理与原子化 public config.json 同步
│   ├── FontRepository.kt       # 公共字库管理、.mtz/.hwt/.zip 自动解包与导出、Root Shell 封装
│   ├── BackupManager.kt        # v3 格式 .zip（含字库）与 .json 备份恢复
│   └── GitHubService.kt        # 静默检查 GitHub Releases 更新与开发者名片缓存
└── ui/
    ├── MainActivity.kt         # 主页自检概览、应用批量/单应用配置、字体库与设置主框架
    ├── FontTesterScreen.kt     # 原创内置字体测试台（四族切换、样文下拉、交互测试仪、九级对比）
    ├── FontStudioScreen.kt     # 离线造字工坊界面与实时 VF 对比预览
    ├── FontDetailSheet.kt      # OpenType 信息面板、等宽度量格、瀑布流与反向引用迁移
    ├── LogViewerScreen.kt      # 按需拉取的内置拦截日志诊断页
    └── ThemeSettingsScreen.kt  # Material/Miuix 双风格、莫奈取色、调色板与视觉特效配置
```

---

## 🔐 隐私与安全声明

- **离线优先**：所有字体 Hook、字库解析、测试预览、造字运算与本地备份均完全在设备本地执行，不依赖任何云端服务。
- **最小化网络使用**：`INTERNET` 权限仅用于访问公开的 GitHub API（获取项目最新 Release 与开发者公开资料），且不会发送任何设备信息或使用统计；启动自动检查更新可在设置页随时关闭。
- **可审计存储路径**：所有同步配置与导入字库均明文存放于 `/data/fonts/anyfont_custom/`，不修改 `/system` 分区文件，卸载或禁用模块后系统与目标应用即刻恢复原状。

---

## 👤 开发者与反馈

- **维护者**：[HOSHIZUKI (@Chara723)](https://github.com/Chara723)
- **项目主页**：[Chara723/FontBridge](https://github.com/Chara723/FontBridge)
- **问题反馈与建议**：欢迎在 [GitHub Issues](https://github.com/Chara723/FontBridge/issues) 提交复现步骤、目标应用包名以及「拦截日志诊断」中复制的日志片段，以便快速定位修复。

> 如果 FontBridge 帮你的手机字体体验变得更顺眼了一点，欢迎点一颗 ⭐ Star 支持！
