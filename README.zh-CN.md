<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Luma

**使用 WinUI 3 和 WebView2 构建的 Windows x64 浏览器。本地自动化仅在前台检查和人工批准之后运行，然后将 AI 工作交给可见的 Gemini 或 Claude 标签页。**

[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](src/Luma/Luma.csproj)
[![WinUI 3](https://img.shields.io/badge/WinUI%203-5C2D91?style=flat-square&logo=windows&logoColor=white)](src/Luma/Luma.csproj)
[![WebView2](https://img.shields.io/badge/WebView2-0078D4?style=flat-square&logo=microsoftedge&logoColor=white)](src/Luma/Luma.csproj)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#构建与快速开始)
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet&logoColor=white)](src/Luma/Luma.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Windows Build](https://img.shields.io/github/actions/workflow/status/homesweetlove/Luma/build.yml?branch=main&style=flat-square)](https://github.com/homesweetlove/Luma/actions/workflows/build.yml)

[架构](docs/ARCHITECTURE.md) · [安全](docs/SECURITY.md) · [路线图](docs/ROADMAP.md) · [Glass Home & Agent](docs/HOME_AND_AGENT.md) · [案例研究](docs/ENGINEERING_CASE_STUDY.md)

</div>

> [!NOTE]
> **开发预览 — 仅提供源码。** 没有已签名的安装程序或稳定版本。请使用下方命令在 Windows x64 上构建，并先用非敏感数据试用自动化和 Vault。真实设备兼容性和 8 GB 性能仍未验证。

Luma 首先是一款个人浏览器。WebView2 承载页面；本地宏、Foreground Watch 和带类型的 Vault 位于原生检查之后。外部 AI 仍是经过审阅、可见的交接。模型文本永远不会成为执行权限。

## 架构

```mermaid
flowchart LR
    UI["Browser UI<br/>WinUI 3 + WebView2"] --> Engine["Local Automation Engine"]
    Engine --> Gate["Approval Gate"]
    Gate --> Handoff["AI Task Handoff"]
```

| 阶段 | 实际运行的内容 |
| --- | --- |
| Browser UI | 原生 WinUI 3 外壳、标签页、位于 `https://luma.local/home.html` 的 Glass Home、持久化 WebView2 配置文件 |
| Local Automation Engine | DOM 快照、点击/导航录制、经过验证的 JSON 宏、可视化编辑器、命名本地库、Foreground Watch |
| Approval Gate | 操作系统前台窗口、所选标签页、文档身份、原生点击确认、分发前复查 |
| AI Task Handoff | 经过隐私过滤的提示、原生审阅、可见的 Gemini/Claude 标签页、手动粘贴/发送、所选回复视为不可信文本 |

`AgentBrowserFacade` 是面向未来适配器的内部组合接口。它不会打开 localhost、MCP 或其他远程控制端点。

## 主要功能

**浏览。** 多标签页、地址/搜索栏、后退/前进/刷新/主页、将弹窗转为标签页，以及尽力降低非活动标签页的内存占用。启动后，新标签页和 Home 会打开本地 Glass Home 仪表板。搜索仍使用 Google。

**Glass Home。** 用于收藏夹、快捷操作、来自 SQLite 审计日志的最近 origin、本地笔记、自动化状态和时钟的本地小组件。该页面不加载新闻、天气、广告、分析或远程 JavaScript。

**本地自动化。** 结构化 DOM 快照（最多 500 个可见交互元素）。录制目前捕获安全的导航 URL 和点击。宏支持 `navigate`、`click`、`input`、`wait`、`retry`、`if` 和 `loop`，并带有时间、操作、嵌套、重试和选择器歧义限制。已保存的宏位于 `%LOCALAPPDATA%\Luma\Macros`。可视化编辑器在 **Apply macro** 验证整个程序之前只修改工作副本。

**Foreground Watch。** 在原始标签页和 origin 上每 3 秒进行一次精确的可见文本检查。即时监视持续 30 分钟；计划监视需要带时区的 ISO 时间戳，且窗口最长 24 小时。自动点击仍会请求 **Click once**。可选的宏回放仅在已确认的点击成功后运行。

**Local Vault。** 受 DPAPI 保护的登录、地址和支付元数据槽位。登录机密可选择使用 Windows Credential Manager。填充要求精确的 HTTPS origin，从不提交表单，并且没有完整卡号、CVV/CVC 或 PIN 字段。

**可见 AI。** Gemini 和 Claude 交接是手动的：准备经过过滤的任务、审阅它、打开提供商标签页、自行复制/粘贴/发送，然后仅导入所选回复。**AI MACRO PLAN** 接受选定的 JSON 数组，拒绝输入步骤、不安全 URL 和 self-heal，并且仅在 **Load for editing** 之后加载计划。回放仍是单独的操作。

## 安全 / 审批模型

Luma 不会把页面内容或模型输出当作许可。

1. 观察所选文档并验证精确的 DOM 目标。
2. 要求 Luma 窗口是操作系统前台窗口，且该标签页已选中并且未在加载。
3. 需要点击时请求原生点击批准。
4. 批准后复查文档身份和目标。
5. 只分发一次。已分发的效果绝不会被盲目重试。

如果门控关闭，宏回放会停止。Watch 检查会暂停，并可在原始计划内于原始标签页上恢复。取消无法撤销已经运行的导航或脚本。

明文宏导出和库保存会拒绝输入值步骤，以及包含查询、片段或嵌入凭据的导航 URL。录制会跳过这些 URL。导入的宏仍可能在内存中保存私有值。

Luma 没有 CAPTCHA、通行密钥、OTP 或支付验证绕过。目前不提供经过身份验证的远程代理传输、自主结账、邮件/日历连接器、shell 工具或隐藏的预订服务。

详情：[安全](docs/SECURITY.md) · [架构](docs/ARCHITECTURE.md)

## 构建与快速开始

要求：

- Windows x64
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Windows App SDK 构建工具
- [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

应用目标为 `net8.0-windows10.0.19041.0`。`WindowsAppSDKSelfContained` 为 `false`，因此启动未打包的构建时必须存在 Windows App SDK 运行时。

```powershell
git clone https://github.com/homesweetlove/Luma.git
cd Luma

dotnet restore src/Luma/Luma.csproj -p:Platform=x64 --locked-mode
dotnet build src/Luma/Luma.csproj -c Release -p:Platform=x64 --no-restore
```

在 Visual Studio 中打开 `Luma.sln` 并运行 **x64** 配置，或启动 Release 构建生成的 `Luma.exe`。

## 验证

GitHub Actions 会在每次推送到 `main` 以及每个以 `main` 为目标的拉取请求上运行 Windows Release 构建，以及 behavioral、Vault、Foreground Watch 和 Home 回归检查。参见 [`.github/workflows/build.yml`](.github/workflows/build.yml)。

在装有 Node.js 22 的 Windows x64 上进行本地验证：

```powershell
dotnet restore tests/Luma.Tests/Luma.Tests.csproj -p:Platform=x64 --locked-mode
dotnet build tests/Luma.Tests/Luma.Tests.csproj -c Release -p:Platform=x64 --no-restore

$env:LUMA_VAULT_TEST_SCRIPT_DIRECTORY = Join-Path $env:TEMP "luma-dom-tests"
New-Item -ItemType Directory -Force $env:LUMA_VAULT_TEST_SCRIPT_DIRECTORY | Out-Null
dotnet tests/Luma.Tests/bin/x64/Release/net8.0-windows10.0.19041.0/win-x64/Luma.Tests.dll
node tests/VaultAutofillTests.js $env:LUMA_VAULT_TEST_SCRIPT_DIRECTORY

node tests/ForegroundWatchTests.js
node tests/HomeDashboardTests.js
```

这些控制台和模拟 DOM 检查并不能证明真实站点兼容性、厂商账户流程或硬件资源限制。

## 仓库结构

```text
Luma.sln
README.md
README.ko.md
README.ja.md
README.zh-CN.md
README.es.md
README.de.md
README.fr.md
LICENSE
.github/workflows/build.yml
docs/
  ARCHITECTURE.md
  SECURITY.md
  ROADMAP.md
  HOME_AND_AGENT.md
  ENGINEERING_CASE_STUDY.md
  ENGINEERING_CASE_STUDY.ko.md
skills/luma-browser/SKILL.md
src/Luma/
  Luma.csproj
  App.xaml, MainWindow*.xaml(.cs)
  Models/
  Services/
tests/
  Luma.Tests/
  AutomationRuntimeTests.cs
  VaultTests.cs
  ForegroundWatchTests.js
  HomeDashboardTests.js
  VaultAutofillTests.js
```

| 路径 | 作用 |
| --- | --- |
| [`src/Luma/`](src/Luma/) | WinUI 3 浏览器、Glass Home、宏、watch、Vault、可见 AI 交接 |
| [`tests/`](tests/) | 控制台 behavioral/Vault 测试框架和 Node DOM 回归 |
| [`docs/`](docs/) | 架构、安全边界、路线图、Glass Home/代理说明、案例研究 |
| [`skills/luma-browser/SKILL.md`](skills/luma-browser/SKILL.md) | 未来任何代理适配器的约束 |
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | Windows CI |

## 许可证

项目自行编写的源代码采用 [MIT License](LICENSE)。第三方依赖保留各自的许可条款。
