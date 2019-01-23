---
documentclass: "article"
title: "Fiche de présentation - ArcOthelloMM"
papersize: "a4"
author: "Raphaël Margueron / Fabien Mottier"
geometry: margin=2cm
linestretch: 1.0
output: pdf_document
---
<!--
Compilation pandoc (sudo apt install pandoc -y)
for i in *.md; do; pandoc $i -o $i.pdf; done;
-->

[[**version pdf**]](ficheDePresentation/ficheDePresentationV1.pdf)

## Partie graphique
La partie graphique a été conçue de manière très générique, cela nous permet de changer la taille de la grille tout en conservant la même logique.
Également pour le thème graphique il est possible de changer les couleurs très facilement.

### Menu
Le menu offre diverses fonctionnalités tel que l'annulation d'un coup et la remise en place du coup joué.
Il est possible à tout moment de retourner jusqu'au début de la partie et de revenir au dernier coup joué.
Il est aussi possible de créer un nouveau fichier de sauvegarde de la partie en cours et de pouvoir la reprendre à tout moment en conservant l'historique des coups et les chronomètres.

### Jeu
Le fond de la fenêtre est un dégradé qui évolue en fonction du nombre de pièce que possède chaque joueur.
Plus un joueur a de pièce plus le fond contiendra la couleur du joueur.
La plupart des éléments du plateau ont un peu de transparence ce qui permet d'accentuer l’effet du fond du plateau.
Cela donne aussi un aspect verre au plateau. Le jeu montre les prochains coups possibles du joueur actif.
Quand des pièces sont retournées une animation de transition de couleur est exécuté.
Si un tour est passé un message s'affiche pour informer les joueurs.
De même quand la partie est terminée une fenêtre personnalisée s'ouvre pour afficher la victoire d'un des joueurs ou même très rarement l’égalité.

## Algorithmie

### Liste des coups possibles
La mise en place de la proposition de tous les coups possibles a permis en stockant correctement les données de définir toutes les données du jeu et une fois la proposition faite, il n'y a plus aucun traitement de données à faire jusqu'à la prochaine proposition.
Cantonner le joueur à ces coups possibles l'oblige à respecter les règles de l'Othello.
Il est aisé de contrôler qu'un coup est possible en comparant la case à la liste de coups possibles.
La liste des coups possibles contient tous les pions retournés pour si le joueur joue à cet emplacement.
Cela permet aussi de redistribuer les pions entre les joueurs et donc de redéfinir les scores.

### Archivage des coups
Chaque état de la grille est stocké dans une liste avec le joueur ayant joué le dernier coup.
Cela permet de récupérer la liste des pions de chaque joueur sans devoir rejouer les coups.
Cela augmente considérablement la taille de la sauvegarde qui reste tout de même assez légère et le traitement en est grandement simplifié.

### Deux projets
Dans notre solution, nous avons mis en place deux projets.
Celui de l'application qui va nous générer la fenêtre et gérer la partie graphique.
Le deuxième projet contient la partie logique et contiendra l'intelligence artificielle. Ce projet est compilé en une DLL que le premier projet référence.
