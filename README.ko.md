<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Luma

**WinUI 3와 WebView2로 만든 Windows x64 브라우저입니다. 로컬 자동화는 포그라운드 확인과 사람의 승인 이후에만 실행하고, AI 작업은 보이는 Gemini 또는 Claude 탭으로 넘깁니다.**

[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](src/Luma/Luma.csproj)
[![WinUI 3](https://img.shields.io/badge/WinUI%203-5C2D91?style=flat-square&logo=windows&logoColor=white)](src/Luma/Luma.csproj)
[![WebView2](https://img.shields.io/badge/WebView2-0078D4?style=flat-square&logo=microsoftedge&logoColor=white)](src/Luma/Luma.csproj)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#빌드-및-빠른-시작)
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet&logoColor=white)](src/Luma/Luma.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Windows Build](https://img.shields.io/github/actions/workflow/status/homesweetlove/Luma/build.yml?branch=main&style=flat-square)](https://github.com/homesweetlove/Luma/actions/workflows/build.yml)

[아키텍처](docs/ARCHITECTURE.md) · [보안](docs/SECURITY.md) · [로드맵](docs/ROADMAP.md) · [Glass Home & Agent](docs/HOME_AND_AGENT.md) · [사례 연구](docs/ENGINEERING_CASE_STUDY.md)

</div>

> [!NOTE]
> **개발 프리뷰 — 소스만 공개합니다.** 서명된 설치 파일이나 안정 릴리스는 없습니다. 아래 명령으로 Windows x64에서 빌드하고, 자동화와 Vault는 먼저 민감하지 않은 데이터로 시험해 보세요. 실제 기기 호환성과 8 GB 성능은 아직 검증되지 않았습니다.

Luma는 먼저 개인용 브라우저입니다. WebView2가 페이지를 호스팅하고, 로컬 매크로, Foreground Watch, 타입이 있는 Vault는 네이티브 검사 뒤에 있습니다. 외부 AI는 검토된, 눈에 보이는 전달로 남습니다. 모델 텍스트가 실행 권한이 되지는 않습니다.

## 아키텍처

```mermaid
flowchart LR
    UI["Browser UI<br/>WinUI 3 + WebView2"] --> Engine["Local Automation Engine"]
    Engine --> Gate["Approval Gate"]
    Gate --> Handoff["AI Task Handoff"]
```

| 단계 | 실제로 실행되는 것 |
| --- | --- |
| Browser UI | 네이티브 WinUI 3 셸, 탭, `https://luma.local/home.html`의 Glass Home, 영구 WebView2 프로필 |
| Local Automation Engine | DOM 스냅샷, 클릭/탐색 기록, 검증된 JSON 매크로, 시각적 편집기, 이름 있는 로컬 라이브러리, Foreground Watch |
| Approval Gate | OS 포그라운드 창, 선택된 탭, 문서 식별, 네이티브 클릭 확인, 전달 전 재검사 |
| AI Task Handoff | 개인정보 필터가 적용된 프롬프트, 네이티브 검토, 보이는 Gemini/Claude 탭, 수동 붙여넣기/전송, 선택한 답변은 신뢰할 수 없는 텍스트로 취급 |

`AgentBrowserFacade`는 향후 어댑터를 위한 내부 구성 표면입니다. localhost, MCP 또는 다른 원격 제어 엔드포인트를 열지 않습니다.

## 주요 기능

**브라우징.** 여러 탭, 주소/검색창, 뒤로/앞으로/새로고침/홈, 팝업을 탭으로 처리, 비활성 탭 메모리의 최선 노력 절감. 시작 후 새 탭과 Home은 로컬 Glass Home 대시보드를 엽니다. 검색은 계속 Google을 사용합니다.

**Glass Home.** 즐겨찾기, 빠른 작업, SQLite 감사 로그의 최근 origin, 로컬 메모, 자동화 상태, 시계를 위한 로컬 위젯. 이 페이지는 뉴스, 날씨, 광고, 분석, 원격 JavaScript를 불러오지 않습니다.

**로컬 자동화.** 구조화된 DOM 스냅샷(보이는 대화형 요소 최대 500개). 기록은 현재 안전한 탐색 URL과 클릭을 캡처합니다. 매크로는 `navigate`, `click`, `input`, `wait`, `retry`, `if`, `loop`를 지원하며, 시간, 작업, 중첩, 재시도, 선택자 모호성 한도가 있습니다. 저장된 매크로는 `%LOCALAPPDATA%\Luma\Macros` 아래에 있습니다. 시각적 편집기는 **Apply macro**가 전체 프로그램을 검증할 때까지 작업 복사본만 변경합니다.

**Foreground Watch.** 원래 탭과 origin에서 3초마다 정확한 표시 텍스트를 확인합니다. 즉시 감시는 30분 동안 유지되고, 예약 감시는 시간대가 있는 ISO 타임스탬프와 최대 24시간 창이 필요합니다. 자동 클릭도 **Click once**를 요청합니다. 선택적 매크로 재생은 확인된 클릭이 성공한 뒤에만 실행됩니다.

**Local Vault.** DPAPI로 보호되는 로그인, 주소, 결제 메타데이터 슬롯. 로그인 비밀값은 선택적으로 Windows Credential Manager를 사용할 수 있습니다. 채우기는 정확한 HTTPS origin을 요구하고, 폼을 제출하지 않으며, 전체 카드 번호, CVV/CVC, PIN 필드가 없습니다.

**보이는 AI.** Gemini와 Claude 전달은 수동입니다. 필터된 작업을 준비하고, 검토하고, 제공자 탭을 열고, 직접 복사/붙여넣기/전송한 뒤, 선택한 답변만 가져옵니다. **AI MACRO PLAN**은 선택된 JSON 배열을 받고, 입력 단계, 안전하지 않은 URL, self-heal을 거부하며, **Load for editing** 이후에만 계획을 불러옵니다. 재생은 별도의 동작으로 남습니다.

## 보안 / 승인 모델

Luma는 페이지 내용이나 모델 출력을 권한으로 취급하지 않습니다.

1. 선택된 문서를 관찰하고 정확한 DOM 대상을 검증합니다.
2. Luma 창이 OS 포그라운드 창이고, 해당 탭이 선택되어 있으며 로딩 중이 아니어야 합니다.
3. 클릭이 필요하면 네이티브 클릭 승인을 요청합니다.
4. 승인 후 문서 식별과 대상을 다시 검사합니다.
5. 한 번만 전달합니다. 이미 전달된 효과는 맹목적으로 재시도하지 않습니다.

게이트가 닫히면 매크로 재생이 중지됩니다. Watch 확인은 일시 중지되며 원래 일정 안에서 원래 탭에서 재개할 수 있습니다. 취소는 이미 실행된 탐색이나 스크립트를 되돌릴 수 없습니다.

평문 매크로 내보내기와 라이브러리 저장은 입력값 단계와, 쿼리·프래그먼트·포함된 자격 증명이 있는 탐색 URL을 거부합니다. 기록은 그런 URL을 건너뜁니다. 가져온 매크로는 여전히 메모리에 비공개 값을 둘 수 있습니다.

Luma에는 CAPTCHA, 패스키, OTP, 결제 인증 우회가 없습니다. 현재 인증된 원격 에이전트 전송, 자율 결제, 메일/캘린더 커넥터, 셸 도구, 숨겨진 예약 서비스를 제공하지 않습니다.

자세한 내용: [보안](docs/SECURITY.md) · [아키텍처](docs/ARCHITECTURE.md)

## 빌드 및 빠른 시작

요구 사항:

- Windows x64
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Windows App SDK 빌드 도구
- [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

앱 대상은 `net8.0-windows10.0.19041.0`입니다. `WindowsAppSDKSelfContained`는 `false`이므로, 패키지되지 않은 빌드를 실행하려면 Windows App SDK 런타임이 있어야 합니다.

```powershell
git clone https://github.com/homesweetlove/Luma.git
cd Luma

dotnet restore src/Luma/Luma.csproj -p:Platform=x64 --locked-mode
dotnet build src/Luma/Luma.csproj -c Release -p:Platform=x64 --no-restore
```

Visual Studio에서 `Luma.sln`을 열고 **x64** 구성으로 실행하거나, Release 빌드가 만든 `Luma.exe`를 실행하세요.

## 검증

GitHub Actions는 `main`에 대한 모든 푸시와 `main`을 대상으로 하는 모든 풀 리퀘스트에서 Windows Release 빌드와 behavioral, Vault, Foreground Watch, Home 회귀 검사를 실행합니다. [`.github/workflows/build.yml`](.github/workflows/build.yml)을 참고하세요.

Node.js 22가 있는 Windows x64에서의 로컬 검증:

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

이러한 콘솔 및 시뮬레이션 DOM 검사는 실제 사이트 호환성, 벤더 계정 흐름, 하드웨어 자원 한도를 입증하지 않습니다.

## 저장소 구조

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

| 경로 | 역할 |
| --- | --- |
| [`src/Luma/`](src/Luma/) | WinUI 3 브라우저, Glass Home, 매크로, watch, Vault, 보이는 AI 전달 |
| [`tests/`](tests/) | 콘솔 behavioral/Vault 하네스와 Node DOM 회귀 |
| [`docs/`](docs/) | 아키텍처, 보안 경계, 로드맵, Glass Home/에이전트 노트, 사례 연구 |
| [`skills/luma-browser/SKILL.md`](skills/luma-browser/SKILL.md) | 향후 에이전트 어댑터를 위한 제약 |
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | Windows CI |

## 라이선스

프로젝트가 작성한 소스 코드는 [MIT License](LICENSE)로 제공됩니다. 서드파티 의존성은 각자의 라이선스 조건을 유지합니다.
