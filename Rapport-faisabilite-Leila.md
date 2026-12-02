# Leila · Faisabilité du développement sans moteur

**2 décembre 2026** · Code inspecté au commit `9f22c1a`. La documentation de phase 1 est terminée dans la [PR #1](https://github.com/Mato-27/Leila/pull/1), vérifiée ouverte et non fusionnée. La compilation de la référence jouable reste bloquée.

## Décision

Le frontend React et les outils d’analyse de performances peuvent avancer indépendamment du moteur. Le lanceur Tauri est déjà conçu pour s’ouvrir avec une liste vide de ressources moteur. Une compilation complète de ce lanceur sur Windows reste à confirmer après installation de ses dépendances. Les travaux de rendu en jeu, de sauvegardes et de migration du moteur restent en attente.

## Ce qui a été vérifié

| Vérification | Résultat | Ce que couvre le résultat |
| --- | --- | --- |
| Génération des ressources et absence du moteur | Réussi sous Rust 1.98.1 x64 MSVC | La collecte de `build.rs` génère un tableau vide lorsque `resources/engine` est absent. Le module `engine.rs` réel renvoie `bundled() == false` et refuse `unpack()` avant toute écriture dans le dossier d’installation. Le harnais n’appelle pas `tauri_build`. |
| Lecture et agrégation des FPS des journaux | 3 tests réussis sous Rust 1.98.1 x64 MSVC | Deux tests existants de `system.rs` et un test sur un journal synthétique. Le test vérifie l’exclusion des lignes sous 1 000 draws et le minimum de 20 échantillons. Le harnais isole le code de traitement des appels au registre, à DXGI et à la sérialisation. |
| Frontend React/Vite | Bloqué avant compilation | `npm ci` échoue avec `ENOTFOUND` sur `registry.npmjs.org`. `npm run build` ne trouve ensuite pas `tsc`. |
| Lanceur Tauri et tests Cargo | Bloqués avant compilation | `cargo +1.98.1 test --locked --offline` et `cargo +1.98.1 build --locked --offline` échouent à la résolution de `regex`. Le précédent essai en ligne échouait à la résolution d’`index.crates.io`. |

Les tests ciblés ont utilisé un dossier temporaire et un journal synthétique. Aucun exécutable de jeu, DLL moteur ou manifeste `engine.txt` n’a été créé. Les tests ne valident ni la fenêtre WebView2 ni la chaîne Tauri complète.

## Développement indépendant

| Élément | Développement et validation possibles | Limite |
| --- | --- | --- |
| Interface React | Compiler TypeScript et Vite. Tester les composants et les états de Play, Library et Settings avec des données de test. | Vite seul ne fournit pas les commandes et événements IPC que `App.tsx` appelle au montage. Pour un test navigateur, utiliser `mockIPC` uniquement dans les tests. La fenêtre Tauri valide les commandes natives. |
| Lanceur Windows | Ouvrir la WebView, vérifier les écrans, les dialogues, la persistance des options dans un profil de test, l’écran de prérequis et le bouton de lancement désactivé. Les tests Rust existants couvrent aussi l’écriture XML, les téléchargements et les mises à jour au niveau unitaire. | `Play.tsx` affiche le message d’absence du moteur et désactive la carte de lancement. Charger un jeu, précompiler ses shaders et tester les sauvegardes demandent un moteur autorisé. |
| Mesure des performances | Tester hors jeu un lecteur de journaux et un outil séparé qui importe un CSV de trames. La bibliothèque standard Python suffit pour un traitement CSV et des tests unitaires avec des données synthétiques. | `system.rs` calcule des percentiles d’échantillons de FPS, pas des percentiles de temps de trame. Les temps de trame réels nécessitent une capture par image avec une définition de métrique et une version de collecteur documentées. |

Pour l’outil de mesure, contrôler les lignes invalides, les valeurs non finies, les sessions trop courtes et les CSV à plusieurs processus ou chaînes de présentation. Calculer p50, p95 et p99 des durées en millisecondes et le nombre de trames au-delà de 100 ms. Valider d’abord l’import sur un CSV synthétique puis sur une application graphique Windows dont l’usage est autorisé. Consigner le processus, la chaîne de présentation, la colonne mesurée et l’état de la génération d’images. Un relevé avec génération d’images activée ne suffit pas à estimer les FPS natifs. [API de test Tauri](https://v2.tauri.app/develop/tests/mocking/) · [PresentMon](https://github.com/GameTechDev/PresentMon)

## Reprendre sur le poste Windows

Utiliser une fenêtre PowerShell Windows ouverte hors de la session Codex actuelle. Celle-ci dispose de MSVC et de Rust, mais son réseau sortant est restreint. Un terminal local permet de vérifier les accès réels du poste et de garder les téléchargements, les artefacts et les diagnostics sur la machine. Le dépôt GitHub contient déjà le code et la documentation de la PR. Aucun transfert de fichiers du jeu ou de moteur n’est nécessaire.

**Prérequis** · Git, Node.js x64 compatible Vite 7 (`^20.19.0 || >=22.12.0` dans le lockfile), npm, Rustup avec un Rust x64 MSVC fonctionnel, Visual Studio Build Tools 2022 avec le développement C++ et un SDK Windows, Edge WebView2. Node 26.14.0 satisfait la contrainte. Rust 1.98.1 a exécuté les tests ciblés. Ces vérifications ne déterminent pas le Rust minimal de l’ensemble du lanceur. Python 3.12 est facultatif pour le lanceur et suffit pour un outil CSV utilisant la bibliothèque standard. [Vite 7](https://v7.vite.dev/guide/migration) · [Prérequis Windows de Tauri](https://v2.tauri.app/start/prerequisites/)

### 1. Vérifier la connexion et prendre une copie propre

Exécuter chaque étape après le succès de la précédente. Le chemin proposé suppose un nouveau dossier et la branche distante existante de la PR.

```powershell
git ls-remote https://github.com/Mato-27/Leila.git refs/heads/dev/leila-reference
npm.cmd ping --registry=https://registry.npmjs.org/
curl.exe --fail --silent --show-error https://index.crates.io/config.json

$repo = Join-Path $env:USERPROFILE 'Documents\Leila-lanceur-dev'
git clone --branch dev/leila-reference --single-branch https://github.com/Mato-27/Leila.git $repo
Set-Location $repo
git status --short --branch
git rev-parse --short HEAD
node.exe --version
npm.cmd --version
rustup toolchain list
```

Le commit attendu au moment du rapport est `a9352b6`. En cas de filtrage réseau sur le poste, utiliser uniquement les accès ou dépôts de paquets approuvés. `npm.cmd` permet d’utiliser npm sans charger le shim PowerShell `npm.ps1`.

### 2. Compiler le frontend, puis tester le lanceur Rust

```powershell
Set-Location (Join-Path $repo 'launcher')
npm.cmd ci
npm.cmd run build
Test-Path .\dist\index.html

Set-Location .\src-tauri
$env:RUSTUP_TOOLCHAIN = '1.98.1'
cargo fetch --locked
cargo test --locked
```

Si Rust 1.98.1 est absent du poste, l’installer par Rustup pour la cible `x86_64-pc-windows-msvc` avant de sélectionner la chaîne, ou utiliser une version x64 MSVC récente et relever sa version. Le réglage `RUSTUP_TOOLCHAIN` ci-dessus appartient au terminal courant. Une fois le cache Cargo rempli avec le même lockfile, `cargo test --locked --offline` permet un essai sans réseau. Le frontend reste disponible indépendamment du résultat Cargo. [Documentation Cargo fetch](https://doc.rust-lang.org/cargo/commands/cargo-fetch.html)

### 3. Compiler et ouvrir le lanceur seul

Depuis `launcher`, exécuter le build Tauri dans une copie propre. `--no-bundle` évite la génération d’un installateur. Le build cible le profil debug et réexécute le frontend via `beforeBuildCommand`.

```powershell
Set-Location (Join-Path $repo 'launcher')
if (Test-Path .\src-tauri\resources\engine) { throw 'Utilise une copie propre sans ressources moteur.' }
npm.cmd run tauri -- build --debug --no-bundle -- --locked
```

Chemin de sortie attendu si Cargo utilise ses paramètres par défaut — `launcher\src-tauri\target\debug\leila.exe`. Pour l’itération en direct, `npm.cmd run app` lance le serveur Vite et la WebView. Le port local 1430 est strict. Ces parcours restent à valider de bout en bout sur le poste. [Référence de la CLI Tauri](https://v2.tauri.app/reference/cli/)

Pour le premier lancement de l’exécutable, isoler la configuration de Leila et les données de WebView2 au niveau du processus. Tester sans sélectionner de dossier du jeu ni déclencher la mise à jour ou l’installation d’un prérequis depuis le lanceur.

```powershell
$exe = (Resolve-Path .\src-tauri\target\debug\leila.exe).Path
$profileRoot = Join-Path $env:LOCALAPPDATA 'LeilaTests\lanceur-seul'
$start = [System.Diagnostics.ProcessStartInfo]::new($exe)
$start.UseShellExecute = $false
$start.WorkingDirectory = Split-Path $exe -Parent
foreach ($name in @('APPDATA', 'LOCALAPPDATA', 'WEBVIEW2_USER_DATA_FOLDER')) {
    $folder = Join-Path $profileRoot $name
    New-Item -ItemType Directory -Force -Path $folder | Out-Null
    $start.EnvironmentVariables[$name] = $folder
}
[System.Diagnostics.Process]::Start($start) | Out-Null
```

Vérifier que la fenêtre s’ouvre, que Play signale le moteur absent et que son bouton principal est désactivé. Ouvrir Library et Settings, modifier une option, puis relancer avec le même profil pour vérifier la persistance. Vérifier les lockfiles avec `git diff --exit-code -- launcher/package-lock.json launcher/src-tauri/Cargo.lock` depuis la racine. Le fichier `leila.exe` de ce parcours est destiné aux tests du lanceur. Il partage son nom avec la future version jouable. [Dossier de données WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/webview2-idl)

Le partage des travaux peut rester dans le dépôt existant après validation locale. Un futur retour de test peut se limiter au commit, aux versions des outils et à la première erreur complète. Les caches de paquets, profils, journaux de jeu et binaires restent sur le poste.

## Provenance et conditions de réutilisation

| Périmètre | Décision | Éléments à vérifier |
| --- | --- | --- |
| Code du lanceur suivi dans `Mato-27/Leila` | Travailler sur les modules existants en respectant la GPL déclarée par le projet. Les outils de mesure peuvent être écrits à partir de spécifications publiques et de données synthétiques. | Conserver `LICENSE` et les avis applicables. Identifier les éventuels fichiers importés ou soumis à des conditions distinctes. |
| Dépendances publiques du lanceur | Installer les versions des lockfiles depuis le registre npm et crates.io. Le lockfile Cargo du lanceur ne déclare aucune dépendance Git. | Pour toute distribution, vérifier les licences et avis des versions embarquées. Les déclarations du lockfile npm guident l’inventaire. Les manifests et fichiers de licence des crates apportent les détails côté Rust. |
| Ressources, logos et DLL tiers | Réserver la redistribution aux fichiers dont les droits sont établis. Laisser de côté les couvertures locales, les fichiers de jeu et les DLL moteur pour le parcours lanceur seul. | Vérifier les droits image par image et licence par licence. Une licence de code à la racine ne suffit pas à établir les droits de chaque ressource. |
| Mandy et autres dérivés | Mettre de côté la copie de code moteur. Les documents publics d’architecture peuvent servir de référence pour une étude. | Avant tout portage, relever le chemin, le commit d’origine, les auteurs, la licence et la filiation de chaque fichier. Vérifier que le composant n’appartient pas aux sources retirées. |

Pour une distribution ultérieure, vérifier les obligations GPL v3 de conservation des avis, de signalement des modifications et de fourniture du code source correspondant quand un binaire couvert est distribué. La disponibilité d’un dépôt et une licence déclarée ne suffisent pas à établir l’origine d’un fichier. Les sources retirées restent exclues, y compris via des miroirs. [Texte de la GPL v3, sections 4 à 6](https://www.gnu.org/licenses/gpl-3.0.html) · [Avis de retrait GitHub](https://github.com/github/dmca/blob/master/2026/12/2026-12-01-take-two-2.md) · [Provenance déclarée du moteur Mandy](https://github.com/ProjectLeonida/mandy/tree/main/d3d12)

## Critère pour la prochaine étape

Le premier jalon est un build frontend et des tests Cargo réussis sur le poste Windows, suivis de l’ouverture du lanceur seul avec un profil isolé. Ce jalon suffit pour avancer sur l’interface et les outils de mesure. Une compilation jouable demande toujours une base moteur autorisée et une validation séparée du rendu et des sauvegardes.

Le dépôt local et la PR ont été vérifiés en lecture seule. Aucune branche expérimentale ni modification du moteur n’a été créée pour cette étude.
