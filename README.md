<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Luma

**A Windows x64 browser built with WinUI 3 and WebView2 that runs local automation only after a foreground check and human approval, then hands AI work to a visible Gemini or Claude tab.**

[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](src/Luma/Luma.csproj)
[![WinUI 3](https://img.shields.io/badge/WinUI%203-5C2D91?style=flat-square&logo=windows&logoColor=white)](src/Luma/Luma.csproj)
[![WebView2](https://img.shields.io/badge/WebView2-0078D4?style=flat-square&logo=microsoftedge&logoColor=white)](src/Luma/Luma.csproj)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#build--quickstart)
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet&logoColor=white)](src/Luma/Luma.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Windows Build](https://img.shields.io/github/actions/workflow/status/homesweetlove/Luma/build.yml?branch=main&style=flat-square)](https://github.com/homesweetlove/Luma/actions/workflows/build.yml)

[Architecture](docs/ARCHITECTURE.md) · [Security](docs/SECURITY.md) · [Roadmap](docs/ROADMAP.md) · [Glass Home & Agent](docs/HOME_AND_AGENT.md) · [Case study](docs/ENGINEERING_CASE_STUDY.md)

</div>

> [!NOTE]
> **Development preview — source only.** There is no signed installer or stable release. Build on Windows x64 with the commands below, and try automation and the Vault with non-sensitive data first. Real-device compatibility and 8 GB performance are still unverified.

Luma is a personal browser first. WebView2 hosts the pages; local macros, Foreground Watch, and a typed Vault sit behind native checks. External AI stays a reviewed, visible handoff. Model text never becomes execution authority.

## Architecture

```mermaid
flowchart LR
    UI["Browser UI<br/>WinUI 3 + WebView2"] --> Engine["Local Automation Engine"]
    Engine --> Gate["Approval Gate"]
    Gate --> Handoff["AI Task Handoff"]
```

| Stage | What actually runs |
| --- | --- |
| Browser UI | Native WinUI 3 shell, tabs, Glass Home at `https://luma.local/home.html`, persistent WebView2 profile |
| Local Automation Engine | DOM snapshots, click/navigation recording, validated JSON macros, visual editor, named local library, Foreground Watch |
| Approval Gate | OS-foreground window, selected tab, document identity, native click confirmation, recheck before dispatch |
| AI Task Handoff | Privacy-filtered prompt, native review, visible Gemini/Claude tab, manual paste/send, selected reply treated as untrusted text |

`AgentBrowserFacade` is an internal composition surface for a future adapter. It does not open a localhost, MCP, or other remote-control endpoint.

## Key Capabilities

**Browsing.** Multiple tabs, address/search bar, back/forward/reload/home, popup-to-tab handling, and best-effort inactive-tab memory reduction. New tabs and Home open the local Glass Home dashboard after startup. Search still uses Google.

**Glass Home.** Local widgets for favorites, quick actions, recent origins from the SQLite audit log, a local note, automation status, and the clock. The page loads no news, weather, ads, analytics, or remote JavaScript.

**Local automation.** Structured DOM snapshots (up to 500 visible interactive elements). Recording currently captures safe navigation URLs and clicks. Macros support `navigate`, `click`, `input`, `wait`, `retry`, `if`, and `loop`, with time, operation, nesting, retry, and selector-ambiguity limits. Saved macros live under `%LOCALAPPDATA%\Luma\Macros`. The visual editor mutates a working copy until **Apply macro** validates the whole program.

**Foreground Watch.** Exact visible-text checks every 3 seconds on the original tab and origin. Immediate watches last 30 minutes; scheduled watches need timezone-aware ISO timestamps and a window of at most 24 hours. Auto-click still asks for **Click once**. Optional macro replay runs only after a successful confirmed click.

**Local Vault.** DPAPI-protected login, address, and payment-metadata slots. Login secrets can optionally use Windows Credential Manager. Fill requires an exact HTTPS origin, never submits the form, and has no fields for a full card number, CVV/CVC, or PIN.

**Visible AI.** Gemini and Claude handoff is manual: prepare a filtered task, review it, open the provider tab, copy/paste/send yourself, then import only the selected reply. **AI MACRO PLAN** accepts a selected JSON array, rejects input steps, unsafe URLs, and self-heal, and loads the plan only after **Load for editing**. Replay remains a separate action.

## Security / Approval Model

Luma does not treat page content or model output as permission.

1. Observe the selected document and validate the exact DOM target.
2. Require the Luma window to be the OS foreground window, with that tab selected and not loading.
3. Ask for native click approval when a click is required.
4. Recheck document identity and the target after approval.
5. Dispatch once. A dispatched effect is never blindly retried.

Macro replay stops if the gate closes. Watch checks pause and can resume on the original tab within the original schedule. Cancellation cannot undo a navigation or script that already ran.

Plaintext macro export and library save refuse input-value steps and navigation URLs that contain queries, fragments, or embedded credentials. Recording skips those URLs. Imported macros can still hold private values in memory.

Luma has no CAPTCHA, passkey, OTP, or payment-challenge bypass. It does not currently ship an authenticated remote agent transport, autonomous checkout, mail/calendar connector, shell tool, or hidden reservation service.

Details: [Security](docs/SECURITY.md) · [Architecture](docs/ARCHITECTURE.md)

## Build & Quickstart

Requirements:

- Windows x64
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Windows App SDK build tooling
- [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

The app targets `net8.0-windows10.0.19041.0`. `WindowsAppSDKSelfContained` is `false`, so the Windows App SDK runtime must be present to launch the unpackaged build.

```powershell
git clone https://github.com/homesweetlove/Luma.git
cd Luma

dotnet restore src/Luma/Luma.csproj -p:Platform=x64 --locked-mode
dotnet build src/Luma/Luma.csproj -c Release -p:Platform=x64 --no-restore
```

Open `Luma.sln` in Visual Studio and run the **x64** configuration, or launch the `Luma.exe` produced by the Release build.

## Verification

GitHub Actions runs a Windows Release build plus behavioral, Vault, Foreground Watch, and Home regression checks on every push to `main` and every pull request targeting `main`. See [`.github/workflows/build.yml`](.github/workflows/build.yml).

Local verification on Windows x64 with Node.js 22:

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

These console and simulated-DOM checks do not prove live-site compatibility, vendor account flows, or hardware resource limits.

## Repository Layout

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

| Path | Role |
| --- | --- |
| [`src/Luma/`](src/Luma/) | WinUI 3 browser, Glass Home, macros, watch, Vault, visible AI handoff |
| [`tests/`](tests/) | Console behavioral/Vault harness and Node DOM regressions |
| [`docs/`](docs/) | Architecture, security boundary, roadmap, Glass Home/agent notes, case study |
| [`skills/luma-browser/SKILL.md`](skills/luma-browser/SKILL.md) | Constraints for any future agent adapter |
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | Windows CI |

## License

Project-authored source code is licensed under the [MIT License](LICENSE). Third-party dependencies retain their own license terms.
