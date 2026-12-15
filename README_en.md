# Nova

<p align="center">
  <strong>A lightweight, fast, and highly flexible desktop AI agent</strong><br>
  Built for real project work: connect your preferred models, use tools to get things done, and keep the process and results visible.
</p>

<p align="center">
  <a href="https://github.com/gutsola/nova-releases/releases/latest">⬇️ Download latest</a> ·
  <a href="#features">✨ Features</a> ·
  <a href="#benchmarks">⚡ Benchmarks</a> ·
  <a href="#platforms">💻 Platforms</a> ·
  <a href="README.md">简体中文</a>
</p>

## ✨ Features

- ⚡ **Fast and efficient**: Quick startup with low memory and CPU usage for everyday project work.
- 🔌 **Your choice of models**: Built-in providers include OpenAI, Anthropic, DeepSeek, Google AI, Qwen, Zhipu, Moonshot, Baidu Qianfan, Volcano Engine, MiniMax, Mistral AI, and OpenRouter. Custom providers are supported too.
- 🧩 **Flexible protocols**: OpenAI Chat Completions, OpenAI Responses API, and Anthropic Messages. Fetch model lists with one click, test streaming connectivity, and check latency.
- 📊 **Visual results**: Present data and analysis with inline charts.
- 🛠️ **Tools and extensions**: Work with files, commands, and the web; extend Nova with MCP servers, plugins, and Agent Skills, with configurable approval controls.
- ⏱️ **Automation and office documents**: Schedule recurring tasks and read, create, and edit DOCX, XLSX, and PPTX files.

## 🖼️ Screenshots

<table>
  <tr>
    <td width="50%"><img src="images/ScreenShot_nova主界面.png" alt="Nova main interface"><br><sub>Project workspace and agent conversation</sub></td>
    <td width="50%"><img src="images/ScreenShot_nova可视化演示.png" alt="Nova chart visualization"><br><sub>Inline charts and data visualization</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/ScreenShot_nova模型设置页.png" alt="Nova model settings"><br><sub>Provider and model configuration</sub></td>
    <td width="50%"><img src="images/ScreenShot_nova自动化.png" alt="Nova automation"><br><sub>Automation tasks</sub></td>
  </tr>
</table>

## ⚡ Benchmarks

### Desktop performance

One local test; lower is better.

| Metric | Trae | OpenCode | **Nova** |
| :--- | ---: | ---: | ---: |
| Startup time | 5.4 s | 6.2 s | **0.6 s** |
| Runtime memory | 1,230 MB | 480 MB | **87 MB** |
| Runtime CPU | 5% | 0.5% | **0.1%** |
| Download size | 460 MB | 265 MB | **28 MB** |

![Desktop performance comparison of Nova, Trae, and OpenCode](images/performance-comparison.svg)

### Task completion time with the same model

One test with the same prompt and GPT-6-Luna: Nova **40 s**, OpenCode 1 min 20 s, and Trae 1 min 32 s.

![Single-run task completion time using the same prompt and GPT-6-Luna model](images/agent-task-duration.svg)

<sub>These are single-run results. Hardware, versions, network conditions, and runtime state can affect performance.</sub>

## 💻 Platforms

Windows x64 (Windows 10 1703 / build 15063 or later) · macOS Apple Silicon · Linux x64

## ⬇️ Download

Get the package for your platform from [GitHub Releases](https://github.com/gutsola/nova-releases/releases/latest).

## 🤝 Community and feedback

[Report an issue or request a feature](https://github.com/gutsola/nova-releases/issues) · [Join the WeChat group](images/wx-nova-group.png)
