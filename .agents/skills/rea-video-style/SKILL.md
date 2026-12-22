---
name: rea-video-style
description: >-
  Définit, applique et verrouille la direction artistique d'une vidéo (palette 5 couleurs par rôle, éclairage,
  rythme, transitions, typographie, règles visuelles et plans de référence) selon le format REAS de
  03-rea-video-style/index.html. À utiliser quand l'utilisateur invoque /rea-video-style, fournit un STYLE.md
  ou un JSON "rea-video-style", ou demande d'extraire/appliquer une charte visuelle vidéo.
---

# REA Video Style (Étape 3/5)

Référence locale : [03-rea-video-style/index.html](../../../03-rea-video-style/index.html).

## Entrées attendues

- Un prompt exporté depuis **REA Video Style**, ou
- Un fichier `STYLE.md` / JSON contenant `skill: "rea-video-style"` (`styleName`, `genre`, `lighting`, `pacingSeconds`, `transition`, `typography`, `palette`, `rules`, `shots`), ou
- Une image / référence visuelle à décliner en fiche de style REAS.

## Structure de la palette (5 rôles)

1. `Fond` — arrière-plan / fog / ciel.
2. `Surface` — socles, décors, panneaux secondaires.
3. `Accent 1` — sujet principal, CTA, éclairage clé ou point focal.
4. `Accent 2` — rim light, contre-point visuel, détails secondaires.
5. `Texte` — typographie, titres, surtitres et lisibilité.

## Procédure

1. **Verrouiller l'identité du style** :
   - Extraire ou confirmer : nom du style, genre (`Documentaire 3D`, `Tech Minimaliste`, `Cinéma Sombre`, `Éducatif Lumineux`), ambiance d'éclairage, durée moyenne par plan (`pacingSeconds`), transitions (`Coupe franche (Cut)`, `Match cut caméra`, `Fondu enchaîné court`, `Zoom / Whip pan`) et typographie.
   - Respecter strictement toutes les `rules` fournies (ex. pas de logos/textes parasites, profondeur de champ, easing cubique, ombres douces).

2. **Traduire le style dans la production** :
   - **Vers Three.js (`/threejs-studio-3d`)** : mapper `Fond` → `scene.background` & `Fog`, `Surface` → sol/socle, `Accent 1` → matériau principal ou `Key Light`, `Accent 2` → `Rim Light`.
   - **Vers le montage / réalisation (`/shot-director`)** : respecter `pacingSeconds` et `transition` pour le découpage des plans de référence `shots[]`.
   - **Vers les overlays / UI** : garantir un contraste lisible entre `Fond`/`Surface` et `Texte`.

3. **Livrable et validation** :
   - Si demandé, générer ou mettre à jour `STYLE.md` (ou `style-profile.json`) en conservant tous les codes hexadécimaux en `#rrggbb`.
   - Vérifier que chaque code hex est valide (6 caractères), que les 5 rôles sont renseignés et qu'aucune couleur parasite non autorisée n'est introduite.
