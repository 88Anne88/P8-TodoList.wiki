# Fonctionnement de notre application

Simple application de **gestionnaire de listes**.

Il suffit d'utiliser toujours le même navigateur et les tâches sont stockées dans le **localStorage** de l'utilisateur.
La liste réapparaitra à chaque réouverture de la page par le navigateur.

L'application permet de créer autant de tâches que nécessaire.

Nous pouvons ajouter, supprimer ou éditer une tâche "todo".


Un filtre permet de gérer la vue sur:

* toutes les tâches
* seulement les tâches en cours actives
* seulement les tâches completées

## Détails d'utilisation
## Accueil/ Création d'une tâche
Au lancement de l'application une fenêtre propose d'entrer une tâche à effectuer.
il suffit de rentrer le nom de la tâche et cliquer "enter" pour l'ajouter à la liste.
![image accueil](https://zupimages.net/up/20/01/8trk.png)

## Supprimer une tâche
Quand une tâche est crée il est possible de la supprimer à tout moment en cliquant sur la croix.
![image suppression tâche](https://zupimages.net/up/20/01/dxq0.png)

## Compléter une tâche
Une fois la tâche accomplie on peut cocher la checkbox pour la passer en "completed".
la tâche se grisera et sera barrée.
![checkbox pour completer tâche](https://zupimages.net/up/20/01/j4y0.png)

## Filtrer la vue des tâches
On peut filtrer la vue des tâches selon leur statut en cliquant sur les boutons suivant:
* "All" :pour voir toutes les tâches.
* "Active": pour voir seulement les tâches en cours.
* "Completed": pour voir seulement les tâches accomplies.
![filtrer la vue](https://zupimages.net/up/20/01/t3cd.png)

## Toggle all: Changer le statut de toutes les tâches en même temps.
En cliquant sur la flèche toggleAll on passe toutes les tâches en complétées ou actives.
Et le nombre de tâches restantes s'actualisera en conséquence.
![bouton toggleAll](https://zupimages.net/up/20/01/8flp.png)

## Supprimer les tâches accomplies:
En cliquant sur le bouton "Clear Completed", toutes les tâches déjà complétées seront supprimées.
