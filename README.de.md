<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Luma

**Ein Windows-x64-Browser mit WinUI 3 und WebView2, der lokale Automatisierung erst nach einer Vordergrundprüfung und menschlicher Freigabe ausführt und KI-Arbeit dann an einen sichtbaren Gemini- oder Claude-Tab übergibt.**

[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](src/Luma/Luma.csproj)
[![WinUI 3](https://img.shields.io/badge/WinUI%203-5C2D91?style=flat-square&logo=windows&logoColor=white)](src/Luma/Luma.csproj)
[![WebView2](https://img.shields.io/badge/WebView2-0078D4?style=flat-square&logo=microsoftedge&logoColor=white)](src/Luma/Luma.csproj)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#build-und-schnellstart)
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet&logoColor=white)](src/Luma/Luma.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Windows Build](https://img.shields.io/github/actions/workflow/status/homesweetlove/Luma/build.yml?branch=main&style=flat-square)](https://github.com/homesweetlove/Luma/actions/workflows/build.yml)

[Architektur](docs/ARCHITECTURE.md) · [Sicherheit](docs/SECURITY.md) · [Roadmap](docs/ROADMAP.md) · [Glass Home & Agent](docs/HOME_AND_AGENT.md) · [Fallstudie](docs/ENGINEERING_CASE_STUDY.md)

</div>

> [!NOTE]
> **Entwicklungsvorschau — nur Quellcode.** Es gibt kein signiertes Installationsprogramm und keine stabile Veröffentlichung. Bauen Sie unter Windows x64 mit den folgenden Befehlen und testen Sie Automatisierung und den Vault zuerst mit nicht sensiblen Daten. Kompatibilität mit echten Geräten und Leistung bei 8 GB sind noch ungeprüft.

Luma ist zuerst ein persönlicher Browser. WebView2 hostet die Seiten; lokale Makros, Foreground Watch und ein typisierter Vault liegen hinter nativen Prüfungen. Externe KI bleibt eine geprüfte, sichtbare Übergabe. Modelltext wird niemals zur Ausführungsbefugnis.

## Architektur

```mermaid
flowchart LR
    UI["Browser UI<br/>WinUI 3 + WebView2"] --> Engine["Local Automation Engine"]
    Engine --> Gate["Approval Gate"]
    Gate --> Handoff["AI Task Handoff"]
```

| Stufe | Was tatsächlich läuft |
| --- | --- |
| Browser UI | Native WinUI-3-Shell, Tabs, Glass Home unter `https://luma.local/home.html`, persistentes WebView2-Profil |
| Local Automation Engine | DOM-Snapshots, Klick-/Navigationsaufzeichnung, validierte JSON-Makros, visueller Editor, benannte lokale Bibliothek, Foreground Watch |
| Approval Gate | OS-Vordergrundfenster, ausgewählter Tab, Dokumentidentität, native Klickbestätigung, erneute Prüfung vor dem Versand |
| AI Task Handoff | Datenschutzgefilterter Prompt, native Prüfung, sichtbarer Gemini-/Claude-Tab, manuelles Einfügen/Senden, ausgewählte Antwort als nicht vertrauenswürdiger Text |

`AgentBrowserFacade` ist eine interne Kompositionsfläche für einen künftigen Adapter. Sie öffnet weder localhost noch MCP oder einen anderen Fernsteuerungsendpunkt.

## Wichtige Funktionen

**Browsing.** Mehrere Tabs, Adress-/Suchleiste, Zurück/Vor/Neu laden/Startseite, Behandlung von Popups als Tabs und bestmögliche Speicherreduktion inaktiver Tabs. Nach dem Start öffnen neue Tabs und Home das lokale Glass-Home-Dashboard. Die Suche verwendet weiterhin Google.

**Glass Home.** Lokale Widgets für Favoriten, Schnellaktionen, letzte Origins aus dem SQLite-Auditprotokoll, eine lokale Notiz, Automatisierungsstatus und die Uhr. Die Seite lädt keine Nachrichten, kein Wetter, keine Werbung, keine Analytik und kein entferntes JavaScript.

**Lokale Automatisierung.** Strukturierte DOM-Snapshots (bis zu 500 sichtbare interaktive Elemente). Die Aufzeichnung erfasst derzeit sichere Navigations-URLs und Klicks. Makros unterstützen `navigate`, `click`, `input`, `wait`, `retry`, `if` und `loop` mit Grenzen für Zeit, Operationen, Verschachtelung, Wiederholungen und Selektor-Mehrdeutigkeit. Gespeicherte Makros liegen unter `%LOCALAPPDATA%\Luma\Macros`. Der visuelle Editor ändert eine Arbeitskopie, bis **Apply macro** das gesamte Programm validiert.

**Foreground Watch.** Exakte Prüfungen des sichtbaren Texts alle 3 Sekunden auf dem ursprünglichen Tab und Origin. Sofortige Watches dauern 30 Minuten; geplante Watches benötigen zeitzonenbewusste ISO-Zeitstempel und ein Fenster von höchstens 24 Stunden. Auto-Klick fragt weiterhin nach **Click once**. Optionale Makrowiederholung läuft nur nach einem erfolgreichen bestätigten Klick.

**Local Vault.** DPAPI-geschützte Slots für Anmeldung, Adresse und Zahlungsmetadaten. Anmeldegeheimnisse können optional Windows Credential Manager verwenden. Das Ausfüllen erfordert einen exakten HTTPS-Origin, sendet das Formular nie ab und hat keine Felder für eine vollständige Kartennummer, CVV/CVC oder PIN.

**Sichtbare KI.** Die Übergabe an Gemini und Claude ist manuell: eine gefilterte Aufgabe vorbereiten, prüfen, den Anbieter-Tab öffnen, selbst kopieren/einfügen/senden und dann nur die ausgewählte Antwort importieren. **AI MACRO PLAN** akzeptiert ein ausgewähltes JSON-Array, lehnt Eingabeschritte, unsichere URLs und Self-Heal ab und lädt den Plan erst nach **Load for editing**. Die Wiedergabe bleibt eine separate Aktion.

## Sicherheit / Freigabemodell

Luma behandelt Seiteninhalt oder Modellausgabe nicht als Erlaubnis.

1. Das ausgewählte Dokument beobachten und das genaue DOM-Ziel validieren.
2. Verlangen, dass das Luma-Fenster das OS-Vordergrundfenster ist, dieser Tab ausgewählt und nicht ladend ist.
3. Native Klickfreigabe anfordern, wenn ein Klick erforderlich ist.
4. Dokumentidentität und Ziel nach der Freigabe erneut prüfen.
5. Einmal versenden. Ein versendeter Effekt wird niemals blind wiederholt.

Die Makrowiederholung stoppt, wenn das Gate schließt. Watch-Prüfungen pausieren und können auf dem ursprünglichen Tab innerhalb des ursprünglichen Zeitplans fortgesetzt werden. Ein Abbruch kann eine bereits ausgeführte Navigation oder ein bereits ausgeführtes Skript nicht rückgängig machen.

Klartext-Makroexport und Bibliotheksspeicherung lehnen Eingabewert-Schritte und Navigations-URLs mit Abfragen, Fragmenten oder eingebetteten Anmeldedaten ab. Die Aufzeichnung überspringt solche URLs. Importierte Makros können weiterhin private Werte im Speicher halten.

Luma hat keine Umgehung für CAPTCHA, Passkey, OTP oder Zahlungsherausforderungen. Derzeit liefert es keinen authentifizierten Remote-Agent-Transport, keinen autonomen Checkout, keinen Mail-/Kalender-Connector, kein Shell-Tool und keinen versteckten Reservierungsdienst.

Details: [Sicherheit](docs/SECURITY.md) · [Architektur](docs/ARCHITECTURE.md)

## Build und Schnellstart

Voraussetzungen:

- Windows x64
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Build-Werkzeuge für Windows App SDK
- [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

Die App zielt auf `net8.0-windows10.0.19041.0`. `WindowsAppSDKSelfContained` ist `false`, daher muss die Windows-App-SDK-Laufzeit vorhanden sein, um den unverpackten Build zu starten.

```powershell
git clone https://github.com/homesweetlove/Luma.git
cd Luma

dotnet restore src/Luma/Luma.csproj -p:Platform=x64 --locked-mode
dotnet build src/Luma/Luma.csproj -c Release -p:Platform=x64 --no-restore
```

Öffnen Sie `Luma.sln` in Visual Studio und führen Sie die **x64**-Konfiguration aus, oder starten Sie die von dem Release-Build erzeugte `Luma.exe`.

## Überprüfung

GitHub Actions führt bei jedem Push auf `main` und bei jedem Pull Request gegen `main` einen Windows-Release-Build sowie Behavioral-, Vault-, Foreground-Watch- und Home-Regressionstests aus. Siehe [`.github/workflows/build.yml`](.github/workflows/build.yml).

Lokale Überprüfung unter Windows x64 mit Node.js 22:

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

Diese Konsolen- und simulierten DOM-Prüfungen belegen weder Live-Site-Kompatibilität noch Anbieter-Kontoabläufe oder Hardware-Ressourcengrenzen.

## Repository-Struktur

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

| Pfad | Rolle |
| --- | --- |
| [`src/Luma/`](src/Luma/) | WinUI-3-Browser, Glass Home, Makros, Watch, Vault, sichtbare KI-Übergabe |
| [`tests/`](tests/) | Konsolen-Harness für Behavioral/Vault und Node-DOM-Regressionen |
| [`docs/`](docs/) | Architektur, Sicherheitsgrenze, Roadmap, Glass-Home-/Agent-Notizen, Fallstudie |
| [`skills/luma-browser/SKILL.md`](skills/luma-browser/SKILL.md) | Einschränkungen für jeden künftigen Agent-Adapter |
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | Windows-CI |

## Lizenz

Der vom Projekt verfasste Quellcode steht unter der [MIT License](LICENSE). Drittanbieter-Abhängigkeiten behalten ihre eigenen Lizenzbedingungen.
