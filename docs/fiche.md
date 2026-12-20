# Bouboule

Boule molle qu'on fait rouler en penchant le monde (genre LocoRoco, sans rien reprendre du jeu d'origine).

## Choix validés
- **Exception aux 2 versions** : paysage uniquement, téléphone ou tablette. Pas de version portrait ni PC (flèches + Espace seulement pour les tests).
- **Commandes** : hors cadre (vraie page web), gyroscope : on tient l'appareil comme un volant, le zéro est pris au lancement (double-touche = remise à zéro), coup de poignet = saut. Dans un cadre (artefact, arcade), les capteurs sont bloqués : toucher à gauche / à droite = pencher, les deux = sauter.
- **Style Gommette** (nouveau style) : aplats ronds et saturés, sans contour, façon gommettes. Planche v1 validée le 20 déc. 2026 (`img/atlas.webp` + `img/atlas.js`, décor `img/decor.webp` en miroir répété).
- Corps de la boule dessiné en code (se déforme) aux couleurs de la planche ; 6 visages de la planche (calme, joie, surpris, aïe, écrasé, dodo).
- Règles : baies = grossit, ronces = rétrécit, nids = reprise, 3 fleurs cachées, totem d'arrivée. Record dans `bouboule1`, résumé sur l'étagère (étoiles = fleurs).

## Reste à faire
- Héberger la version gyroscope sur une vraie page web (GitHub Pages, dépôt public à créer par Anthony).
- Niveaux plus longs (2–4 min) et suivants, musique Suno (prompt donné : ukulélé, marimba, sifflé, 110 bpm).
