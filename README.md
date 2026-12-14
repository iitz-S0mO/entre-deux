# Entre-Deux

Jeu d'ambiance en ligne, chacun sur son appareil : un indiceur voit une cible cachée sur un cadran en demi-cercle, entre deux idées opposées, et donne un indice. Son équipe place l'aiguille, l'équipe adverse parie à gauche ou à droite, puis on révèle.

- Un joueur crée un salon (code de 4 lettres) et partage le lien.
- Les joueurs peuvent ajouter leurs propres cartes (gauche / droite) dans le salon, et l'indiceur peut écrire sa propre carte pendant son tour.
- La connexion entre joueurs passe en pair-à-pair (WebRTC via [PeerJS](https://peerjs.com), licence MIT, fichier `peerjs.min.js`). L'hôte doit garder sa page ouverte pendant la partie.

Site statique : un seul `index.html`, publiable tel quel sur GitHub Pages.

## Coach TFT (`tft/`)

Application séparée, sans rapport avec le jeu : un assistant pour Teamfight Tactics. Tu entres ton plateau, ton banc, ta boutique, tes objets, ton niveau et ton or, et il classe les compos méta du set en cours en expliquant pourquoi (unités déjà possédées, achats conseillés, objets à fabriquer). Les données (champions, traits, compos) sont dans `tft/data.js` et sont à mettre à jour à chaque patch.
