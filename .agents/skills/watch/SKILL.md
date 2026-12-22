---
name: watch
description: >-
  Analyse une vidéo de référence ou un export Watch Video Analyzer (VIDEO.md, JSON "watch-video-analyzer"
  et marqueurs horodatés) pour planifier la reproduction ou les corrections plan par plan. À utiliser quand
  l'utilisateur invoque /watch, partage un fichier VIDEO.md ou des marqueurs horodatés issus de 02-watch-analyzer/index.html.
---

# Watch Video Analyzer (Étape 2/5)

Référence locale : [02-watch-analyzer/index.html](../../../02-watch-analyzer/index.html).

> Note : le nom de la commande est `/watch` pour correspondre exactement au prompt généré par l'interface d'export de `02-watch-analyzer/index.html` (le JSON exporté porte `skill: "watch-video-analyzer"`).

## Entrées attendues

- Un prompt exporté commençant par `/watch`, ou
- Un fichier `VIDEO.md` / JSON (`skill: "watch-video-analyzer"`) contenant `fileName`, `durationSeconds`, `resolution` et `markers[]`, ou
- Le chemin d'une vidéo locale à analyser.

## Catégories de marqueurs

- `Plan / Coupe` : découpage, ouverture, transitions, raccords.
- `Mouvement caméra` : push-in, travelling, orbite, vitesse, easing.
- `Style / Lumière` : ambiance, rim light, contraste, palette, textures.
- `Audio / Voix` : synchronisation voix off, rythme, points d'accent.
- `À corriger` : bugs visuels, ombres coupées, cadrage, artefacts.

## Procédure

1. **Collecter ou structurer l'analyse** :
   - Si l'utilisateur fournit déjà `VIDEO.md`, JSON ou des marqueurs, les trier chronologiquement et préserver les horodatages exacts (`MM:SS.mmm`).
   - Si l'utilisateur fournit une vidéo locale sans marqueurs : inspecter les métadonnées/frames si `ffprobe`/`ffmpeg` sont disponibles, ou l'inviter à l'ouvrir en local dans `02-watch-analyzer/index.html` pour générer la planche de 6 keyframes et exporter `VIDEO.md`.

2. **Produire un plan d'action exploitable** :
   - Synthétiser la fiche technique (`durée`, `résolution`, `nombre de marqueurs`).
   - Regrouper les observations par priorité :
     1. Points `À corriger` (bloquants avant rendu final).
     2. Structure `Plan / Coupe` et `Mouvement caméra` (à transmettre vers `/shot-director`).
     3. Direction `Style / Lumière` (à transmettre vers `/rea-video-style`).
     4. Repères `Audio / Voix` pour caler les durées dans `/threejs-studio-3d`.

3. **Vérifier la cohérence** :
   - S'assurer qu'aucun marqueur ne dépasse la durée totale de la vidéo.
   - Confirmer que chaque observation `À corriger` dispose d'une action corrective concrète.
   - Si demandé, écrire ou mettre à jour le fichier `VIDEO.md` au format exact de l'outil.
