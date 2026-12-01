---
layout: page
title:  "Cours Paris 8: Introduction aux Moteurs de Jeu"
last_updated: November 17, 2026
permalink: /cours/introduction_moteurs_jeu/ennemis.html
topnav: topnav_P8_MoteursJeu
---

# IV. Ennemis
## 1) faire un personnage
- comme pour faire le personnage joueur

## 2) mouvement automatique
- supprimer dans le nouveau script toute la gestion du saut et des touches, pour qu'il bouge tout seul sans attendre d'input du joueur
- déclarer la direction comme variable au début du script `var direction : int = 1`

## 3) mouvement de demi-tour quand il va tomber
- ajouter une Area2D au personnage
- lui donner une collisionShape pour régler l'erreur, et la placer en bas à droite du personnage
- en haut à droite, derrière l'inspecteur, on peut activer l'onglet "Signals". L'activer.
- **les signaux c'est important!**
- double cliquer sur "body_exited", et confirmer.
- on a maintenant dans le script ennemi.gd une nouvelle fonction appelée `_on_area_2d_body_exited()`
- la fonction est exécutée quand la collisionShape de notre Area2D sort d'une autre forme de collision (donc juste avant que notre personnage ne quitte la plate-forme sur laquelle il marche)
- lui mettre un print() pour tester
- ok, maintenant on a besoin qu'il fasse demi-tour
- **Exercice:** comment lui faire faire demi-tour?
<details><summary><b>> indice 1</b></summary> Comment on lui dit "va vers la gauche"? Comment on lui dit "va vers la droite"?</details>
<details><summary><b>> indice 2</b></summary> Comment on lui dit "change de direction" ou "va dans la direction opposée"?</details>

## 4) retournement de la sprite et de l'objet
- pour qu'il se retourne aussi, au lieu de juste se mettre à se déplacer vers l'arrière, on a besoin de flipper l'image et, idéalement, l'area2D. Pour ça, on va créer une node2D qu'on va rendre parent de l'image et l'area2D, pour pouvoir flipper les deux d'un coup (les modifications aux parents se transmettent aux enfants). Par contre une Node2D n'a pas l'option flip_h / flip_v: à la place on va changer la scale x en -1 (en faisant attention à la découpler de la scale y)
- du coup on déclare cette Node2D parent dans une variable (du script de l'ennemi)
- rappel: avec `@export` ou `@onready` + `$` + nom/chemin de la node
- et on change `flip.scale.x`. Par exemple:
- on crée une fonction `_ready()` (c'est une fonction de godot, c'est pour ça qu'elle commence par un `_` , et elle est appelée au tout début de la scène; pratique pour initialiser des valeurs)
- dedans on assigne à `flip.scale.x` une valeur (`direction`, par exemple)
- et dans le `on_area_body_exited()` aussi on assigne à `flip.scale.x` une valeur.

## 5) demi-tour quand obstacle
- pour détecter les collisions avec un obstacle, on peut utiliser `get_slide_collision_count()`:
```
# à chaque instant, l'ordinateur enregistre les collisions
	# ici on boucle sur le nombre de collisions
	# pour examiner chacune
	for i in get_slide_collision_count():
		# on examine chaque collision
		var collision = get_slide_collision(i)
		# on peut extraire le nom de l'objet avec qui on est entré en collision
		# et l'angle de la collision
		print("Collided with: ", collision.get_collider().name, " at ", collision.get_angle())
		# l'angle est d'environ 0 quand la collision est vers le bas 
		# (quand c'est la collision avec le sol)
		# et d'environ 1.57 quand c'est une collision latérale (avec un mur)
		# donc ici on cherche les collisions latérales
		# et on se laisse un peu (.1) de marge
		if collision.get_angle() < PI/2 + .1 and collision.get_angle() > PI/2 - .1:
			demiTour()
```
- on peut en profiter pour mettre le code de demi-tour dans une fonction bien nommée (comme ici `demiTour()`)
- et du coup éditer le signal pour qu'il pointe vers la bonne fonction.

## 6) détection du joueur
- on veut que quand il croise le joueur il le reconnaisse
- on ajoute le joueur au groupe "joueur": On entre dans la scène du joueur et on sélectionne la node la plus haute; onglet Groups, derrière Inspecteur et Signals; cliquer sur le +, donner le nom "joueur" (ça pourrait être un autre nom), et activer "global"
- `if collision.get_collider().is_in_group("joueur"):
`
- 
