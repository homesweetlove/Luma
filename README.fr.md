<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

<div align="center">

# Luma

**Un navigateur Windows x64 construit avec WinUI 3 et WebView2, qui n’exécute l’automatisation locale qu’après une vérification de premier plan et une approbation humaine, puis transmet le travail d’IA à un onglet Gemini ou Claude visible.**

[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](src/Luma/Luma.csproj)
[![WinUI 3](https://img.shields.io/badge/WinUI%203-5C2D91?style=flat-square&logo=windows&logoColor=white)](src/Luma/Luma.csproj)
[![WebView2](https://img.shields.io/badge/WebView2-0078D4?style=flat-square&logo=microsoftedge&logoColor=white)](src/Luma/Luma.csproj)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#compilation-et-démarrage-rapide)
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet&logoColor=white)](src/Luma/Luma.csproj)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Windows Build](https://img.shields.io/github/actions/workflow/status/homesweetlove/Luma/build.yml?branch=main&style=flat-square)](https://github.com/homesweetlove/Luma/actions/workflows/build.yml)

[Architecture](docs/ARCHITECTURE.md) · [Sécurité](docs/SECURITY.md) · [Feuille de route](docs/ROADMAP.md) · [Glass Home & Agent](docs/HOME_AND_AGENT.md) · [Étude de cas](docs/ENGINEERING_CASE_STUDY.md)

</div>

> [!NOTE]
> **Aperçu de développement — code source uniquement.** Il n’y a pas d’installateur signé ni de version stable. Compilez sous Windows x64 avec les commandes ci-dessous, et essayez d’abord l’automatisation et le Vault avec des données non sensibles. La compatibilité avec des appareils réels et les performances avec 8 Go restent non vérifiées.

Luma est d’abord un navigateur personnel. WebView2 héberge les pages ; les macros locales, Foreground Watch et un Vault typé se trouvent derrière des contrôles natifs. L’IA externe reste un transfert examiné et visible. Le texte du modèle ne devient jamais une autorité d’exécution.

## Architecture

```mermaid
flowchart LR
    UI["Browser UI<br/>WinUI 3 + WebView2"] --> Engine["Local Automation Engine"]
    Engine --> Gate["Approval Gate"]
    Gate --> Handoff["AI Task Handoff"]
```

| Étape | Ce qui s’exécute réellement |
| --- | --- |
| Browser UI | Shell natif WinUI 3, onglets, Glass Home à `https://luma.local/home.html`, profil WebView2 persistant |
| Local Automation Engine | Instantanés DOM, enregistrement des clics/navigations, macros JSON validées, éditeur visuel, bibliothèque locale nommée, Foreground Watch |
| Approval Gate | Fenêtre au premier plan du système, onglet sélectionné, identité du document, confirmation native du clic, nouvelle vérification avant l’envoi |
| AI Task Handoff | Invite filtrée pour la confidentialité, examen natif, onglet Gemini/Claude visible, collage/envoi manuel, réponse sélectionnée traitée comme texte non fiable |

`AgentBrowserFacade` est une surface de composition interne pour un adaptateur futur. Elle n’ouvre ni localhost, ni MCP, ni aucun autre point de contrôle à distance.

## Fonctionnalités clés

**Navigation.** Plusieurs onglets, barre d’adresse/recherche, précédent/suivant/recharger/accueil, traitement des fenêtres contextuelles en onglets, et réduction au mieux de la mémoire des onglets inactifs. Après le démarrage, les nouveaux onglets et Home ouvrent le tableau de bord local Glass Home. La recherche utilise toujours Google.

**Glass Home.** Widgets locaux pour les favoris, les actions rapides, les origines récentes du journal d’audit SQLite, une note locale, l’état de l’automatisation et l’horloge. La page ne charge ni actualités, ni météo, ni publicités, ni analytique, ni JavaScript distant.

**Automatisation locale.** Instantanés DOM structurés (jusqu’à 500 éléments interactifs visibles). L’enregistrement capture actuellement les URL de navigation sûres et les clics. Les macros prennent en charge `navigate`, `click`, `input`, `wait`, `retry`, `if` et `loop`, avec des limites de temps, d’opérations, d’imbrication, de nouvelles tentatives et d’ambiguïté des sélecteurs. Les macros enregistrées se trouvent sous `%LOCALAPPDATA%\Luma\Macros`. L’éditeur visuel modifie une copie de travail jusqu’à ce que **Apply macro** valide le programme entier.

**Foreground Watch.** Vérifications exactes du texte visible toutes les 3 secondes sur l’onglet et l’origine d’origine. Les surveillances immédiates durent 30 minutes ; les surveillances planifiées nécessitent des horodatages ISO avec fuseau horaire et une fenêtre d’au plus 24 heures. Le clic automatique demande toujours **Click once**. La relecture facultative de macro ne s’exécute qu’après un clic confirmé réussi.

**Local Vault.** Emplacements de connexion, d’adresse et de métadonnées de paiement protégés par DPAPI. Les secrets de connexion peuvent éventuellement utiliser Windows Credential Manager. Le remplissage exige une origine HTTPS exacte, n’envoie jamais le formulaire, et n’a aucun champ pour un numéro de carte complet, un CVV/CVC ou un PIN.

**IA visible.** Le transfert vers Gemini et Claude est manuel : préparer une tâche filtrée, l’examiner, ouvrir l’onglet du fournisseur, copier/coller/envoyer soi-même, puis importer uniquement la réponse sélectionnée. **AI MACRO PLAN** accepte un tableau JSON sélectionné, refuse les étapes de saisie, les URL non sûres et le self-heal, et ne charge le plan qu’après **Load for editing**. La relecture reste une action distincte.

## Sécurité / modèle d’approbation

Luma ne traite pas le contenu de la page ni la sortie du modèle comme une permission.

1. Observer le document sélectionné et valider la cible DOM exacte.
2. Exiger que la fenêtre Luma soit la fenêtre au premier plan du système, avec cet onglet sélectionné et non en cours de chargement.
3. Demander une approbation native du clic lorsqu’un clic est requis.
4. Revérifier l’identité du document et la cible après l’approbation.
5. Envoyer une seule fois. Un effet déjà envoyé n’est jamais réessayé à l’aveugle.

La relecture de macro s’arrête si la porte se ferme. Les vérifications Watch se mettent en pause et peuvent reprendre sur l’onglet d’origine dans le planning d’origine. L’annulation ne peut pas défaire une navigation ou un script déjà exécuté.

L’export de macros en texte clair et l’enregistrement dans la bibliothèque refusent les étapes avec des valeurs de saisie et les URL de navigation qui contiennent des requêtes, des fragments ou des identifiants intégrés. L’enregistrement ignore ces URL. Les macros importées peuvent encore conserver des valeurs privées en mémoire.

Luma n’a aucun contournement de CAPTCHA, de passkey, d’OTP ou de défi de paiement. Il ne fournit actuellement ni transport d’agent distant authentifié, ni paiement autonome, ni connecteur mail/calendrier, ni outil shell, ni service de réservation caché.

Détails : [Sécurité](docs/SECURITY.md) · [Architecture](docs/ARCHITECTURE.md)

## Compilation et démarrage rapide

Prérequis :

- Windows x64
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Outils de compilation Windows App SDK
- [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

L’application cible `net8.0-windows10.0.19041.0`. `WindowsAppSDKSelfContained` vaut `false`, donc le runtime Windows App SDK doit être présent pour lancer la build non empaquetée.

```powershell
git clone https://github.com/homesweetlove/Luma.git
cd Luma

dotnet restore src/Luma/Luma.csproj -p:Platform=x64 --locked-mode
dotnet build src/Luma/Luma.csproj -c Release -p:Platform=x64 --no-restore
```

Ouvrez `Luma.sln` dans Visual Studio et exécutez la configuration **x64**, ou lancez le `Luma.exe` produit par la build Release.

## Vérification

GitHub Actions exécute une build Windows Release ainsi que des contrôles de régression behavioral, Vault, Foreground Watch et Home à chaque push vers `main` et à chaque pull request ciblant `main`. Voir [`.github/workflows/build.yml`](.github/workflows/build.yml).

Vérification locale sous Windows x64 avec Node.js 22 :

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

Ces contrôles console et DOM simulé ne prouvent ni la compatibilité avec des sites réels, ni les parcours de compte des fournisseurs, ni les limites de ressources matérielles.

## Structure du dépôt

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

| Chemin | Rôle |
| --- | --- |
| [`src/Luma/`](src/Luma/) | Navigateur WinUI 3, Glass Home, macros, watch, Vault, transfert d’IA visible |
| [`tests/`](tests/) | Harnais console behavioral/Vault et régressions DOM Node |
| [`docs/`](docs/) | Architecture, limite de sécurité, feuille de route, notes Glass Home/agent, étude de cas |
| [`skills/luma-browser/SKILL.md`](skills/luma-browser/SKILL.md) | Contraintes pour tout futur adaptateur d’agent |
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | CI Windows |

## Licence

Le code source rédigé pour le projet est sous [MIT License](LICENSE). Les dépendances tierces conservent leurs propres conditions de licence.
