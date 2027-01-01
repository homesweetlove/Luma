<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Luma

**Un navegador Windows x64 creado con WinUI 3 y WebView2 que ejecuta la automatización local solo después de una comprobación de primer plano y de la aprobación humana, y luego entrega el trabajo de IA a una pestaña visible de Gemini o Claude.**

[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](src/Luma/Luma.csproj)
[![WinUI 3](https://img.shields.io/badge/WinUI%203-5C2D91?style=flat-square&logo=windows&logoColor=white)](src/Luma/Luma.csproj)
[![WebView2](https://img.shields.io/badge/WebView2-0078D4?style=flat-square&logo=microsoftedge&logoColor=white)](src/Luma/Luma.csproj)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#compilación-e-inicio-rápido)
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet&logoColor=white)](src/Luma/Luma.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Windows Build](https://img.shields.io/github/actions/workflow/status/homesweetlove/Luma/build.yml?branch=main&style=flat-square)](https://github.com/homesweetlove/Luma/actions/workflows/build.yml)

[Arquitectura](docs/ARCHITECTURE.md) · [Seguridad](docs/SECURITY.md) · [Hoja de ruta](docs/ROADMAP.md) · [Glass Home & Agent](docs/HOME_AND_AGENT.md) · [Estudio de caso](docs/ENGINEERING_CASE_STUDY.md)

</div>

> [!NOTE]
> **Vista previa de desarrollo — solo código fuente.** No hay un instalador firmado ni una versión estable. Compile en Windows x64 con los comandos siguientes y pruebe primero la automatización y el Vault con datos no sensibles. La compatibilidad con dispositivos reales y el rendimiento con 8 GB siguen sin verificarse.

Luma es, ante todo, un navegador personal. WebView2 aloja las páginas; las macros locales, Foreground Watch y un Vault tipado quedan detrás de comprobaciones nativas. La IA externa sigue siendo una entrega revisada y visible. El texto del modelo nunca se convierte en autoridad de ejecución.

## Arquitectura

```mermaid
flowchart LR
    UI["Browser UI<br/>WinUI 3 + WebView2"] --> Engine["Local Automation Engine"]
    Engine --> Gate["Approval Gate"]
    Gate --> Handoff["AI Task Handoff"]
```

| Etapa | Qué se ejecuta realmente |
| --- | --- |
| Browser UI | Shell nativo WinUI 3, pestañas, Glass Home en `https://luma.local/home.html`, perfil persistente de WebView2 |
| Local Automation Engine | Instantáneas del DOM, grabación de clics/navegación, macros JSON validadas, editor visual, biblioteca local con nombre, Foreground Watch |
| Approval Gate | Ventana en primer plano del SO, pestaña seleccionada, identidad del documento, confirmación nativa del clic, nueva comprobación antes del envío |
| AI Task Handoff | Prompt filtrado por privacidad, revisión nativa, pestaña visible de Gemini/Claude, pegado/envío manual, la respuesta seleccionada se trata como texto no confiable |

`AgentBrowserFacade` es una superficie de composición interna para un adaptador futuro. No abre localhost, MCP ni ningún otro punto de control remoto.

## Capacidades clave

**Navegación.** Varias pestañas, barra de dirección/búsqueda, atrás/adelante/recargar/inicio, tratamiento de ventanas emergentes como pestañas y reducción de memoria de pestañas inactivas en la medida de lo posible. Tras el inicio, las pestañas nuevas y Home abren el panel local Glass Home. La búsqueda sigue usando Google.

**Glass Home.** Widgets locales para favoritos, acciones rápidas, orígenes recientes del registro de auditoría SQLite, una nota local, el estado de automatización y el reloj. La página no carga noticias, el tiempo, anuncios, analítica ni JavaScript remoto.

**Automatización local.** Instantáneas estructuradas del DOM (hasta 500 elementos interactivos visibles). La grabación captura actualmente URL de navegación seguras y clics. Las macros admiten `navigate`, `click`, `input`, `wait`, `retry`, `if` y `loop`, con límites de tiempo, operaciones, anidamiento, reintentos y ambigüedad de selectores. Las macros guardadas están en `%LOCALAPPDATA%\Luma\Macros`. El editor visual modifica una copia de trabajo hasta que **Apply macro** valida el programa completo.

**Foreground Watch.** Comprobaciones exactas del texto visible cada 3 segundos en la pestaña y el origen originales. Las vigilancias inmediatas duran 30 minutos; las programadas necesitan marcas de tiempo ISO con zona horaria y una ventana de como máximo 24 horas. El clic automático sigue pidiendo **Click once**. La reproducción opcional de macros solo se ejecuta después de un clic confirmado correcto.

**Local Vault.** Ranuras de inicio de sesión, dirección y metadatos de pago protegidas con DPAPI. Los secretos de inicio de sesión pueden usar opcionalmente Windows Credential Manager. El relleno exige un origen HTTPS exacto, nunca envía el formulario y no tiene campos para un número de tarjeta completo, CVV/CVC o PIN.

**IA visible.** La entrega a Gemini y Claude es manual: prepare una tarea filtrada, revísela, abra la pestaña del proveedor, copie/pegue/envíe usted mismo y luego importe solo la respuesta seleccionada. **AI MACRO PLAN** acepta un arreglo JSON seleccionado, rechaza pasos de entrada, URL inseguras y self-heal, y carga el plan solo después de **Load for editing**. La reproducción sigue siendo una acción aparte.

## Seguridad / modelo de aprobación

Luma no trata el contenido de la página ni la salida del modelo como permiso.

1. Observar el documento seleccionado y validar el destino exacto del DOM.
2. Exigir que la ventana de Luma sea la ventana en primer plano del SO, con esa pestaña seleccionada y sin estar cargando.
3. Pedir aprobación nativa del clic cuando se requiere un clic.
4. Volver a comprobar la identidad del documento y el destino después de la aprobación.
5. Enviar una sola vez. Un efecto ya enviado nunca se reintenta a ciegas.

La reproducción de macros se detiene si la puerta se cierra. Las comprobaciones de Watch se pausan y pueden reanudarse en la pestaña original dentro del horario original. La cancelación no puede deshacer una navegación o un script que ya se ejecutó.

La exportación de macros en texto plano y el guardado en la biblioteca rechazan pasos con valores de entrada y URL de navegación que contienen consultas, fragmentos o credenciales incrustadas. La grabación omite esas URL. Las macros importadas aún pueden conservar valores privados en memoria.

Luma no tiene omisión de CAPTCHA, passkey, OTP ni desafíos de pago. Actualmente no incluye un transporte remoto autenticado de agente, pago autónomo, conector de correo/calendario, herramienta de shell ni servicio oculto de reservas.

Detalles: [Seguridad](docs/SECURITY.md) · [Arquitectura](docs/ARCHITECTURE.md)

## Compilación e inicio rápido

Requisitos:

- Windows x64
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Herramientas de compilación de Windows App SDK
- [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

La aplicación apunta a `net8.0-windows10.0.19041.0`. `WindowsAppSDKSelfContained` es `false`, por lo que el runtime de Windows App SDK debe estar presente para iniciar la compilación sin empaquetar.

```powershell
git clone https://github.com/homesweetlove/Luma.git
cd Luma

dotnet restore src/Luma/Luma.csproj -p:Platform=x64 --locked-mode
dotnet build src/Luma/Luma.csproj -c Release -p:Platform=x64 --no-restore
```

Abra `Luma.sln` en Visual Studio y ejecute la configuración **x64**, o inicie el `Luma.exe` producido por la compilación Release.

## Verificación

GitHub Actions ejecuta una compilación Windows Release más comprobaciones de regresión behavioral, Vault, Foreground Watch y Home en cada push a `main` y en cada pull request dirigido a `main`. Consulte [`.github/workflows/build.yml`](.github/workflows/build.yml).

Verificación local en Windows x64 con Node.js 22:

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

Estas comprobaciones de consola y de DOM simulado no demuestran compatibilidad con sitios reales, flujos de cuenta de proveedores ni límites de recursos de hardware.

## Estructura del repositorio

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

| Ruta | Función |
| --- | --- |
| [`src/Luma/`](src/Luma/) | Navegador WinUI 3, Glass Home, macros, watch, Vault, entrega visible de IA |
| [`tests/`](tests/) | Arnés de consola behavioral/Vault y regresiones DOM con Node |
| [`docs/`](docs/) | Arquitectura, límite de seguridad, hoja de ruta, notas de Glass Home/agente, estudio de caso |
| [`skills/luma-browser/SKILL.md`](skills/luma-browser/SKILL.md) | Restricciones para cualquier adaptador de agente futuro |
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | CI de Windows |

## Licencia

El código fuente escrito para el proyecto se licencia bajo la [MIT License](LICENSE). Las dependencias de terceros conservan sus propios términos de licencia.
