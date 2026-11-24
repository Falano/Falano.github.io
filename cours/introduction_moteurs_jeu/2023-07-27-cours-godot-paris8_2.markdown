---
layout: page
title:  "Cours Paris 8: Introduction aux Moteurs de Jeu"
last_updated: November 16, 2026
permalink: /cours/introduction_moteurs_jeu/joueur.html
topnav: topnav_P8_MoteursJeu
---

# II. Mouvement du joueur

note: si vous êtes sur un mac, vous n'avez pas de touche "controle" sur votre clavier. Je vais parfois vous parler de raccourcis claviers qui utilisent la touche controle. Regardez maintenant à quelle touche ça correspond sur un mac ("pomme" peut-être?) et dès que je dis "controle" traduisez en "pomme".


## 1) Script de mouvement très simple (sans physique)

### a) Mettre une image dans le jeu
- Note: voir [vidéo](https://youtu.be/YHrTdQoo_LE) pour l'interface graphique de ce qui suit
- se mettre en vue "2D" (en haut au milieu) (pour l'interface de godot voir la fin de la page précédente)
- On veut créer une scène 2D: dans l'onglet Scène on clique sur "2D Scene" Pour créer une node de type "Node 2D"
- créer une node de type "Sprite 2D" (onglet Scene, bouton "+" en haut à gauche); pour choisir le type de sprite soit on tape son nom dans la barre de recherche en haut soit on choisit parmi la liste.
- la nouvelle node est enfant de la Node2D précédente
- prendre l'image "icon.svg" (ou une autre) dans l'onglet FileSystem / Système de fichiers et le cliquer-glisser dans l'onglet Inspecteur dans Sprite2D > Texture (dans le champ où il y a écrit Empty / vide.
- on peut renommer un noeud / node en double-cliquant dessus dans l'onglet Scene
- renommer sa node principale, la node2D (en "perso", par exemple)

### b) ajouter un script à l'image
- dans l'onglet Scene, ajouter à la Sprite2D un script (sélectionner la Sprite2D, cliquer sur le symbole de parchemin/feuille avec un "+" vert, dans le coin haut droite de l'onglet Scene
- fin de ce que montre la vidéo
- lui donner un nom et un emplacement ("res://" est le dossier dans lequel il y a le projet; vous pouvez par exemple appeler le script "res://perso.gd", ce qui le placera à la racine du projet, mais je vous encourage à créer des dossiers pour vous y retrouver; alternativement, cliquer sur l'icône de dossier pour pouvoir se déplacer dans l'architecture) et valider;
- dans l'onglet Scène, le nom de la node "Sprite 2D", à qui on vient d'ajouter un script, a maintenant un icône de feuille à sa droite, qui indique qu'un script lui est attaché. Cliquer sur cet icone permet d'ouvrir le script.
- note: si on veut enlever un script, sélectionner le noeud qui porte ce script et cliquer sur l'icône de feuille qui a maintenant une croix rouge (en haut à droite de l'onglet Scene)

### c) le contenu du script
- créer un mouvement basique: une position X positive va vers la droite, négative vers la gauche, Y positive va vers le bas, négative vers le haut.
Script: dans la fonction _process():
if Input.is\_action\_pressed("ui_right"): # tant que droite est appuyé
	position.x += 10 # aller vers la droite
if Input.is\_action\_pressed("ui_left"):
	position.x -= 10
etc.
- attention, il faut des indentations (les décalages de début de ligne; les faire soit avec la touche "tab" soit avec deux ou quatre espaces) la ligne suivant un "if", elles sont indispensables pour que ça marche.
- la syntaxe d'une condition est: "if" + condition + ":" + retour à la ligne + indentation + code à exécuter si la condition est "true" (vraie)
- la ligne suivante qui n'est pas indentée (qui est au même niveau que la condition du if) ne dépend plus de ce "if" et sera exécutée quoi qu'il arrive (sauf si elle est elle-même sujette à d'autres conditions dans le reste du code) 
- la syntaxe d'un fonction est "func" + nomDeLaFonction + () + ":" + retour à la ligne + indentation + code à exécuter quand la fonction est appelée
- la fonction _process() est appelée à chaque frame (à chaque instant; en général ça fait plusieurs dizaines de fois par seconde); ce qu'on y met est donc exécuté à chaque frame.
- position est un Vector2: un ensemble de deux valeurs, appelées "x" et "y". Position.x désigne la partie "x" de la position, Position.y la partie "y".
- dans l'inspecteur vous pouvez voir la position dans Node2D>Transform>Position
- commentez votre code avec "#" (tout texte écrit à droite d'un "#" ne sera pas lu par l'ordinateur; par contre il est important pour vous-plus-tard que vous ayiez noté ce qu'il pourrait être dur de se rappeler, ou les fonctions que vous venez d'apprendre, ou les raisonnements compliqués)
- Input.is_action_pressed("UneToucheIci") veut dire "si, quand on exécute le code, 'UneToucheIci' est appuyée, alors c'est 'true' (vrai); si elle n'est pas appuyée, alors c'est 'false' (faux)"
- "ui\_right" est le nom d'une action qui correspond aux touches "flèche de droite" et "D". On peut changer les actions dans Project > Project Settings > Input Map, et cliquer sur le bouton "show built-in actions", à droite, pour montrer y compris les actions par défaut (comme "ui_right")
	-- "add new action" pour ajouter une action (comme par exemple "saut") (puis confirmer en appuyant sur le bouton "+ Add" à droite)
	-- le "+" à droite pour lier une touche à cette action (on peut lier plusieurs touches à une seule action)
	-- l'icone de corbeille pour délier une touche qui était auparavant liée à une action
	-- l'icone crayon pour modifier une touche liée à une action (et la remplacer par une autre touche)
- les lignes surlignées de rouge comportent des erreurs; l'erreur précise est indiquée en bas de l'onglet du script, en une police de couleur rouge.
- **IL EST TRÈS IMPORTANT DE LIRE LES ERREURS ET D'ESSAYER DE LES COMPRENDRE**

### d) tester
- sauvegarder la scène. Lui donner un nom clair (ici c'est le personnage donc on peut l'appeler "perso.tscn", par exemple; je vous encourage à vous assurer que, autant que possible, le nom du script, le nom de la scène, et le nom du noeud racine (dont tous les autres sont enfants) de la scène soient les mêmes (et surtout éviter d'en nommer un, par exemple, Personnage, l'autre perso, et l'autre character).
- tester (bouton fleche, en haut à droite); la première fois il demandera probablement quelle est la scène principale (main scene), lui dire "sélectionner la scène actuelle" / "select current" marche très bien pour l'instant. Si la scène n'a pas été enregistrée il demandera sous quel nom et où l'enregistrer.


## 2) Variables
- pour déclarer une variable:
- *var MaVariable : String = "une variable"*
- var: mot-clé prévenant que je vais déclarer une variable.
- MaVariable: nom de la variable. On peut l'appeler comme on veut.
- : String: type de la variable. Facultatif (marche sans) mais fortement recommandé (aide Godot à vous prévenir si vous faites des erreurs)
- = "une variable": assignation d'une valeur à la variable. Facultatif: on peut n'assigner une valeur que plus tard 

**Exercice 3:** Modifier le script de mouvement pour qu'il sprinte quand on appuie sur une touche spécifique (en utilisant une variable)


## 3) Créer un personnage joueur simple avec des interactions physiques
### a) Créer une scène juste pour le personnage: nodes Character Body et Collision Shape
- Ouvrir une nouvelle scène (Scène > Nouvelle Scène) (peut être dans un autre projet ou dans le même)
- Créer un noeud racine de type CharacterBody2D (Autre noeud > CharacterBody2D)
- Bien le nommer ("personnage", "joueur", "character", etc.)
- il a une erreur (icône de triangle jaune, dans l'onglet Scène, juste à droite du nom de la node). Si on clique dessus, elle réclame une CollisionShape2D.
- ajouter un noeud (onglet Scène, icone '+' à gauche) de type CollisionShape2D
- note: le CollisionShape2D *doit* être enfant direct du CharacterBody2D. S'il y a un noeud intermédiaire les erreurs reviendront.
- le CharacterBody2D n'a plus d'erreur, mais le CollisionShape2D en a une et réclame une forme
- dans l'inspecteur (à droite) ajouter une "shape" (capsuleShape2D, par exemple)
- l'erreur disparait

### b) créer une scène de niveau
- si on lance le jeu (sauver la scène comme avant si nécessaire), rien ne se passe.
- une des raisons est que nous sommes dans la scène du personnage. Le personnage n'est pas dans un monde, donc il ne bouge pas.
- créer une nouvelle scène qui sera notre niveau (Scene > New Scene; puis cliquer sur le bouton "2D Scene" dans l'onglet Scene)
- la nommer (ctrl + S ou Scene > Save Scene), par exemple "niveau.tscn" ou "level_1.tscn" ou "world.tscn" ou ce que vous voulez qui sera clair pour vous.
- Cette scène contient pour l'instant une seule node, appelée "Node2D". Nommez-la bien.
- prendre dans le FileSystem / système de fichiers la scène de votre personnage (les scenes ont pour extension ".tscn") et la cliquer-glisser dans l'onglet Scene, sur la Node 2D que vous venez de renommer, pour le mettre dans votre scène de niveau, en tant qu'enfant de la Node2D.
- allez dans la scène du personnage (soit en double-cliquant sur son nom dans l'onglet FileSystem, soit en utilisant les onglets en haut de la vue principale centrale, soit en cliquant dans l'onglet Scene sur l'icone d'indicateur de scene de tournage de cinéma, à droite du nom de votre personnage).
- ajoutez-lui une Sprite2D ("+" à gauche de l'onglet Scene, "Sprite2D") avec un image ("Texture" dans l'onglet Inspecteur) pour arriver à voir ce qu'il se passe
- faites en sorte que la collisionShape et l'image aient la même taille; soit manuellement en bougeant les poignées (avec Shift appuyé si vous voulez garder les proportions et avec Alt appuyé si vous voulez que ça reste centré), soit pour l'image dans l'onglet Inspecteur: Node2D > Transform > Scale
- il sera plus facile de les sélectionner dans l'onglet Scene que dans la vue 2D.
- vous pouvez changer l'ordre d'affichage des nodes en changeant leur hiérarche/ordre dans l'onglet Scene (en cliquant-glissant)
- puis sauvegardez la scène du personnage
- retournez dans la scene du niveau: le personnage a été modifié ici aussi! Tous les changements qu'on fait dans la scène du personnage seront répercutés sur les instances (exemplaires) du personnage qu'on a mises dans d'autres scènes (tant qu'on a sauvegardé)
- on peut imbriquer autant de scènes qu'on veut dans d'autres scènes
- une fois qu'une scène a été sauvegardée on peut aussi très facilement l'instancier (en créer un exemplaire), ce qui sera utile, par exemple, pour créer plein d'ennemis du même type.
- déplacez le personnage pour qu'il soit au milieu de l'écran
- le rectangle bleu symbolise les bords de la caméra (utile pour savoir ce qui sera visible ou pas quand on lance le jeu)
- définissez la scene niveau comme votre scène principale (dans le FileSystem, clic droit sur la scene, Set As Main Scene) pour que ce soit elle qui se lance quand on teste le jeu
- et lancez le jeu (flèche en haut à droite)

### c) Script
- lancer le jeu: le personnage ne bouge pas: il a besoin d'un script pour savoir comment il doit bouger
- on veut un mouvement qui respecte la physique. On peut demander à Godot de calculer ça pour nous. Créer un script sur le CharacterBody, avec comme option: "Template > CharacterBody2D: Basic Movement"
- godot a un modèle de script automatique (le template), commenté ci-dessous (le gros bloc de code). Si vous l'ouvrez/le copiez dans godot vous aurez le code couleur, ce qui le rendra beaucoup plus facile à lire. Ouvrez-le dans godot. 
- **LISEZ LA DOC!** Quand on clique avec ctrl appuyé sur le nom d'une fonction (ou d'une propriété, ou d'une classe, etc.) ça affiche la documentation. C'est très utile.
- si control clic ne marche pas, essayez clic droit puis Lookup Symbol (tout en bas du menu) 

```
# ce script est posé sur une node de type CharacterBody2D
# on lui met donc au début "extends CharacterBody2D"
# pour que godot sache qu'il a accès aux variables et fonctions des CharacterBody2D, 
# et que les erreurs, la couleur des mots, et les propositions de godot soient correctes
# par exemple, un characterBody a accès aux fonctions qui gèrent la physique
# mais pas à un paramètre de texture
# alors qu'une node de type Sprite2D a accès à un paramètre de texture
# mais pas à la physique
# toutes les deux héritent de la node "Node2D" générale et ont donc des paramètres
# de position, rotation, et échelle (scale)
# si vous faites un control + clic sur le mot "characterBody2D" ici en dessous
# ou clic droit > Lookup Symbol si ça ne marche pas
# ça ouvre la documentation de godot
# (vous pourrez revenir à cet écran en cliquant sur le nom du script dans la barre juste à gauche)
# je vous conseille vivement de regarder: ça vous donne: les nodes dont il hérite
# (si vous cliquez dessus il vous ouvre leur doc)
# la liste des propriétés et méthodes auxquelles il a accès
# (il a aussi accès à toutes celles de ses nodes parent)
# et *leur* doc
extends CharacterBody2D

# la vitesse à laquelle se déplace le personnage (vers la droite et la gauche)
const SPEED = 300.0
# la force de l'impulsion du saut. Donc à quelle hauteur il saute.
# c'est une valeur négative parce qu'un y négatif indique une direction vers le haut
const JUMP_VELOCITY = -400.0

# le _process est appelé à chaque frame. Le _physics_process 
# est appelé à chaque frame *après* que la physique a été calculée.
func _physics_process(delta: float) -> void:
	# attention à l'indentation après la déclaration de la fonction
	# on le fait tomber (et retomber quand il saute)
	# is_on_floor() est une fonction (on le voit parce qu'elle finit par des parenthèses
	# qui renvoie "true" (vrai) si le personnage est sur le sol 
	# au moment où la condition est évaluée
	# et "false" ("faux") s'il ne l'est pas
	# ici la condition est inversée par le "not"
	# et s'exécute donc uniquement quand le personnage n'est *pas* sur le sol
	# velocity est la direction et la vitesse avec laquelle le personnage
	# va être déplacé quand on le déplacera
	# changer la vélocité ne le fait pas se déplacer, on calcule juste
	# comment il se déplacera
	# donc quand il est en l'air, il tombe
	# get_gravity() récupère la valeur de gravité paramétrée dans les paramètres du projet
	# delta est le temps écoulé depuis le dernier physics_process
	# comme ça sur un ordinateur puissant (qui tourne à 300fps) et sur un ordinateur moins puissant
	# (capable de seulement 30fps) le personnage se déplacera quand même à la même vitesse
	# au lieu d'aller dix fois plus vite sur l'un que sur l'autre
	if not is_on_floor():
		# attention à l'indentation après le "if"
		velocity += get_gravity() * delta

	# on le fait sauter
	# ici on ne dépend plus du if précédent donc on enlève un niveau d'indentation
	# "ui_accept" est par défaut la barre Espace et Entrée
	# ici on ne change que la vélocité y, donc verticale
	if Input.is_action_just_pressed("ui_accept") and is_on_floor():
		velocity.y = JUMP_VELOCITY

	# on le fait comprendre les instructions du joueur pour se déplacer à gauche et à droite
	# une autre manière de gérer le mouvement que celle qu'on a vu dans les cours précédents
	# renvoie -1 si left est appuyé, et 1 si right est appuyé.
	# 0 si les deux
	var direction := Input.get_axis("ui_left", "ui_right")
	# ici on demande "si direction n'est pas égale à 0"
	# on aurait aussi pu écrire: if direction == true
	# ou: if direction != 0
	# mais "if direction" c'est plus simple
	# le point d'exclamation "!" veut dire la même chose que "not"
	# et inverse la valeur booléenne qui le suit
	# quand on convertit un entier en booléen, "0" devient "false",
	# et tous les autres nombres deviennent "true"
	if direction:
		velocity.x = direction * SPEED
	else:
		# lisez la doc de move_toward() (soit avec control clic, 
		# soit : clic droit > LookUp Symbol ("Regarder/Chercher le symbole", en français, probablement? 
		# C'est le dernier élément du menu)
		# sinon vous pouvez aussi chercher le nom de la fonction dans "Search Help", en haut à droite.
		# toutes ces solutions marchent hors ligne
		velocity.x = move_toward(velocity.x, 0, SPEED)

	# on le fait se déplacer
	# move_and_slide() calcule la nouvelle position du personnage et le fait se déplacer,
	# en utilisant la valeur de "velocity" (et les paramètres de physique qu'on lui a donné)
	# donc si vous oubliez de mettre cette fonction, le personnage ne bougera pas.
	move_and_slide()
```
	
### d) tester
- lancer le jeu
- normalement, le personnage tombe
- si ce n'est pas le cas, vérifier:
-- que le perso a bien un script (icone de parchemin just à droite du nom de la node)
--  que c'est bien le bon script sur le personnage (si vous cliquez sur l'icone de parchemin il vous ouvrira ce script. Si c'est le mauvais, enlevez-le de la node (onglet scene, icone de parchemin avec une petite croix rouge), puis cliquez-glissez dessus le bon script (depuis l'onglet filesystem vers l'onglet scene).
-- que le personnage est bien dans la scene du niveau
-- que la scène qui est lancée est bien la scene du niveau

### 4) interactions physiques avec un décor
- **IMPORTANT: un object ne peut entrer en collision (si on utilise la physique par défaut de godot pour gérer les collisions comme on fait ici) que si les deux objets qui se cognent ont chacun une collisionShape**
- pour pouvoir tester plus confortablement on aurait besoin que le personnage reste à l'écran plus de trois secondes
- on va ajouter un sol
- on va ajouter une node de type "StaticBody" *en tant qu'enfant de la node niveau* (la node la plus haute, qui est parent de toutes les nodes de cette scene) *et PAS en tant qu'enfant de la node du personnage* (sinon le sol va bouger au même rythme que le personnage, qui ne pourra donc jamais l'atteindre)
- le StaticBody a une erreur, la résoudre (vous l'avez déjà fait pour le personnage, ça marche pareil)
- par contre vous voudrez que le collisionShape (forme de collision) du sol soit plat, pour que le personnage puisse facilement marcher desssus, donc le rectangle est une bonne forme
- comme c'est juste pour un aperçu rapide on peut aller dans le menu (en haut) Debug (Deboggage) et cocher Visible Collision Shapes (formes de collision visibles) pour rendre visibles les formes de collision quand on teste le jeu (penser à désactiver cette option pour la version finale)
- on pourrait sinon lui créer une Sprite2D comme on a fait pour le personnage
- il est aussi possible de changer la couleur des formes de collision (par défaut bleu clair), dans l'Inspecteur (avec la CollisionShape sélectionnée), dans CollisionShape2D > Debug Color; si jamais celle par défaut n'est pas bien lisible par exemple
- tester (normalement ça marche)
