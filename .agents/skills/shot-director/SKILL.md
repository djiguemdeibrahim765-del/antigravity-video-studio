---
name: shot-director
description: >-
  Conçoit, valide et traduit en code ou en prompts une shotlist caméra complète (mouvement, cadrage, durée,
  vitesse, intention, trajectoire départ→arrivée, action visible et élément verrouillé "Reste fixe") issue de
  04-shot-director/index.html. À utiliser quand l'utilisateur invoque /shot-director, fournit un SHOTLIST.md
  ou un JSON "shot-director", ou demande une direction caméra plan par plan.
---

# Shot Director (Étape 4/5)

Référence locale : [04-shot-director/index.html](../../../04-shot-director/index.html).

## Entrées attendues

- Un prompt exporté commençant par `/shot-director`, ou
- Un fichier `SHOTLIST.md` / JSON contenant `skill: "shot-director"` et `shots[]` (`move`, `framing`, `duration`, `speed`, `mood`, `startEnd`, `action`, `locked`), ou
- Un besoin de découpage cinématique multi-plans.

## Référentiel des mouvements caméra

- `push-in` : Push-in lent (Dolly avant)
- `pull-back` : Pull-back (Révélation)
- `truck` : Travelling latéral
- `orbit` : Orbite 360°
- `crane-up` : Grue ascendante
- `tilt-down` : Plongée / Tilt bas
- `pan` : Panoramique (Pan)
- `static` : Plan fixe (Verrouillé)

## Procédure

1. **Vérifier et chronométrer la shotlist** :
   - Calculer les bornes cumulées `[début → fin]` de chaque plan et la durée totale.
   - Vérifier que chaque plan précise : **Cadrage**, **Mouvement**, **Vitesse**, **Intention/Émotion**, **Trajectoire** (`Départ → Arrivée`), **Action visible** et la règle d'or **Reste fixe** (`locked`).

2. **Appliquer la direction caméra** :
   - **Dans une scène Three.js (`/threejs-studio-3d`)** : convertir chaque plan en segment déterministe piloté par `window.__setFrameTime(t)` avec easing fluide (`easeInOut`), sans saut brusque non voulu, en respectant strictement la contrainte `locked` (ex. horizon stable, distance constante, sujet immobile).
   - **Pour des prompts de génération vidéo** : reformuler chaque plan de manière autonome avec cadrage + mouvement unique + trajectoire + action + contraintes `Reste fixe` explicites.

3. **Valider la séquence** :
   - Vérifier que la somme des durées des plans correspond exactement à `window.__SCENE_META__.duration` (si scène 3D).
   - Confirmer qu'il n'y a ni chevauchement ni trou dans la timeline et que chaque plan respecte la règle `Reste fixe`.
   - Enchaîner avec `/webapp-testing` pour vérifier le cadrage à chaque transition de plan.
