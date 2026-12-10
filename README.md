# FontBridge

<div align="center">
  <img src="./icon.png" width="96" height="96" alt="FontBridge" />
  <h1>FontBridge</h1>
  <p>一个用于 Android（LSPosed）的分应用字体桥接模块</p>
  <p>
    <a href="https://github.com/Chara723/FontBridge/releases">下载 APK</a> ·
    <a href="https://github.com/Chara723/FontBridge/issues">反馈问题</a>
  </p>
</div>

---

用来解决两个常见痛点：
1. 刷了系统字体模块后，X、Discord、Instagram、Gemini、Spotify 等自带字体的软件依然不跟系统走；
2. 全局换字后，希望相机（保水印）、相册或某个特定软件单独用回原厂字体或另一套自定义字体。

## 下载

前往 **[Releases](https://github.com/Chara723/FontBridge/releases)** 页面直接下载最新 `.apk` 安装包（无需登录 GitHub）。

## 主要功能

- **正向接管（跟随系统字体）**：拦截应用内置字体，按页面原本请求的 1–1000 精确字重与斜体状态映射至手机当前系统字体，保留粗细层次，避免二次爆粗。
- **反向 / 自定义字体**：支持在内置「字体库」导入任意 `.ttf` / `.otf` / `.ttc`（兼容可变字体 VF 与静态字体），为单个应用独立指定字库。
- **图标字体自动保护**：首次加载时自动扫描 OpenType `cmap` 字符表，仅含私用区编码的图标字体直接放行，防止点赞、齿轮等小图标变方块。
- **等宽字体独立开关**：支持全局默认 + 单应用覆写，遇到微信排版或终端代码对齐异常时可单独关闭。
- **兼容全版本 LSPosed**：配置通过公共 JSON 桥接，不使用已废弃的 `xposedsharedprefs`，在 LSPosed 1.9.2+ 至 2.2.2+ 均无废弃警告。

## 使用方法

1. 安装 APK 并在 LSPosed 中启用 **FontBridge**。
2. 在 LSPosed 作用域中勾选需要生效的应用（**不要勾选「系统框架」**，模块不 Hook 系统层）。
3. 打开 FontBridge，在「应用」页选择对应软件并切换为 **「跟随系统」** 或 **「自定义」**。
4. 点击底部的 **「强行停止此应用」**，重新打开目标软件即可生效，无需重启手机。

> **选字建议**：仅使用「跟随系统」无需导入任何字体；使用「自定义」模式时，优先导入包含「中文 + 英文 + 数字」的完整单文件 `.ttf`。

## 使用前提与已知限制

- **需要 Root 权限**：用于将自定义字体与配置文件写入 `/data/fonts/anyfont_custom/`（赋予 `font_data_file` SELinux 标签供各应用跨进程读取）以及一键强停目标应用。
- **不支持独立渲染引擎**：Flutter 应用、Unity/Cocos 游戏，以及浏览器/WebView 中网页动态加载的 `@font-face` 字体走 C++ 底层，Java 层 Hook 无法拦截。
- **网络权限说明**：核心改字功能完全本地离线运行，不收集任何数据；网络权限仅用于手动「检查更新」与静默同步开发者名片，断网或无代理均不影响正常使用。

## 反馈

如果遇到特定软件未生效、文字漏网或图标变方块，可在「设置」中开启 **「输出调试日志」**，将 LSPosed 日志附在 [Issues](https://github.com/Chara723/FontBridge/issues) 中反馈。
