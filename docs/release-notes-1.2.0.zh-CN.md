# Vit DAW Edu 1.2.0

首个公开版本。

## 下载

| 文件 | 说明 |
|---|---|
| `Vit_DAW_Edu_1.2_Setup.exe` | Windows x64 安装包，1,030,247,470 字节（约 982 MiB） |
| `Vit_DAW_Edu_1.2.0_source-main_eacaacad5.zip` | 对应源码：主仓，含智能体、音频内核、扩展与打包脚本 |
| `Vit_DAW_Edu_1.2.0_source-frontend_f3b410c.zip` | 对应源码：DAW 前端，含 Godot 工程与 VitShell |
| `Vit_DAW_Edu_1.2.0_source-tracktion-engine_f1c55ca61.zip` | 对应源码：Tracktion Engine 与 JUCE |
| `Vit_DAW_Edu_1.2.0_LICENSES.zip` | 许可全文、第三方声明与依赖清单 |
| `SHA256SUMS.txt` | 以上各个文件的 SHA256 |

安装包的 SHA256：`63135a94d2b0c85cd5912390c25b1e4da37223b8c2c6f450ad79a6eb179806d8`

下载后请核对：

```powershell
Get-FileHash .\Vit_DAW_Edu_1.2_Setup.exe -Algorithm SHA256
```

## 许可与源代码

Vit DAW 按 [AGPL-3.0-or-later](https://github.com/ZTY-vit-daw/Vit-DAW-Studio/blob/main/LICENSE) 授权。本版本的对应源码是上表中的三份归档，分别对应主仓提交 `eacaacad5`、DAW 前端提交 `f3b410c` 和 Tracktion Engine 上游提交 `f1c55ca61`（内含 JUCE 8）。安装包里的第三方组件遵循各自的许可，见[第三方声明](https://github.com/ZTY-vit-daw/Vit-DAW-Studio/blob/main/THIRD_PARTY_NOTICES.md)。

## 版本信息

| | |
|---|---|
| 版本 | 1.2（安装器 `Vit_DAW_Edu_1.2_Setup.exe`） |
| 构建基线 | 主仓提交 `eacaacad5`（2026-12-06），DAW 前端提交 `f3b410c` |

## 系统要求

- Windows 10（1809 及以上）或 Windows 11，x64。
- 安装与卸载需要管理员权限，全程一次 UAC。
- 端口 7878、7879、8787、5555、5556、4444、4445 需要空闲。

## 本版内容

- 课例“旋律写作”：听与答、写、判分，共 21 步，由智能体引导。
- 示例工程。
- 随包音源：Juicy SF 3.1.0、GeneralUser GS 2.0.3。
- Godot 4.6.1 运行时随包，不需要另装 Godot。
- 安装器内嵌 VC++ 2015–2022 x64 运行库、Microsoft Edge WebView2 Runtime 和 Surge XT VST3，缺少时才安装。

## 安装与启动

见[快速上手](https://github.com/ZTY-vit-daw/Vit-DAW-Studio/blob/main/docs/quickstart.zh-CN.md)。

## 需要自行配置的部分

- **语言模型 API Key**：对话与讲解功能需要。安装包内不含任何 Key。在 `%USERPROFILE%\.vit\config.json` 配置；不配置时本地课例、判分、编辑器和试听照常可用。
- **生成引擎**：课例的“成曲”一步依赖 YuE2，不随包。未配置时该步如实返回不可用。
- **第三方效果器**：如 FabFilter Pro-Q 3，需自备授权。

## 已知问题

以下三个问题在 1.2 版中存在，已在 1.2 版之后的开发中修复，但修复不包含在本安装包里：

1. **均衡处理只写了增益、没有启用频段。** 在 Pro-Q 3 上只写入了一个频段的增益，频段没有启用，曲线是平的，听感没有变化，界面上看起来像是“只加载了效果器”。
2. **工程内的追问被误判为打开工程。** 已经进入工程后，带“加载”一类字样的反馈句（例如“可是我只看到你加载了效果器……”）会被当成打开工程的指令，直接返回“没找到叫「…」的工程”，没有经过模型。
3. **A/B 试听后停在等待状态。** 两个候选都 ready 之后，对话没有落到“等待你判断”的状态，而是扣住了已完成的一轮，随后的消息也被吞掉，用起来像是卡死。

其他限制：

- 安装包没有做代码签名。从网上下载后首次运行，Windows SmartScreen 可能提示“Windows 已保护你的电脑”，点“更多信息”，再点“仍要运行”。
- 对话流里的读回可能出现遗漏。读回是给创作者核对用的，工程的实际状态以内核读数为准。
- 如果机器上同时存在 `D:\Vit_DAW` 开发目录，智能体可能优先拉起开发目录里的内核。
- `rg` 等外部工具不在包内，依赖它们的功能取决于机器环境。

## 验证情况

如实列出已覆盖和未覆盖的部分。

**已通过**

- 构建基线上的单元测试：Go 构建 0 错误，117 个包测试 0 失败；WebUI 类型检查、单元测试（1679 个）与端到端场景（10 个）通过。
- 应用包完整性校验通过（11,231 个文件逐一核对 SHA256）。
- 应用包运行件上的真实栈回归（2026-12-06）：启动、课程试听 5/5、21 步课例流程，全部通过。

**未覆盖**

- 安装器的静默安装没有用脚本验证过。作者已在本机手动安装并运行过这个安装包。
- 安装目录上没有做人工耳听，以接口返回和实时电平为准。
- 课例第 19 步的生成结果长度三次不同（34.6 / 72.0 / 360.0 秒），只断言了非静音。
