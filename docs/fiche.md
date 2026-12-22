# Bouboule

Jeu pour **jeunes enfants** : une boule molle dévale des montagnes en mangeant des baies (genre LocoRoco, sans rien reprendre du jeu d'origine).

## Choix validés
- Paysage uniquement, téléphone ou tablette. Gyroscope sur la vraie page web (GitHub Pages) ; dans un cadre (artefact), toucher à gauche / à droite, les deux = saut. Flèches + Espace pour les tests.
- **Simple, sans punition** (demande du 20 déc. 2026) : pas de ronces, pas de chrono, on ne perd jamais ; si la boule sort du parcours, elle revient au dernier endroit sûr.
- Niveaux qui partent du sommet, générés depuis une liste de pièces (`MONDES[].pieces`) : plat, pente, bosse, tremplin, boucle (looping guidé), champi (gros rebond), tourb (tourbillon qui fait tourner puis envoie en l'air). Traînées de baies, 3 fleurs cachées, nid d'arrivée.
- 4 mondes (Prairie, Neige, Plage, Bonbons ; planche mondes v1 validée le 20 déc.), **3 niveaux chacun** (22 déc.), enchaînés ; toucher un monde reprend au premier niveau pas fini ; une étoile par niveau fini sur l'écran des mondes choisis sur un écran à gros boutons ronds ; étoiles selon les baies mangées (record dans `bouboule2`).
- Vitesse horizontale limitée (VMAX 520) et gravité un peu plus forte en l'air pour garder le contrôle.
- **Style Gommette** : planche v1 validée (atlas `img/atlas.webp` + `img/atlas.js`, décor `img/decor.webp`).

- Bruitages synthétisés en WebAudio (pas de fichier) : baie (note qui monte avec la série), boing, wiii, youpi, fleur, saut, victoire.

## Reste à faire
- Niveaux plus longs si besoin, autres mondes.
- Musique Suno (prompt : ukulélé, marimba, sifflé, 110 bpm, boucle).
