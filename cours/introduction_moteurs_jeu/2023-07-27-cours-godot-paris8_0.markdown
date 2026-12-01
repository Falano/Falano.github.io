---
layout: page
title:  "Cours Paris 8: Introduction aux Moteurs de Jeu"
last_updated: September 29, 2023
permalink: /cours/introduction_moteurs_jeu/annexes.html
topnav: topnav_P8_MoteursJeu
---

# 0. Annexes
## 1) Quelques ressources
général (listes de personnages et décors):  
<https://itch.io/game-assets/assets-cc0>  
<https://kenney.nl/assets/category:2D>  

audio:  
<https://gamesounds.xyz>  

personnages:  
<https://luizmelo.itch.io/huntress>  
<https://rvros.itch.io/animated-pixel-hero>  
<https://ibb.co/album/jHSktR>  (mot de passe: P8)  
<https://aamatniekss.itch.io/fantasy-knight-free-pixelart-animated-character>  
<https://luizmelo.itch.io/monsters-creatures-fantasy>  

décors:  
<https://kenney.nl/assets/background-elements-redux>  
<https://www.kenney.nl/assets/pixel-platformer>  
<https://jamiebrownhill.itch.io/solaria-demo>  
<https://clockworkraven.itch.io/raven-fantasy-pixel-art-tileset-green-forest>  

## 2) Choses utiles générales sur Godot
- améliorer le rendu visuel si pixel art: Projet > Paramètres du projet > Rendu > Textures > Filtre de texture par défaut > Nearest
- chercher la définition d'une fonction d'un script: `ctrl` + `clic gauche`
- montrer les possibilités d'autocomplétion: `ctrl` + `barre espace`
- commenter un bloc de code: `ctrl` + `K`
- quand un bouton (UI) ne marche pas, vérifier "mouse" et "process"
- pour déplacer une ligne de code, `alt` + `flèche` (haut ou bas, selon vers où on veut la déplacer)

## 3) Exercices
### IV.3) demi-tour
Comment faire faire demi-tour à l'ennemi?
<details><summary><b>> solution</b></summary> 
<pre>if direction == -1: 
	direction = 1 
elif direction == 1: 
	direction = -1</pre>
- c'est-à-dire: <code>direction = direction * -1</code><br>
- c'est-à-dire: <code>direction *= -1</code>
</details>
