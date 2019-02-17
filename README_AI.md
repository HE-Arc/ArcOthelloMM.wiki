# Fonction d'évaluation

La fonction d'évaluation de notre implémentatio d'alpha-beta est basé sur plusieurs critères :
- Si le board est gagnant pour l'IA : l'heuristique prend la valeur maximale du type int.
- Si le board est perdant pour l'IA : l'heuristique prend la valeur minimale du type int.
- Pour chacun des jetons possédés par l'IA on ajoute à l'heuristique une somme pondéré en fonction de la puissance d'une position.
- La puissance des positions est ajuster dynamiquement sur les bords aillant déjà 5 jetons d'une même couleur, car celle ci ne peuvent plus être reprisent alors on baisse la valeur des angles pour les "laisser à l'adversaire" (on les considére comme des moins bonne positions).

La pondération initale de la grille a été faite selon notre expérience sur le jeu pour une grille de cette dimension, à noter que notre IA marche seulement pour une grille de 9x7.

# Améliorations possibles

Regarder si la feuille à fait passer des tours à l'adversaire depuis la racine. Mais nous ne savions pas trop comme pondérer une tel donnée.

Essayer de récupérer la parité en faisant passé  assez de tour à l'adversaire, c'est-à-dire, essayer d'avoir le dernier coup jouable, car celui-ci retourne souvant beaucoup de pièce ce qui peut faire la différence dans un match sérré. Mais nous ne savions également pas comment le pondérer.

# Points notables de notre implémentation

Pour la recherche des coups possibles, nous avons mémorisé les jetons possédés par chaque joueurs pour éviter de devoir parcourir le plateau à chaque descentes dans l'arbre d'alpha-beta. Nous pensons que cela permet de réduire un peu la complexité de recherche des coups possibles.

Nous avons également laisse la possibilités d'avoir alétoirement un coup avec un heuristique qui n'est pas la meilleurs être considéré comme bon. Cela permet de baisser la difficulté de notre IA (faire des erreurs la rend moins forte). Cela étant pour notre implémentation graphique et non pour le tournois.
