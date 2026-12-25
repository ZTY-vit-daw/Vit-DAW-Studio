# 第三方声明

> **状态：草案。** 以下条目根据 1.2 版安装包的随包说明整理，尚未逐项核对许可原文，也没有补全全部依赖。发布前需要补全。

Vit DAW 包含以下第三方组件。各组件的著作权归其权利人所有，并按各自的许可提供。

## 与音频内核链接的组件

| 组件 | 许可 | 说明 |
|---|---|---|
| Tracktion Engine | GPL-3.0 或商业许可 | VitApp 音频内核基于它构建 |
| JUCE | GPL-3.0 或商业许可 | 随 Tracktion Engine 一并使用 |
| VST3 SDK | Steinberg VST3 许可或 GPL-3.0 | VST3 插件宿主 |

## 随安装包分发的组件

| 组件 | 版本 | 许可 | 在包内的位置 |
|---|---|---|---|
| Godot | 4.6.1 | MIT | `tools\godot\` |
| Juicy SF | 3.1.0 | GPL-3.0 | `resources\vst3\juicysfplugin.vst3` |
| GeneralUser GS | 2.0.3 | GeneralUser GS License v2.0 | `resources\soundfonts\GeneralUser-GS.sf2` |
| Surge XT | 【待核对版本】 | GPL-3.0 | 安装器内嵌，仅当机器缺少时安装 |
| Microsoft Edge WebView2 Runtime | 【随安装器】 | Microsoft 可再分发条款 | 安装器内嵌 |
| Microsoft Visual C++ 2015–2022 x64 运行库 | 【随安装器】 | Microsoft 可再分发条款 | 安装器内嵌 |

Juicy SF 与 GeneralUser GS 的许可原文随包放在 `resources\licenses\`。

## 尚未补全

- 智能体（Go）的模块依赖及其许可
- 界面（React 等）的依赖及其许可
- 课例中使用的教材内容、《三十里铺》节奏参照与试听音频的权利情况
- 内核用到的其他第三方库

## 商标

FabFilter 与 Pro-Q 3 是 FabFilter Software Instruments 的商标。文档和截图中提到它们，只用来说明 Vit 可以装载并操作第三方效果器；它们不随安装包提供。
