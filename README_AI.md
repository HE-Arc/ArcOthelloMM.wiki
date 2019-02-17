# Fonction d'évaluation

La fonction d'évaluation de notre implémentatio d'alpha-beta est basé sur plusieurs critères :
- Si le board est gagnant pour l'IA : l'heuristique prend la valeur maximale du type int
- Si le board est perdant pour l'IA : l'heuristique prend la valeur minimale du type int
- Pour chacun des jetons possédés par l'IA on ajoute à l'heuristique une somme pondéré en fonction de la puissance d'une position

# Points notable de notre implémentation

Pour la recherche des coups possibles, nous avons mémorisé les jetons possédés par chaque joueurs pour éviter de devoir parcourir le plateau à chaque descente dans l'arbre d'alpha-beta. Nous pensons que cela permet de réduire un peu la complexité de recherche des coups possibles.
