# AM 媒体增强插件 v1.4.5 / 27 — Apple Music 1635

上一正式版：**v1.4.2 / 24**

本版针对 **Apple Music 7.1.0 / 1635** 修复下载按钮自动取色、关闭自动过渡后的 ∞ 胶囊，以及宿主「自动混音」关闭时插件自动过渡被写回开启的问题。

## 新增与修复

### 下载按钮取色

- 7.1.0 的专辑/艺术家标题由 Compose 绘制，取不到原生 TextView；取色改为对按钮四周 **16dp 环带**（跳过按钮自身像素）逐通道取中位数，再按 WCAG 对比度选白色或深色图标。
- 250ms 节流；新颜色需连续两次采样一致才切换，消除艺术家页在白色/深色之间跳动。
- 按钮始终绘制圆底：浅底 → 深色图标 + 浅色圆底，深底 → 白色图标 + 深色圆底；保留按下 ripple。
- 日志仍为 `content_download: ink source=sample color=…`；`source=title` 仅用于仍有原生 TextView 的旧版页面。

### 自动过渡 / AutoMix

- 关闭自动过渡后重开 Apple Music，播放队列的 ∞ 胶囊以未激活样式保留（不再消失）；点它可开启宿主 AutoMix，再点关闭。
- 自动过渡模块改为按 profile 支持安装，是否运行仍由运行态开关门控；关闭期间不调用 Apple crossfade、不运行过渡计划。
- 新增纯路由 `AutoMixRouting`（OFF / HOST / PLUGIN）：宿主「自动混音」关闭后插件保持关闭、不再静默接管，也不再把它写回开启；宿主开启时插件仍让位；插件设置页开关不再直接改写宿主 `auto_mix_enabled`。

## 安装

1. 确认 AM++ 为兼容版本，Apple Music 为 `7.1.0 / 1635`（或 `1606–1631`）。
2. 在 AM++ 设置中导入 `ampp-media-integrations-1.4.5.zip`。
3. 启用插件并重启 Apple Music。

## 验证

- 电脑端：`plugin.json`、`PLUGIN_BUILD` 均为 1.4.5 / 27；单测与 Lint 通过；`verify-media-plugin.py` PASS；包 SHA-256 `B61EB441CB47476CA0F95A37FBE7AFC38764D4304A5644FEB16FA9672D9C27DF`。
- 手机端（Xiaomi 2410DPN6CC / Android 17，Apple Music 7.1.0 / 1635，AM++ 1.7.5）：下载按钮取色（歌手页/专辑页）、关闭态 ∞ 胶囊、宿主/插件 AutoMix 双向路由与插件开关回归、重启仍关等复测通过；播放页把手、系统圆角、音量条、iOS 媒体输出按钮、莫奈取色、液态玻璃更多菜单/音质弹窗/睡眠定时、歌词页、封面/背景恢复逐项通过；词幕（Lyricon）集成临时安装验证后已移除。

## 已知提示

宿主 AutoMix 和插件自动过渡都会注册 Apple 的过渡 Hook，AM++ 可能提示「多个注册可能修改同一目标」。两套引擎运行时互斥，同一时刻只有一套生效；这是预期提示，不是功能错误。
