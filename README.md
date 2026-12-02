# MiG-31 Foxhound pour GeoFS

Un MiG-31 construit en briques LEGO, sous forme de **paquet pour l'éditeur d'avions de GeoFS**
(`https://www.geo-fs.com/backend/aircraft/`) : 20 fichiers, 6 010 583 o une fois décompressés
(archive de 2 771 722 o) — sous la limite de 30 fichiers / 10 Mo de l'éditeur.

Cet éditeur est un back-office de GeoFS, pas une page publique : sans compte GeoFS connecté, il
ne se charge pas (son script revient vide et la liste des avions renvoie le formulaire de
connexion). Ce dépôt ne distribue donc pas un avion « installable en un clic » : il fournit les
fichiers, et l'installation suppose un accès à cet éditeur. Les modèles restent lisibles et
réutilisables tels quels (CC BY 4.0).

Version **v10.9** (29/11/2026).

## Installation

1. Récupère l'archive `mig31-editor-v10.9.zip` (20 fichiers, 2 771 722 o) et dézippe-la.
2. Dans l'éditeur GeoFS, avec un compte connecté : **Sélection fichiers** → les **17 `.glb`**
   → **Upload**. Les deux fichiers multijoueur (`multiplayer.glb`, `multiplayer-low.glb`) sont
   des fichiers à part, reconnus à leur nom (doc de l'éditeur, section « Multiplayer models »).
   Les noms doivent rester ceux fournis (`body.glb`, `gear.glb`, `hook.glb`, `ailL.glb`…).
3. Ouvre [`aircraft.json`](aircraft.json) (dans le dépôt, ou dans l'archive), copie tout
   son contenu, colle-le dans la zone **aircraft.json (config)** et clique **Save**.

En jeu, si l'avion ne se met pas à jour : **clear cache** puis **reload aircraft** dans le
panneau de debug.

## Ce que l'avion sait faire

| Système | Détail |
|---|---|
| Train d'atterrissage | rentrant, roue avant directrice (12° de braquage) |
| Volets, spoilers, ailerons, stabilisateurs, dérives | animés, angles réglés pièce par pièce dans `aircraft.json` |
| Inverseurs de poussée | deux coquilles par réacteur, touche `J` de GeoFS |
| Crosse d'appontage | `hook.strength` 44 000 N/(m/s) : arrêt en ~48 m à 136 kts, avant le milieu du pont |
| Catapulte | barre de lancement, 750 000 N |
| Freins | roues à `frictionCoef` 1,0 |

Notes de vol : décollage catapulte (la barre sort avec la crosse), appontage à 130-140 kts.
L'avion est un **modèle d'exposition** : les performances de vol sont celles que GeoFS déduit de
la géométrie et des surfaces, pas une enveloppe de vol réaliste du Foxhound.

## Contenu

```
aircraft.json     configuration GeoFS (28 pièces, 17 modèles)
body.glb          fuselage, ailes, dérives, étoiles
gear.glb          train complet
hook.glb          crosse
ailL/R, flapL/R, spoilL/R, stabL/R, rudL/R, revAU/AL/BU/BL   surfaces mobiles
multiplayer.glb          version multijoueur « proche » (assemblage statique)
multiplayer-low.glb      version multijoueur « lointaine » (coque voxélisée, 1 m)
```

## Versions

| Version | Changement |
|---|---|
| v10.9 | force d'arrêt de la crosse doublée (22 000 → 44 000) : l'appontage s'arrête avant le milieu du pont |
| v10.8 | crosse cuite dans sa pose rangée, magasins sous l'aile, volets et inverseurs dans le bon sens |
| v10.7 | étoiles de l'intrados posées sur la peau réelle, une étoile sur chaque dérive |
| v10.0 | couleurs corrigées (la conversion sRGB → linéaire était appliquée deux fois) |

Les versions antérieures et le détail des mesures sont dans l'historique du dépôt.

## Voir aussi

Le mod missiles et bombes pour les avions militaires de GeoFS, d'où vient cet appareil :
[**minmonsterindev/geofs-missile-mod**](https://github.com/minmonsterindev/geofs-missile-mod).

## Crédits et licence

- **Modèle en briques et décoration** : minmonsterindev — construit dans Mecabricks,
  exporté en glTF via ImageToStl, puis découpé, nettoyé et complété (étoiles, magasins,
  crosse, surfaces mobiles) par script.
- GeoFS et son éditeur d'avions : geo-fs.com. Ce dépôt ne contient aucun code de GeoFS.

Modèle, décoration et `aircraft.json` : **CC BY 4.0** — réutilisables avec crédit.
Voir [LICENSE.md](LICENSE.md).
