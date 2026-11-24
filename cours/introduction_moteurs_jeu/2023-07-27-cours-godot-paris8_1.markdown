---
layout: page
title:  "Cours Paris 8: Introduction aux Moteurs de Jeu"
last_updated: September 29, 2023
permalink: /cours/introduction_moteurs_jeu/introduction.html
topnav: topnav_P8_MoteursJeu
---

# I. Introduction
## 1) Présentation des moteurs de jeu

C'est quoi un jeu vidéo?
nommez différents types de jeux.
Quels sont les différentes parties d'un jeu vidéo?
C'est quoi un moteur de jeu?

différents moteurs de jeu:
- unity: gratuit pour les petits studios, donc très populaire dans la sphère indé/amateur; généraliste, mais créé au départ principalement comme moteur de fps (fait maintenant aussi de la 2D)
- unreal: autre moteur très populaire et gratuit pour les petits studios. Spécialisé dans la 3D (lié à epic games). Généralement considéré comme plus compliqué que unity, donc moins utilisé dans la sphère indé/amateur (aussi il était payant jusqu'en 2015)
- gdevelop: moteur de jeu libre, plutôt axé débutants, généraliste (2D et 3D)
- gamemaker: spécialisé 2D (undertale)
- rpgmaker: spécialisé dans les jrpg 2D
- renpy: spécialisé dans les visual novel
- twine, ink, yarn: spécialisés dans la fiction interactive, prévus pour un export basique ou une intégration dans un autre moteur de jeu.

**Exercice 1:**
- choisissez un jeu que vous aimez bien (si vous n'avez pas d'idée, vous pouvez demander à la personne assise à côté de vous, mais c'est mieux si vous connaissez le jeu)
- trouvez une vidéo de gameplay du jeu
- décomposez les instructions / interactions qui composent le jeu (condition > action; ou: quand/si il se passe ça, alors faire ça)

[//]: # (correction: donnez-moi des noms de types de jeu; qui a un platformer? Qui a un fps? Qui a un rpg 3rd person? Qui a une visual novel? Qui a un rts? Qui a autre chose? (parler du feedback visuel/audio aussi))

## 2) présentation du cours
- on utilisera Godot
- on fera un platformer
- si vous avez envie de voir quelque chose de spécifique autre, demandez.

## 3) exemples d'éléments de différents jeux
- jeu narratif, rpg: système de dialogue
- rpg: inventaire
- platformer, FPS/TPS: physique
- rts: IA complexe
- tower defense: chemins
- rogue-like: génération aléatoire de niveaux
- jeu de construction: gestion des emplacements sur une grille

**Exercice 2:** quels sont les éléments qu'il faudra implémenter dans un platformer?

## 4) platformers
### a) exemple de platformers 2D
- Super Mario Bros (1985): https://youtu.be/rLl9XBg7wSs?t=12
- owlboy (2016): https://en.wikipedia.org/wiki/Owlboy
- céleste (2018): https://youtu.be/HqL2XkPnZes?t=169
- supertux (2003-2026, open source): https://www.supertux.org/
etc.

### b) éléments d'un platformer
- image
- mouvement du personnage et commandes du joueur
- animation
- collision avec le décor (option montrer les colliders)
- interaction avec les ennemis
- son
- sauvegarde

## 5) aperçu de l'interface de Godot
- onglet Scène (haut gauche)
  - On peut inclure une scène (un fichier .tscn) dans une autre scène
  - on y voit la hiérarchie noeux (nodes), s'ils ont des scripts, et/ou des nodes enfant
- onglet Système de fichiers (bas gauche) (les changements de fichiers/dossiers qu'on y fait sont aussi visibles dansc le système de fichiers de l'ordinateur, et inversement)
- inspecteur (droite) 
  - paramètres intéressants: 
    - CanvasItem > Visibility > modulate (changer toute la couleur d'une node d'un coup, y compris par script
    - Node > Process > Mode (pour désactiver temporairement la physique)
    - CollisionObject2D > Collision > Layer & Mask (pour permettre à certains objects de ne pas en toucher certains autres)
    - variables exportées: c'est aussi dans l'inspecteur qu'on les voit (des variables spécifiquement notée dans le script comme devant être visibles dans l'inspecteur)
- vue centrale (milieu) on peut passer d'une vue à l'autre en utilisant les onglets 2D / 3D / Script / Game / AssetStore (dans ce jeu on n'utilisera que les onglets 2D, pour voir ce qu'on fait, et Script, pour écrire nos scripts)
- types de fichiers principaux:
 - .gd: script godot
 - .tscn: scène
 - .tres: ressource (animation, paramètres de tilemap, etc.)
 
 Note: je vous conseille fortement d'utiliser la version anglaise de godot (la traduction française est imparfaite, et il y a plus de doc en anglais)
