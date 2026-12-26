---
name: voiceover-sync
description: >-
  Prépare, synchronise et exporte la voix off d'une vidéo (style de voix, débit, tonalité, pauses, segments
  horodatés, JSON "voiceover-sync" et script Python Kokoro/API TTS) à partir de 06-voiceover-sync/index.html.
  À utiliser quand l'utilisateur invoque /voiceover-sync, fournit un voiceover-plan.json ou un prompt de
  synchro voix off, ou demande d'aligner une scène Three.js / shotlist sur la narration.
---

# Voiceover Sync (Outil Bonus 6/6)

Référence locale : [06-voiceover-sync/index.html](../../../06-voiceover-sync/index.html).

## Entrées attendues

- Un prompt exporté commençant par `/voiceover-sync`, ou
- Un fichier `voiceover-plan.json` (`skill: "voiceover-sync"` / `tool: "voiceover-sync"`) contenant `style`, `rate`, `pitch`, `pauseSeconds`, `totalDurationSeconds` et `segments[]` (`index`, `text`, `words`, `start`, `end`, `duration`), ou
- Un script texte brut à découper et chronométrer pour la narration.

## Styles de voix disponibles

- `doc` — **Documentaire calme & grave** (`rate: 0.92`, `pitch: 0.85`, `pause: 0.7s`)
- `short` — **Dynamique YouTube / Shorts** (`rate: 1.15`, `pitch: 1.05`, `pause: 0.25s`)
- `mystery` — **Mystère & Suspense** (`rate: 0.85`, `pitch: 0.75`, `pause: 1.1s`)
- `edu` — **Pédagogique & Clair** (`rate: 1.00`, `pitch: 1.00`, `pause: 0.5s`)

## Procédure

1. **Découper et chronométrer le script** :
   - Découper par phrase (`.`, `!`, `?` ou saut de ligne), compter les mots et estimer les bornes `[start → end]` à partir de `wordsPerSec = 2.45 * rate` (minimum `1.2s` par segment) plus `pauseSeconds` entre les phrases.
   - Si un fichier audio réel (WAV/MP3) est fourni, utiliser en priorité ses durées réelles mesurées (ex. via `ffprobe`) plutôt que l'estimation.

2. **Synchroniser avec le pipeline 3D** :
   - **Vers `/shot-director`** : faire correspondre chaque plan (ou groupe de plans) aux bornes exactes `[start → end]` des segments narrés.
   - **Vers `/threejs-studio-3d`** : aligner `window.__SCENE_META__.duration` sur `totalDurationSeconds` (ou sur la durée réelle de la piste audio).

3. **Génération audio commerciale (`generate_voice.py`)** :
   - Pour l'anglais local sans coût : **Kokoro-82M** (Apache 2.0, `kokoro>=0.9.4`, `soundfile`, `torch`, `espeak-ng`).
   - Pour le français commercial : connecter Azure AI Speech, Gemini TTS ou ElevenLabs (ne jamais coder de clé API en dur dans le dépôt).

4. **Valider la synchro** :
   - Vérifier que les segments ne se chevauchent pas, que `totalDurationSeconds` correspond à la fin du dernier segment, et que la shotlist couvre toute la durée de narration.
   - Enchaîner avec `/webapp-testing` pour confirmer le point de checklist visuelle « Synchro propre avec la voix off / script ».
