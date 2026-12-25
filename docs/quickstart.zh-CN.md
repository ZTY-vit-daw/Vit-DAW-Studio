# 快速上手（Vit DAW Edu 1.2）

适用于安装包 `Vit_DAW_Edu_1.2_Setup.exe`，可从 [Release v1.2.0](https://github.com/ZTY-vit-daw/Vit-DAW-Studio/releases/tag/v1.2.0) 下载。

## 系统要求

- Windows 10（1809 及以上）或 Windows 11，x64。
- 安装与卸载需要管理员权限，全程一次 UAC。
- 以下端口需要空闲：7878（智能体 HTTP）、7879（VitShell 状态）、8787（VspHub）、5555 / 5556（内核 ZMQ）、4444 / 4445（DAW 前端 UDP）。端口被占用时智能体会退出，原因写在 `VitApp\Workspace\Logs\agent_last.log`。

## 安装

1. 双击 `Vit_DAW_Edu_1.2_Setup.exe`。安装包没有做代码签名，首次运行时 Windows SmartScreen 可能提示“Windows 已保护你的电脑”，点“更多信息”，再点“仍要运行”。安装目录可以修改，缺省是 `%LOCALAPPDATA%\Programs\Vit DAW Edu`；可以勾选是否创建桌面图标。
2. 安装器会检测并补装缺少的依赖：VC++ 2015–2022 x64 运行库、Microsoft Edge WebView2 Runtime、Surge XT VST3。已安装的会跳过。
3. 如果装过更早的 Vit DAW Edu 版本，先卸载再装 1.2。

## 启动

三种入口等价：桌面图标、开始菜单“Vit DAW Edu”、安装目录里的 `启动VitDAW.cmd`。三种入口都会自动找到随包课例，不需要任何参数。

启动顺序是 VitShell 主窗 → 智能体就绪 → 启动台 → 新建或打开工程，进入 DAW 工作台。首次启动要多做一次 Godot 导入，会多等十几秒。

## 自检

- 打开安装目录里的 `logs\launcher.log`，应能看到 `lesson-root=<安装目录>` 和 `corpus=3`。
- 如果出现 `bank_not_ready`，请把 `logs\launcher.log` 和 `VitApp\Workspace\Logs\` 一并反馈。

## 配置语言模型（可选）

安装包内不含任何 API Key。要使用对话、讲解等依赖模型的功能，在 `%USERPROFILE%\.vit\config.json` 写入：

```json
{ "baseUrl": "https://api.deepseek.com/v1", "apiKey": "<你自己的 key>", "defaultModel": "deepseek-flash" }
```

以上只是一个示例，`baseUrl`、`apiKey`、`defaultModel` 换成你所用的服务。配置文件以明文保存在本机，请求会发往你配置的服务地址。

不配置时，本地课例内容、判分、编辑器和试听音频照常可用，依赖模型的对话与讲解部分会如实降级。

## 可选：接入生成引擎

课例的“成曲”一步依赖 YuE2 生成引擎，安装包不随附。未配置时，这一步会如实返回“生成引擎不可用”，其余步骤不受影响。

需要时，在 `%USERPROFILE%\.vit\genapi_providers.json` 写入可达的引擎地址，或用环境变量 `VIT_GENAPI_CONFIG` 指定配置文件路径。

## 运行时数据

运行时状态隔离在安装目录内，卸载时会一并删除：

- `VitApp\Workspace\`：内核的工程区与日志
- `user-config\`：最近工程
- `logs\`：启动日志

例外是用户目录下的 `%USERPROFILE%\.vit\`：模型配置 `config.json`，以及新建的乐局工程默认保存的 `projects\`。

## 已知问题

见[发行说明](release-notes-1.2.0.zh-CN.md)。

## 卸载

Windows 设置 → 应用 → Vit DAW Edu → 卸载。卸载会删除安装目录，包括其中的运行时状态。
