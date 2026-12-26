# Middle Perfect (ZablotPilot) — Mises à jour

Ce dépôt public permet au jeu de détecter automatiquement les nouvelles versions au lancement.

## Comment publier une nouvelle mise à jour (3 étapes)

1. **Dans Construct 3** : dans les propriétés du projet, incrémente `Version` (ex. `1.0.0.0` → `1.0.1.0`) puis exporte le jeu en WebView2 (`.zip`).
2. **Sur ce dépôt GitHub (onglet Releases)** : crée une nouvelle Release (ex. tag `v1.0.1.0`) et dépose le `.zip` de la nouvelle version.
3. **Dans `version.json`** : clique sur l'icône crayon (Edit), remplace `"version": "1.0.0.0"` par `"version": "1.0.1.0"` et enregistre.

Dès que les joueurs lanceront leur ancienne version, le bouton **MAJ disponible** apparaîtra automatiquement dans le menu principal et ouvrira directement la page de téléchargement !
