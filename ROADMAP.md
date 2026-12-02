# Feuille de route de Leila

## Architecture au commit `9f22c1a`

| Composant | Rôle |
| --- | --- |
| `launcher/src` | React, TypeScript, Vite et Tailwind. `App.tsx` pilote les écrans Play, Library et Settings. `lib/api.ts` porte les commandes et événements Tauri. |
| `launcher/src-tauri` | Application Rust/Tauri. `lib.rs` expose les commandes, `config.rs` gère les options et les répertoires, `game_settings.rs` écrit le XML sous les données isolées, `launch.rs` pilote la préparation et le moteur. `system.rs` interroge le matériel et lit les journaux. `download.rs`, `prereqs.rs` et `update.rs` gèrent les téléchargements, prérequis et mises à jour. |
| `engine/BASE`, `engine/build.ps1` | Épinglent VIctory-NVIDIA à `9300875049fe674708747f12e1a5939344906de7`. Le script applique 32 patchs via `git am` puis exécute `cargo build --release --locked -p victory` avec la chaîne Rust du moteur. |
| `engine/patches` | Les patchs visent `apps/victory` pour l'exécution et le préchargement, `victory-loader` pour le chargement, les actions de jeu et les sauvegardes, `victory-hle` pour les services et entrées, `victory-gpu` pour D3D12, les files et la mémoire, `victory-shader` pour la traduction des shaders. La lecture des sources amont au commit fixé reste bloquée. |
| `engine/translator-key.ps1`, `launcher/src-tauri/build.rs`, `engine.rs` | Le script calcule l'identifiant du traducteur. Le build Rust embarque `resources/engine` dans le lanceur, qui extrait le moteur, son manifeste et les DLL AMD FidelityFX. |
| `scripts/release.ps1` | Automatisation de publication. Les builds locaux passent par `npm run release` depuis `launcher`. |

### Licences et provenance

- Leila fournit la GNU GPL v3 dans `LICENSE` et le manifeste Rust du lanceur précise `GPL-3.0-or-later`. Le dépôt Mandy contient également le texte de la GPL v3. Les avis des fichiers envisagés pour le portage seront vérifiés en phase 2. [Licence de Mandy](https://github.com/ProjectLeonida/mandy/blob/main/LICENSE)
- Le README de Leila indique que le moteur utilise également la GPL v3. La licence du commit amont reste à lire dans les sources autorisées. Le script recopie ce fichier dans la distribution locale.
- Le script épingle AMD FidelityFX au tag `v2.4.0`, vérifie les SHA-256 de deux DLL et joint la licence AMD. Streamline/DLSS et Agility SDK suivent leurs propres conditions. [Licence AMD FidelityFX](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/blob/v2.4.0/Kits/FidelityFX/docs/license.md)

## Phase 1 · Référence

- [x] Cartographier le dépôt local, lire le README, la licence et les scripts. Vérifier la structure des 32 patchs et la syntaxe des trois scripts PowerShell.
- [x] Ouvrir `dev/leila-reference` dans une copie de travail locale. Le répertoire `.git` du dépôt d'origine est en lecture seule dans la session.
- [x] Vérifier Git 2.56.1, Node 26.14.0, npm 11.21.3, Python 3.12.10, Visual Studio Build Tools 2022, SDK Windows et WebView2. Un programme minimal compile et s'exécute avec Rust 1.98.1 en x64 MSVC. La chaîne `stable` installée est incomplète. Le moteur exige sa propre version, encore à confirmer dans `rust-toolchain.toml` au commit épinglé.
- [ ] Obtenir un accès autorisé au moteur épinglé. GitHub renvoie HTTP 451 pour ce dépôt amont et le terminal ne résout pas GitHub. L'appel du script PowerShell est refusé par `AuthorizationManager`. Les protections restent actives. [Avis de retrait GitHub](https://github.com/github/dmca/blob/master/2026/12/2026-12-01-take-two-2.md)
- [ ] Installer les dépendances verrouillées. `npm ci` échoue sur `registry.npmjs.org` (`ENOTFOUND`) et `cargo fetch --locked` sur `index.crates.io`. Les caches locaux ne suffisent pas. La commande de release ne trouve pas la CLI Tauri et les tests Rust s'arrêtent à la résolution des dépendances.
- [ ] Compiler le moteur, vérifier le manifeste `engine.txt` et les DLL AMD, puis construire l'interface et le lanceur avec `npm ci` et `npm run release`. Depuis `launcher/src-tauri`, lancer `cargo test --locked`. Dans la copie moteur, exécuter les tests Rust pertinents sans fichiers de jeu, dont `cargo test --locked -p victory`.
- [ ] Vérifier que `launcher/src-tauri/target/release/leila.exe` est présent, relever sa taille et son SHA-256, puis ouvrir le lanceur sous profil isolé. Valider le démarrage en jeu et mesurer la référence selon `BENCHMARKS.md`.

## Phase 2 · Mod menu

Démarrer après validation de la référence. Inventorier les fonctions et dépendances de Mandy à une révision fixée. Les comparer au menu F4 de Leila, séparé entre rendu dans `victory-gpu`, collecte des entrées dans `victory-hle` et actions sur le thread du jeu dans `victory-loader`. Vérifier la licence et la provenance des fichiers candidats, puis porter les fonctions compatibles par petits lots. Vérifier à chaque lot la compilation, les entrées, la bascule F4, les actions hors ligne et les sauvegardes de test.

## Phase 3 · Performances

Après validation du menu, mesurer les temps de trame, le temps CPU des threads de rendu, l'attente des files et fences GPU, la traduction des shaders et la création des pipelines, les allocations et la pression RAM/VRAM, puis le volume et le coût des appels D3D12. Prioriser les goulots observés. Tester une hypothèse par changement et comparer à la référence à profil et qualité comparables. Conserver une modification après mesures reproductibles et vérification du rendu, des sauvegardes et de la stabilité.
