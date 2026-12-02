# Mesures de performance de Leila

## Machine et observations de départ

Windows 11, Ryzen 5 7500F (6 cœurs, 12 threads), RTX 5070 (12 Go de VRAM), 32 Go de RAM. Relever le build Windows, le pilote NVIDIA, les options et l'empreinte de l'exécutable à la première campagne.

| Build observé par Magdi | FPS affichés | CPU | RAM | GPU | Rendu |
| --- | ---: | ---: | ---: | ---: | --- |
| Leila | ≈ 13 | 64–79 % | 65 % | 65–80 % | Satisfaisant |
| Mandy | 20–35 | ≈ 90 % | ≈ 82 % | ≈ 49 % | Anomalies de textures et de reflets |

Ces relevés sont indicatifs. La génération d'images et les différences de réglages empêchent d'en déduire les FPS natifs et de calculer un gain entre les deux builds. La référence compilée reste à mesurer.

## Isoler le profil d'essai

Le dossier d'installation contient les données de jeu, caches, journaux et exports JSON. Le lanceur lit aussi la configuration dans `%APPDATA%\Leila`. Pour le premier lancement de chaque build, isoler les trois chemins au niveau du processus. Depuis la racine du checkout qui contient la référence compilée, lancer dans PowerShell :

```powershell
$testRoot = Join-Path $env:LOCALAPPDATA 'LeilaTests\reference-9f22c1a'
$exe = (Resolve-Path '.\launcher\src-tauri\target\release\leila.exe').Path
$start = [System.Diagnostics.ProcessStartInfo]::new($exe)
$start.UseShellExecute = $false
$start.WorkingDirectory = Split-Path $exe -Parent
foreach ($item in @{
    APPDATA = 'roaming'
    LOCALAPPDATA = 'local'
    WEBVIEW2_USER_DATA_FOLDER = 'webview2'
}.GetEnumerator()) {
    $folder = Join-Path $testRoot $item.Value
    New-Item -ItemType Directory -Force -Path $folder | Out-Null
    $start.EnvironmentVariables[$item.Key] = $folder
}
[System.Diagnostics.Process]::Start($start) | Out-Null
```

Vérifier dans Library que le dossier d'installation est celui du profil d'essai (`local\Leila`) avant Play. Sélectionner uniquement des fichiers de jeu dont l'usage est autorisé. Si un scénario demande une sauvegarde, importer une copie dans le profil d'essai et garder la source intacte. Pendant la campagne, garder l'exécutable mesuré et ignorer les offres de mise à jour. [Paramètre de dossier WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/webview2-idl)

## Campagne de référence

1. Consigner le commit Leila, la base moteur, la clé du traducteur et le SHA-256 du lanceur. Conserver la même copie de sauvegarde initiale et relever le profil Series S ou X, la résolution, le préréglage et ses écarts, le ray tracing, le DLSS, la limite de FPS, le mode d'affichage et l'état du menu.
2. Désactiver la génération d'images dans le jeu, dans le lanceur et dans le pilote si elle y est activée. Garder les réglages graphiques et la méthode de capture identiques d'un build à l'autre. Mesurer séparément toute session avec génération d'images.
3. Chronométrer séparément le préchargement, le premier démarrage et le chargement d'une sauvegarde avec un nouveau dossier de test. Pour le jeu en régime établi, attendre la fin du préchargement et effectuer un passage d'échauffement. Garder les caches de chaque build dans son profil.
4. Faire trois passages de 60 s par scène depuis le même état, avec un parcours reproductible. Échantillonner une zone dense, un trajet de streaming et une scène présentant eau, reflets ou miroir. Comparer aussi les intérieurs, les ombres et la stabilité des textures aux mêmes emplacements et conditions d'éclairage.
5. Relever les FPS natifs, les temps de trame p50, p95 et p99, le nombre de trames au-delà de 100 ms et le pic de RAM/VRAM. Noter l'occupation CPU par cœur et GPU, ainsi que tout accroc visuel ou plantage. Conserver les captures et journaux dans le profil isolé, sans joindre de données privées au dépôt.

Le lanceur extrait de ses journaux des échantillons de FPS et en affiche une médiane et des percentiles, après filtrage par nombre de draws. Pour les percentiles de temps de trame, utiliser une capture trame par trame avec la génération d'images désactivée. Laisser la case vide si la mesure n'est pas disponible.

## Registre

| Date | Build et SHA-256 | Scène / passage | Cache | FPS natifs | p50 / p95 / p99 (ms) | > 100 ms | CPU / GPU | RAM / VRAM | Rendu, stabilité et journal |
| --- | --- | --- | --- | ---: | --- | ---: | --- | --- | --- |
| À mesurer | Référence `9f22c1a` | — | — | — | — | — | — | — | Compilation et essai en attente |

Objectif de validation à qualité comparable sur les trois scènes. Viser une médiane d'au moins 20 FPS natifs et un p95 au plus de 50 ms, puis viser 25 FPS et un p95 au plus de 40 ms. Ces seuils traduisent l'objectif de 20 à 25 FPS stables en critères reproductibles. Relever en parallèle le p99 et les saccades longues.
