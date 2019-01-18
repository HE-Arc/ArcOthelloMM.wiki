Fiche de présentation

Fabien Mottier - Margueron Raphaël

# Principe

Le but du projet a été de réaliser une implémentation C# .NET du jeu Othello (aussi connu son le nom de Reversi).

Habituellement le jeu se joue sur une grille de 8 par 8 mais nos professeurs nous ont demander de faire une version 9 par 7.

# Implémentation

Le jeu a été développé en WPF (Windows Presentation Foundation), ce qui nous a permis d'avoir un aspect graphique personnalisé.

Notre implémentation permet de jouer en joueur contre joueur mais également de pouvoir jouer contre une intelligence artificielle (pas encore réalisé), c'est pour cela que nous avons une taille de grille non-standard, afin de ne pas pouvoir trouver des solutions d'IA sur le Web.

Le jeu a été conçu de manière très générique, cela nous permet de changer la taille de la grille tout en conservant la même logique. Également pour le thème graphique il est possible de changer les couleurs très facilement.

L'interface affiche un chronomètre par joueurs, afin de comparer les temps de réflexions.

Si on joueur fait un mauvais coup, il peut s'arranger avec l'autre joueur pour pouvoir l'annuler. Il est possible d'annuler tous les coups joués et si aucun coup n'a été jouer il est possible de rejouer les coups annulés.

Il est possible de sauvegarder la partie actuelle et la continuée plus tard.

L'annulation de coups est même possible après le chargement d'un fichier de sauvegarde. Les chronomètres sont également sauvegardés et restaurés au chargement de la partie.

# Expérience utilisateur

Le fond de la fenêtre est un dégradé qui évolue en fonction du nombre de pièce que possède chaque joueurs. Plus un joueur a de pièce plus le fond contiendra la couleur du joueur.

Quand des pièces sont retournée une animation de transition de couleur est exécuté.

La plus part des éléments du plateau on un peu de transparence ce qui permet d'accentuer l’effet du fond du plateau. Cela donne aussi un aspect verre au plateau.

Si un tour est passé un message s'affiche pour informer les joueurs.

Quand la partie est terminée un fenêtre personnalisé s'ouvre pour afficher la victoire d'un des joueurs ou même très rarement l’égalité.

![](img/interface.png)






