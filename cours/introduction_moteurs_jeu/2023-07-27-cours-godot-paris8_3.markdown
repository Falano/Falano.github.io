---
layout: page
title:  "Cours Paris 8: Introduction aux Moteurs de Jeu"
last_updated: November 17, 2026
permalink: /cours/introduction_moteurs_jeu/graphismes.html
topnav: topnav_P8_MoteursJeu
---

# III. Graphismes + audio

## 1. Animations
### a. SpritesSheet
- on a vu comment mettre une image fixe sur notre personnage avec la Sprite2D
- pour une animation on va utiliser une AnimatedSprite2D
- Note: on peut changer le type d'une node, dans l'onglet Scene, avec clic droit (sur la node en question) > Change Type (si la node porte un script, il faudra peut-être mettre à jour la première ligne (extends TypeDeNode) et changer les méthodes et paramètres qui ne marchent plus)
- télécharger une spritesheet et la mettre dans le projet (dans le FileSystem) (voir liens dans les annexes) (une spritesheet est une image avec toutes les images de l'animation mises côte-à-côte)
- Note: voir [vidéo](https://youtu.be/x7KtrsWnnu8) pour l'interface graphique de ce qui suit
- Avoir un personnage avec une animatedSprite2D
- ça crée une erreur: il demande une ressource SpriteFrames
- dans l'onglet Inspecteur, dans AnimatedSprite2D > SpriteFrame, cliquer sur "empty" (ou "vide", probablement, en français) > New SpriteFrames (on aurait pu faire "Load" si on en avait déjà sauvegardé une, mais là on en crée une nouvelle)
- quand on clique sur la nouvelle SpriteFrame qu'on vient de créer, ça affiche l'onglet SpriteFrame en bas au milieu
- cliquer sur l'icone de grille (Add Frame From Spritesheet) et sélectionner la spritesheet
- bien caler la grille (une case par sprite, bien centrée); l'option "AutoSlice" marche bien mais sinon on peut changer à la main le nombre de cases horizontales et verticales
- sélectionner les sprites qui feront partie de notre animation, puis valider
- Ces sprites ont été ajoutées à l'onglet AnimationFrames
- renommer l'animation (à gauche) en cliquant sur son nom
- voir un aperçu de l'animation avec l'icone de fleche "play animation"
- en ajouter une autre avec l'icone "nouveau" avec un "+" vert
- importer à nouveau des sprites, etc., jusqu'à qu'on ait toutes nos animations.
- on peut aussi copier et coller une frame d'animation ou changer l'ordre des frames (ou en supprimer)
- le bouton juste à gauche de "FPS" (appelé "Animation Looping") permet de faire boucler l'animation (une animation qui boucle et qui arrive à la fin recommence au début. Une animation qui ne boucle pas et qui arrive à la fin s'arrête); l'activer ou non en fonction de l'animation (typiquement, on ne meurt qu'une fois, donc cette animation ne bouclera pas)
- fin de ce que montre la vidéo
- on peut aussi changer la vitesse des animations en changeant les FPS (juste à droite du bouton pour boucler l'animation); par contre je vous conseille (pour des questions d'organisation) de garder la même vitesse pour toutes les animations d'un même jeu (sauf peut-être le idle qui peut être deux fois plus lent).
- on peut aussi supprimer une animation (icone poubelle)
- ou la définir comme animation par défaut (icone flèche, "autoplay on load", à gauche du bouton pour boucle l'animation)

### b. Organisation
- quand on a fini, sauvegarder la ressource SpriteFrame (dans l'Inspecteur) en .tres en cliquant sur la spriteframe > Save As. Ça permettre de la déplacer entre différents projets et en cas de problème de la retrouver plus facilement / de diminuer le risque de la supprimer sans faire exprès.
- organiser un peu son projet en faisant des dossiers (par exemple: Niveau de jeu final, Scenes (y compris la scène avec juste le personnage), Ressources .tres (l'animation), Scripts, Images)
- améliorer (rendre net) le rendu visuel si pixel art: Projet > project Settings > Rendering > Textures > Default Texture Filter > Nearest

### c. Script pour une action arbitraire
- on va contrôler les animations depuis le script (par exemple le script qui est sur le CharacterBody2D et gère le mouvement)
- on a besoin de pouvoir accéder à la node qui porte les animations
- on peut écrire en dessous des autres variables (hors des fonctions) ```@export var nomDeLaVariable : TypeDeLaVariable``` pour que la variable soit accesssible depuis l'onglet Inspecteur, et y cliquer sur "Assign" juste à droite du nom de la variable pour lui dire à quelle node il doit accéder
- (on peut aussi accéder à la node par son nom, en la définissant avec un ```@onready``` et un ```$``` comme ceci: ```@onready var nomDeLaVariable = $NomDeLaNodeDansLaScene``` mais c'est moins robuste, par exemple si la node change de nom)
- supposons que le nom de la variable soit "anim"
- pour que l'animation de mort se lance quand on appuie sur la flèche du bas: 

```
if Input.is_action_just_pressed("ui_down"):
	anim.animation = "die"
```

- ```is_action_just_pressed()``` retourne vrai la frame où on commence à appuyer sur une touche (et non toutes les frames ou la touche est appuyée)
- ```ui_down``` une action par défaut qui correspond à la flèche du bas ou à S.
- rappel: on peut modifier les actions dans Project > Project Settings > Input Map (Show Built-in Actions)
- ```anim``` : nom de ma variable déclarée plus haut
- ```.animation``` : l'animation courante
- ```=``` : on assigne à l'animation courante
- ```die``` : le nom de l'animation (ne pas oublier les guillemets: c'est un String et non un nom de variable)
- Note: s'il n'y a pas d'animation par défaut il faut aussi utiliser ```anim.play()``` pour lui dire de commencer à animer
- Note: Quand ```sprite.animation = "NomDeLAnim"``` est différent de l'animation actuelle, il relance l'anim depuis la frame 1; donc s'il change d'anim à chaque instant (Anim1, puis Anim2, dans le même instant), il rejouera à chaque instant la première frame sans parvenir à passer aux frames suivantes (donc l'animation aura l'air bloquée). Donc si votre animation est bloquée vérifiez si vous ne lui assignez pas deux animations différentes pendant la même frame.
- Note: on peut utiliser anim.animation pour vérifier quelle est l'animation actuelle (```if anim.animation == "die": // ne pas permettre au personnage d'attaquer, par exemple, s'il est en train de mourir et qu'il n'a pas fini l'animation```)
- Note: on peut attendre la fin d'une animation en utilisant ```await anim.animation_finished```, ce qui pause la fonction actuelle jusqu'à ce que l'animation (si ce elle ne boucle pas) soit finie. Utile par exemple pour attendre qu'un personnage ait fini l'animation de mort avant de le supprimer.


### d. Script pour une animation de mouvement
**Exercice:** comment faire pour que le personnage utilise l'animation de course quand il bouge à droite et à gauche et utilise l'animation de "idle" quand il ne bouge pas/quand le joueur ne lui demande pas de bouger?

- Note: ```flip\_h``` (donc si la variable désignant votre AnimationPlayer s'appelle anim, du coup ```anim.flip\_h```) permet de transformer l'image en miroir. C'est un booléen, s'il est ```false``` l'ordinateur affiche l'image d'origine, s'il est ```true``` il affiche l'image inversée.

## 2. Audio
### a. Jouer un son
- la node AudioStreamPlayer permet de jouer des sons
-- la node AudioStreamPlayer2D est identique mais le volume du son dépendra de sa distance par rapport au centre de la caméra active, ou par rapport à l'AudioListener2D actif
-- dans le code, utiliser:
--- la variable stream ou la fonction setStream() pour choisir l'audio (si un audio est en train de jouer, il se mettra en pause),
--- la fonction play() pour lancer l'audio
--- la fonction stop() pour arrêter l'audio
--- la fonction is_playing() pour savoir si un audio est en train de jouer
- un son peut boucler ou non. Pour une musique d'arrière-plan de niveau, on voudra généralement qu'elle boucle.
- Options de l'inspecteur de l'AudioStreamPlayer:
-- Playing: si On, le son est joué dans l'éditeur. Très utile pour tester quand on modifie le son (par exemple le volume, ou si on ajoute un effet). Par défaut passe en Off quand a fini avec le stream actuel (sauf si Looping (et le bouton On à sa droite) est On).
-- Autoplay: jouera au début de la scène quand on lance le jeu.
-- Max Polyphony: permet que cet AudioStreamPlayer puisse jouer plusieurs sons à la fois. Si c'est inutile, le laisser à 1: essayer de jouer un nouveau son coupera et remplacera le son actuel. Si par exemple c'est le joueur, et que vous avez prévu d'avoir potentiellement plusieurs sons en même temps (bruits de pas rapides, bruit d'attaque, bruit de blessure), vous pouvez le monter à 2 ou 3 en fonction de vos besoins. Le mettre trop haut sur trop de nodes différentes serait inutilement lourd pour l'ordi.

### b. les Bus
- le Bus.
- le bus c'est ce qui contient un groupe de sons pour appliquer le même effet à tous.
-- tous les sons appartiennent à un Bus. Tous les Bus à part Master ont un Bus parent; Master est donc le parent de tous les sons (par exemple si on veut diminuer le son du jeu, on bassera le volume de Master; si on veut ne diminuer que les bruitages, il faut un bus Bruitages - et dire à tous les bruitages qu'ils appartiennent à ce Bus)
-- les Bus sont dans l'onglet Audio, en bas  (là où il y a les sprites d'animation, par exemple, ou les résultats de print() )
-- on peut ajouter des effets audio aux Bus (réverbération, modifier une certaine fréquence de son, changer la hauteur du son, etc.)
-- si on clique sur le nom de l'audio dans le Bus, on ouvre dans l'Inspecteur ses options.
### c. Options/Filtres sonores
- Reverb c'est la réverbération (effet cathédrale, cave, etc.)
- LowPassFilter ça étouffe le son (plus cutoff Hz est bas, plus les aigus sont filtrés; resonance ça a l'air d'être le volume; comme si on était sous l'eau ou à l'extérieur de la pièce d'où provient le son)
- PitchShift ça rend le son plus aigu ou plus grave sans changer sa durée
- BandPassFilter peut donner un effet "téléphone"
- EQ sert à modifier les décibels par fréquence au lieu de juste globalement; pour un son plus métallique, augmenter les fréquences aigues et diminuer les graves; pour un son plus étouffé, augmenter les fréquences graves et diminuer les aigues
- tester les autres si ça vous intéresse. La doc officielle est là: https://docs.godotengine.org/en/stable/tutorials/audio/audio_effects.html
