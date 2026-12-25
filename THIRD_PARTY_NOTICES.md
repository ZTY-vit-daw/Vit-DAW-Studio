# 第三方声明

Vit DAW 按 AGPL-3.0 授权，全文见 [LICENSE](LICENSE)。安装包里带有下列第三方组件，它们由各自的权利人按自己的许可提供。本仓库的文档与图片另按 CC BY-NC-ND 4.0 授权。

## 随安装包分发的二进制与内容

| 组件 | 版本 | 许可 | 在安装包里的位置 | 来源 |
|---|---|---|---|---|
| Godot Engine（编辑器运行时） | 4.6.1 stable，Windows x64 | MIT | `tools\godot\` | https://github.com/godotengine/godot/tree/4.6.1-stable |
| Chromium Embedded Framework | 148.0.8（Chromium 148.0.7778.96） | BSD-3-Clause，以及 Chromium 各组成部分的许可 | `frontend\addons\godot_cef\` | https://github.com/chromiumembedded/cef |
| Noto Sans SC 字体 | 随前端资源 | SIL Open Font License 1.1 | `frontend\` | https://fonts.google.com/noto/specimen/Noto+Sans+SC |
| Surge XT | 1.3.4 | GPL-3.0 | 安装器内嵌；仅当机器缺少时安装到系统 VST3 目录 | https://github.com/surge-synthesizer/surge/releases/tag/v1.3.4 |
| Juicy SF | 3.1.0 | GPL-3.0 | `resources\vst3\juicysfplugin.vst3` | https://github.com/Birch-san/juicysfplugin ；许可原文随包在 `resources\licenses\juicysfplugin\` |
| GeneralUser GS | 2.0.3 | GeneralUser GS License v2.0 | `resources\soundfonts\GeneralUser-GS.sf2` | https://www.schristiancollins.com/soundfonts ；许可原文随包在 `resources\licenses\GeneralUser-GS\` |
| Microsoft Visual C++ 2015–2022 x64 运行库 | 随安装器 | Microsoft 可再分发条款 | `installer\redist\vc_redist.x64.exe` | https://aka.ms/vs/17/release/vc_redist.x64.exe |
| Microsoft Edge WebView2 Runtime | 随安装器 | Microsoft 条款 | `installer\redist\MicrosoftEdgeWebview2Setup.exe` | https://developer.microsoft.com/microsoft-edge/webview2/ |

Juicy SF 自身带有 JUCE、libFLAC、FluidSynth、libsndfile 等依赖，这些依赖的许可原文同样随包在 `resources\licenses\juicysfplugin\licenses_of_dependencies\`。

## 与内核链接的库（已编入 VitApp.exe）

| 组件 | 版本 | 许可 | 对应源码 |
|---|---|---|---|
| Tracktion Engine | 上游提交 `f1c55ca61` | GPL-3.0-or-later，或商业许可 | 随 Release 附带的 `tracktion_engine` 归档 |
| JUCE | 8 | AGPL-3.0，或商业许可 | 同一归档内的 `modules/juce` |
| VST3 SDK | 随 JUCE | Steinberg VST3 许可，或 GPL-3.0 | 同一归档 |
| libzmq | 4.3.5 | MPL-2.0 | https://github.com/zeromq/libzmq/tree/v4.3.5 |
| cppzmq | 4.10.0 | MIT | https://github.com/zeromq/cppzmq/tree/v4.10.0 |
| libsodium | 1.0.20 | ISC | 主仓归档内的 `VitApp/third_party/libsodium-1.0.20.tar.gz` |

## 智能体与界面

| 组件 | 许可 | 位置 |
|---|---|---|
| Go 运行时 | BSD-3-Clause | `VitAgent.exe`、`VspHub.exe` |
| Go 模块：zmq4、goczmq、gorilla/websocket、ledongthuc/pdf、golang.org/x/sync、golang.org/x/text、gopkg.in/yaml.v3 | 各自的许可 | 同上 |
| React、React DOM、scheduler、VexFlow 5.0.0 | MIT | `agent\webui` |
| lucide-react | ISC | `agent\webui` |

Go 模块与 npm 包的完整清单（含版本）随 Release 附在许可包里，分别是 `go-modules.txt` 和 `npm-packages.txt`。

## 名称

- Vit、Vit DAW 是作者使用的产品名称。
- FabFilter、Pro-Q 3、Tracktion Engine、JUCE、Godot、VST、Chromium、Surge XT 是各自权利人的名称或商标。在本仓库出现它们，不表示它们的权利人对本产品有任何认可。

FabFilter Pro-Q 3 只出现在文档和截图里，用来说明 Vit 可以装载并操作第三方效果器；它不随安装包提供。
