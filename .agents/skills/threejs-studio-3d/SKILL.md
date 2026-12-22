---
name: threejs-studio-3d
description: >-
  Crée, configure et exporte des scènes 3D Three.js déterministes (presets monument, planet, temple, knot,
  éclairage 3 points, matériaux PBR, mouvements caméra et formats 16:9 / 9:16) à partir de l'outil
  01-threejs-studio/index.html. À utiliser quand l'utilisateur invoque /threejs-studio-3d, fournit une
  spec JSON "threejs-studio-3d", ou demande une scène WebGL/Three.js prête pour la capture vidéo.
---

# Three.js Scene Studio (Étape 1/5)

Référence locale : [01-threejs-studio/index.html](../../../01-threejs-studio/index.html).

## Entrées attendues

- Un prompt exporté depuis **Three.js Scene Studio** (Onglet *Prompt Antigravity*), ou
- Une spécification JSON contenant `skill: "threejs-studio-3d"` (`preset`, `format`, `resolution`, `durationSeconds`, `fps`, `camera.move`, `camera.fov`, `material`, `lighting`, `extraProps`), ou
- Une description libre de scène 3D à construire selon les mêmes conventions.

## Procédure

1. **Analyser la configuration** :
   - Presets disponibles : `monument` (Obélisque / Socle), `planet` (Planète & Anneaux + lune en orbite), `temple` (Colonnes / Ruine), `knot` (Sculpture Abstraite `TorusKnotGeometry`).
   - Formats : `16:9` (`1920x1080`) ou `9:16` (`1080x1920`).
   - Mouvements caméra : `dolly`, `orbit`, `crane`, `static` avec easing cubique (`easeInOutCubic`).
   - Matériau principal PBR : `MeshStandardMaterial` (`color`, `roughness`, `metalness`).
   - Éclairage 3 points : `HemisphereLight`, `Key Light` directionnelle avec ombres (`PCFSoftShadowMap`, 2048×2048), `Rim Light` directionnelle, fond et `THREE.Fog` assortis.
   - Ajouter les blocs de décor de `extraProps` aux coordonnées `(x, y, z)` et taille `size`.

2. **Construire un HTML autonome fidèle au preset** :
   - Implémenter réellement la géométrie du `preset` demandé et le mouvement `camera.move` (y compris `static`).
   - Activer impérativement :
     - `antialias: true`, `preserveDrawingBuffer: true`
     - `renderer.shadowMap.enabled = true`, `renderer.shadowMap.type = THREE.PCFSoftShadowMap`
     - `renderer.toneMapping = THREE.ACESFilmicToneMapping`
   - Mettre à jour `camera.aspect` et `renderer.setSize(...)` sur redimensionnement.
   - Ne pas utiliser d'API Three.js obsolètes (`sRGBEncoding`, `useLegacyLights`, `new THREE.Geometry`) ni de `alert`/`confirm`/`prompt`.

3. **Exposer les hooks de rendu déterministe** :
   - `window.__SCENE_META__ = { duration, fps, width, height, ... }`
   - `window.__setFrameTime = (seconds) => { ... renderer.render(scene, camera); }`
   - Le rendu à l'instant `t` doit être strictement fonction de `t` (sans état cumulatif aléatoire).

4. **Valider avant capture** :
   - Vérifier que la scène s'affiche correctement à `t = 0`, `t = duration / 2` et `t = duration`.
   - Enchaîner si besoin avec `/webapp-testing` pour l'audit technique complet et la capture Playwright.
