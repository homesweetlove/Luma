<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Luma

**WinUI 3 と WebView2 で構築した Windows x64 ブラウザです。ローカル自動化はフォアグラウンド確認と人の承認の後にだけ実行し、AI 作業は表示された Gemini または Claude のタブへ渡します。**

[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](src/Luma/Luma.csproj)
[![WinUI 3](https://img.shields.io/badge/WinUI%203-5C2D91?style=flat-square&logo=windows&logoColor=white)](src/Luma/Luma.csproj)
[![WebView2](https://img.shields.io/badge/WebView2-0078D4?style=flat-square&logo=microsoftedge&logoColor=white)](src/Luma/Luma.csproj)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#ビルドとクイックスタート)
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet&logoColor=white)](src/Luma/Luma.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Windows Build](https://img.shields.io/github/actions/workflow/status/homesweetlove/Luma/build.yml?branch=main&style=flat-square)](https://github.com/homesweetlove/Luma/actions/workflows/build.yml)

[アーキテクチャ](docs/ARCHITECTURE.md) · [セキュリティ](docs/SECURITY.md) · [ロードマップ](docs/ROADMAP.md) · [Glass Home & Agent](docs/HOME_AND_AGENT.md) · [ケーススタディ](docs/ENGINEERING_CASE_STUDY.md)

</div>

> [!NOTE]
> **開発プレビュー — ソースのみ。** 署名済みインストーラーや安定版リリースはありません。以下のコマンドで Windows x64 上にビルドし、自動化と Vault はまず機微でないデータで試してください。実機互換性と 8 GB での性能はまだ未検証です。

Luma はまず個人用ブラウザです。WebView2 がページをホストし、ローカルマクロ、Foreground Watch、型付き Vault はネイティブ検査の背後にあります。外部 AI は、レビュー済みで目に見える引き渡しのままです。モデルのテキストが実行権限になることはありません。

## アーキテクチャ

```mermaid
flowchart LR
    UI["Browser UI<br/>WinUI 3 + WebView2"] --> Engine["Local Automation Engine"]
    Engine --> Gate["Approval Gate"]
    Gate --> Handoff["AI Task Handoff"]
```

| 段階 | 実際に動作するもの |
| --- | --- |
| Browser UI | ネイティブ WinUI 3 シェル、タブ、`https://luma.local/home.html` の Glass Home、永続 WebView2 プロファイル |
| Local Automation Engine | DOM スナップショット、クリック/ナビゲーション記録、検証済み JSON マクロ、ビジュアルエディター、名前付きローカルライブラリ、Foreground Watch |
| Approval Gate | OS フォアグラウンドウィンドウ、選択中のタブ、ドキュメント同一性、ネイティブのクリック確認、ディスパッチ前の再確認 |
| AI Task Handoff | プライバシーフィルター済みプロンプト、ネイティブレビュー、表示された Gemini/Claude タブ、手動の貼り付け/送信、選択した返信は信頼できないテキストとして扱う |

`AgentBrowserFacade` は将来のアダプター向けの内部構成面です。localhost、MCP、その他のリモート制御エンドポイントは開きません。

## 主な機能

**ブラウジング。** 複数タブ、アドレス/検索バー、戻る/進む/再読み込み/ホーム、ポップアップのタブ化、非アクティブタブのメモリ削減（ベストエフォート）。起動後、新しいタブと Home はローカルの Glass Home ダッシュボードを開きます。検索は引き続き Google を使います。

**Glass Home。** お気に入り、クイックアクション、SQLite 監査ログの最近の origin、ローカルメモ、自動化ステータス、時計のためのローカルウィジェット。このページはニュース、天気、広告、分析、リモート JavaScript を読み込みません。

**ローカル自動化。** 構造化された DOM スナップショット（表示中の対話要素は最大 500）。記録は現在、安全なナビゲーション URL とクリックを取得します。マクロは `navigate`、`click`、`input`、`wait`、`retry`、`if`、`loop` をサポートし、時間、操作、入れ子、再試行、セレクター曖昧性の上限があります。保存済みマクロは `%LOCALAPPDATA%\Luma\Macros` にあります。ビジュアルエディターは、**Apply macro** がプログラム全体を検証するまで作業コピーだけを変更します。

**Foreground Watch。** 元のタブと origin で、3 秒ごとに正確な表示テキストを確認します。即時ウォッチは 30 分続き、スケジュール済みウォッチにはタイムゾーン付き ISO タイムスタンプと最大 24 時間のウィンドウが必要です。自動クリックでも **Click once** を求めます。任意のマクロ再生は、確認済みクリックが成功した後にだけ実行されます。

**Local Vault。** DPAPI で保護されたログイン、住所、支払いメタデータのスロット。ログイン秘密情報は任意で Windows Credential Manager を使えます。入力には正確な HTTPS origin が必要で、フォームは送信せず、完全なカード番号、CVV/CVC、PIN のフィールドはありません。

**表示された AI。** Gemini と Claude への引き渡しは手動です。フィルター済みタスクを準備し、レビューし、プロバイダーのタブを開き、自分でコピー/貼り付け/送信し、選択した返信だけを取り込みます。**AI MACRO PLAN** は選択された JSON 配列を受け取り、入力ステップ、安全でない URL、self-heal を拒否し、**Load for editing** の後にだけ計画を読み込みます。再生は別の操作のままです。

## セキュリティ / 承認モデル

Luma はページ内容やモデル出力を許可として扱いません。

1. 選択中のドキュメントを観察し、正確な DOM 対象を検証します。
2. Luma ウィンドウが OS フォアグラウンドウィンドウであり、そのタブが選択されていて読み込み中でないことを要求します。
3. クリックが必要なときはネイティブのクリック承認を求めます。
4. 承認後にドキュメント同一性と対象を再確認します。
5. 一度だけディスパッチします。ディスパッチ済みの効果を盲目的に再試行することはありません。

ゲートが閉じるとマクロ再生は停止します。Watch の確認は一時停止し、元のスケジュール内で元のタブ上で再開できます。キャンセルは、すでに実行されたナビゲーションやスクリプトを取り消せません。

平文マクロのエクスポートとライブラリ保存は、入力値ステップと、クエリ、フラグメント、埋め込み資格情報を含むナビゲーション URL を拒否します。記録はそうした URL をスキップします。インポートしたマクロは、メモリ上に非公開の値を保持したままにできます。

Luma には CAPTCHA、パスキー、OTP、支払いチャレンジの回避はありません。現時点では、認証済みリモートエージェント転送、自律チェックアウト、メール/カレンダーコネクター、シェルツール、隠れた予約サービスは同梱していません。

詳細: [セキュリティ](docs/SECURITY.md) · [アーキテクチャ](docs/ARCHITECTURE.md)

## ビルドとクイックスタート

要件:

- Windows x64
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Windows App SDK のビルドツール
- [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

アプリのターゲットは `net8.0-windows10.0.19041.0` です。`WindowsAppSDKSelfContained` は `false` なので、パッケージ化されていないビルドを起動するには Windows App SDK ランタイムが必要です。

```powershell
git clone https://github.com/homesweetlove/Luma.git
cd Luma

dotnet restore src/Luma/Luma.csproj -p:Platform=x64 --locked-mode
dotnet build src/Luma/Luma.csproj -c Release -p:Platform=x64 --no-restore
```

Visual Studio で `Luma.sln` を開いて **x64** 構成で実行するか、Release ビルドが生成した `Luma.exe` を起動してください。

## 検証

GitHub Actions は、`main` へのすべてのプッシュと `main` を対象とするすべてのプルリクエストで、Windows Release ビルドと behavioral、Vault、Foreground Watch、Home の回帰チェックを実行します。[`.github/workflows/build.yml`](.github/workflows/build.yml) を参照してください。

Node.js 22 がある Windows x64 でのローカル検証:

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

これらのコンソールおよびシミュレート DOM チェックは、実サイト互換性、ベンダーのアカウントフロー、ハードウェア資源上限を証明しません。

## リポジトリ構成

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

| パス | 役割 |
| --- | --- |
| [`src/Luma/`](src/Luma/) | WinUI 3 ブラウザ、Glass Home、マクロ、watch、Vault、表示された AI 引き渡し |
| [`tests/`](tests/) | コンソールの behavioral/Vault ハーネスと Node DOM 回帰 |
| [`docs/`](docs/) | アーキテクチャ、セキュリティ境界、ロードマップ、Glass Home/エージェントのメモ、ケーススタディ |
| [`skills/luma-browser/SKILL.md`](skills/luma-browser/SKILL.md) | 将来のエージェントアダプター向けの制約 |
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | Windows CI |

## ライセンス

プロジェクトが作成したソースコードは [MIT License](LICENSE) の下で提供されます。サードパーティ依存関係はそれぞれのライセンス条件を保持します。
