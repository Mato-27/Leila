# Instructions permanentes pour Leila

## Périmètre

- Travailler sur une branche dédiée à partir d'une révision identifiée. Garder `main` intacte. Faire des commits locaux ciblés et explicites après vérification. Toute publication, y compris un push, un tag distant ou une release, requiert l'accord de Magdi.
- Limiter le développement et les tests aux usages hors ligne et aux sources, dépendances et fichiers de jeu dont l'accès et l'usage sont autorisés. Garder actives les protections du système.
- Garder les fichiers originaux du jeu, les sauvegardes et les caches existants intacts. Pour les essais, utiliser un profil de lancement séparé et un répertoire d'installation par famille de builds. Utiliser uniquement des copies de sauvegardes pour les essais de compatibilité.
- Préserver le rendu de référence, en particulier les textures, les reflets, l'eau et les éclairages. Comparer les FPS natifs et les temps de trame à paramètres comparables avant de conserver une optimisation.

## Compilation et vérification

- `engine/BASE` fixe le commit du moteur. `engine/build.ps1` applique `engine/patches/*.patch` dans l'ordre et produit les ressources embarquées. Enregistrer toute modification pérenne du moteur dans les patchs suivis par Git. `engine/work` est une copie de travail générée.
- Employer la version Rust épinglée par le moteur, le linker MSVC x64 et un SDK Windows compatible. Le lanceur exige Node compatible avec Vite 7 et WebView2 à l'exécution. Installer les paquets npm avec `npm ci` et conserver les fichiers de verrouillage.
- Construire d'abord le moteur. Vérifier la révision, le SHA-256 de `victory.exe`, l'identifiant du traducteur et les ressources AMD avant de construire le lanceur. Un lanceur compilé avec des ressources moteur absentes ne constitue pas un build de référence.
- Dans `launcher`, `npm run release` compile le lanceur localement. `scripts/release.ps1` modifie les versions, commit, tague, pousse et publie. Le réserver aux publications autorisées.
- Exécuter les tests disponibles qui couvrent la modification et consigner précisément ceux que l'environnement bloque. Utiliser `BENCHMARKS.md` pour le protocole et les résultats. Confier à Magdi les essais en jeu qui demandent une validation visuelle ou de jouabilité.

## Réutilisation de code

- Le manifeste du lanceur déclare `GPL-3.0-or-later`. Conserver les licences, attributions et avis applicables à chaque contribution. Pour Mandy, établir la provenance et les conditions fichier par fichier avant tout portage.
- Traiter les DLL AMD FidelityFX, NVIDIA Streamline/DLSS et Microsoft Agility SDK selon leurs conditions propres. Le téléchargement et l'intégration suivent les versions, contrôles et licences prévus par le projet. Exclure les fichiers propriétaires du jeu et les ressources graphiques sans autorisation.

Voir [ROADMAP.md](ROADMAP.md) pour l'architecture, l'ordre des phases et les critères de validation.
