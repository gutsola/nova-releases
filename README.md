# Nova

<p align="center">
  <strong>轻量、快速、高度灵活的桌面 AI Agent</strong><br>
  面向真实项目工作：连接你选择的模型，用工具推进任务，并把过程与结果清晰呈现。
</p>

<p align="center">
  <a href="README_en.md">English</a> ·
  <a href="https://github.com/gutsola/nova-releases/releases/latest">⬇️ 下载最新版</a> ·
  <a href="#功能亮点">✨ 功能亮点</a> ·
  <a href="#性能实测">⚡ 性能实测</a> ·
  <a href="#支持平台">💻 支持平台</a>
</p>

## ✨ 功能亮点

- ⚡ **轻快省资源**：快速启动，低内存与 CPU 占用；适合日常项目协作。
- 🔌 **模型自由组合**：内置支持 OpenAI、Anthropic、DeepSeek、Google AI、通义千问、智谱、月之暗面、百度千帆、火山引擎、MiniMax、Mistral AI、OpenRouter 等主流厂商，也可添加自定义供应商。
- 🧩 **灵活协议配置**：支持 OpenAI Chat Completions、OpenAI Responses API 与 Anthropic Messages；一键拉取模型列表，并可测试流式连接、查看延迟。
- 📊 **结果可视化**：通过内联图表直观呈现数据与分析结果。
- 🛠️ **工具与扩展**：使用文件、命令、网页等工具；支持 MCP、插件、Agent Skills 与操作审批。
- ⏱️ **自动化与办公**：安排自动化任务，并读取、创建和编辑 DOCX、XLSX、PPTX 文件。

## 🖼️ 界面预览

<table>
  <tr>
    <td width="50%"><img src="images/ScreenShot_nova主界面.png" alt="Nova 主界面"><br><sub>项目工作区与 Agent 对话</sub></td>
    <td width="50%"><img src="images/ScreenShot_nova可视化演示.png" alt="Nova 可视化演示"><br><sub>内联图表与数据可视化</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/ScreenShot_nova模型设置页.png" alt="Nova 模型设置"><br><sub>多供应商与模型配置</sub></td>
    <td width="50%"><img src="images/ScreenShot_nova自动化.png" alt="Nova 自动化"><br><sub>自动化任务管理</sub></td>
  </tr>
</table>

## ⚡ 性能实测

### 桌面性能

本地测试，数值越低越好。

| 指标 | Trae | OpenCode | **Nova** |
| :--- | ---: | ---: | ---: |
| 启动时间 | 5.4 s | 6.2 s | **0.6 s** |
| 运行时内存 | 1,230 MB | 480 MB | **87 MB** |
| 运行时 CPU | 5% | 0.5% | **0.1%** |
| 安装包大小 | 460 MB | 265 MB | **28 MB** |

![Nova、Trae 与 OpenCode 桌面性能对比](images/performance-comparison.svg)

### 同模型任务耗时

相同提示词与 GPT-6-Luna 模型：Nova **40 秒**、OpenCode 1 分 20 秒、Trae 1 分 32 秒。

![相同提示词和 GPT-6-Luna 模型下的任务耗时对比](images/agent-task-duration.svg)

<sub>设备、版本、网络与运行状态可能影响测试表现。</sub>

## 💻 支持平台

Windows x64（Windows 10 1703 / build 15063+） · macOS Apple Silicon · Linux x64

## ⬇️ 下载

前往 [GitHub Releases](https://github.com/gutsola/nova-releases/releases) 获取适用于你平台的版本。

## 🤝 社区与反馈

[提交问题或建议](https://github.com/gutsola/nova-releases/issues) · 加入微信群

<img src="images/wx-nova-group.png" width="220" alt="Nova 微信群二维码">
