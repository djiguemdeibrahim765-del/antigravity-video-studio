---
name: webapp-testing
description: >-
  Audite, corrige et teste automatiquement des scènes HTML/Three.js (score QA, 8 vérifications techniques,
  checklist visuelle 6 points et script Playwright Python) selon les règles de 05-webapp-testing/index.html.
  À utiliser quand l'utilisateur invoque /webapp-testing, fournit un rapport JSON "webapp-testing" ou un prompt
  de correction QA, ou demande de tester une scène 3D avant capture vidéo.
---

# Webapp Testing QA (Étape 5/5)

Référence locale : [05-webapp-testing/index.html](../../../05-webapp-testing/index.html).

## Entrées attendues

- Un prompt de correction commençant par `/webapp-testing`, ou
- Un rapport JSON `skill: "webapp-testing"` (`fileName`, `score`, `checks[]`), ou
- Le chemin d'un fichier `.html` (ex. scène Three.js générée à l'étape 1/5) à auditer et tester.

## Les 8 contrôles automatiques QA

1. **Structure HTML5** (`<!doctype html>` + `<meta name="viewport">`) — `WARN` si absent.
2. **Hook déterministe** `window.__setFrameTime(t)` — `FAIL` si absent.
3. **Métadonnées** `window.__SCENE_META__` (`duration`, `fps`, `width`, `height`) — `WARN` si absent.
4. **Capture PNG** : `preserveDrawingBuffer: true` sur `WebGLRenderer` — `WARN` si absent.
5. **Rendu cinématique** : `shadowMap.enabled = true` et `ACESFilmicToneMapping` — `WARN` si absent.
6. **API Three.js obsolètes** : absence de `sRGBEncoding`, `useLegacyLights`, `new THREE.Geometry` — `FAIL` si présent.
7. **Popups bloquantes** : absence de `alert(`, `confirm(`, `prompt(` — `FAIL` si présent.
8. **Balises `<script>` équilibrées** — `FAIL` si déséquilibrées *(attention : vérifier manuellement les faux positifs dus à `<\/script>` échappé dans une chaîne JS)*.

## Procédure

1. **Auditer le fichier cible** :
   - Évaluer les 8 points ci-dessus et calculer le score QA (`/100`, avec `PASS = 1`, `WARN = 0.5`, `FAIL = 0`).
   - Lister précisément les `FAIL` puis les `WARN` avec les lignes concernées.

2. **Corriger les anomalies** :
   - Appliquer des corrections ciblées jusqu'à éliminer tous les `FAIL` (et traiter les `WARN` pertinents) sans casser le rendu ni la logique d'animation.
   - Ne jamais remplacer `window.__setFrameTime(t)` par un timer non déterministe.

3. **Exécuter le test Playwright (si disponible)** :
   - Adapter le script `test_scene.py` au chemin réel du fichier HTML et échantillonner `[0, duration / 2, duration]` depuis `window.__SCENE_META__.duration` (ou `[0, 5, 10]` par défaut).
   - Capturer les PNG (`qa_frame_*.png`), relever toutes les erreurs console (`page.on("console", ...)`) et les erreurs runtime (`pageerror`).

4. **Valider la checklist visuelle avant export vidéo (6 points)** :
   - Zéro erreur rouge dans la console.
   - Sujet bien cadré à `0s`, milieu et fin.
   - Ombres douces non coupées sur le sol.
   - Fluidité stable (aucun lag / blocage).
   - Format exact vérifié (`16:9` ou `9:16`).
   - Synchro propre avec la voix off / script.
