# Installation
* Téléchargez le projet 
ou clonez le avec la commande `git clone https://github.com/88Anne88/P8-TodoListApp.git`
* Une fois les fichiers installés dans un répertoire, allez dans ce répertoire et lancer la commande `npm install` pour y installer les dépendances.
Pour plus de détails sur les librairies nécessaires allez voir le fichier **package.json**
* Lancez le fichier index.html.

# Général

Arborescense du projet (non exhaustif)

````
p8
|+--index.html
|____+--js
|        +-- app.js
|        +--controller.js
|        +--helpers.js
|        +--model.js
|        +--store.js
|        +--template.js
|        +--view.js
|
|____+--node_modules
|        |____+--todomvc-app-css
|        |        +--index.css
|        |____+--jsdoc
|        |    ...
|        |...
|                   
|____+--test
|        +--ControllerSpec.js
|        +--SpecRunner.html
|
|____+--docs
|        ...
| 
|+--package.json
|+--conf.json`

````

# Présentation des fichiers
* Le dossier `js` contient tous les fichiers javascript nécéssaires à l'application pour faire fonctionner la todo-list.
* Le dossier `node_modules` contient les **dépendences** nécéssaires au projet.
Il contient le framework **jasmine** pour réaliser nos tests.Il contient également **les feuilles de style** de notre application et JSDoc pour générer une documentation détaillée.
* Le dossier `test` contient nos tests unitaires qui fonctionneront avec Jasmine.(le fichier javascript et la page html pour visualiser les résultats des tests)
* Le fichier `index.html` lance l'application dans le navigateur. 
* Le fichier `package.json` liste les dépendances nécéssaires à installer avec **npm**.
* Le fichier `conf.json` permet de générer une documentation JSDOC si souhaité pour approfondir la documentation du projet.

# Fonctionnement technique:
Notre application est basée sur une architecture **Model-Vue-Controller**(MVC) en Javascript.
Nous avons 6 classes: Modele,Store,View,Controlleur,Template,Todo.
le fichier store est une déclinaison du modèle pour stocker les données
le fichier template.js permet de générer une trame de présentation html d'une todo qui est alimentée avec les données rentrées de l'utilisateur.
le fichier helpers.js contient des fonctions qui permettent de manipuler le DOM.
Enfin la logique de l'application est lancée par le fichier App.js.

# helpers.js
les Helpers sont des classes et functions qui ont des fonctionalités qui permettent de rendre des fonctions compliquées ou répétitives plus simples et de garder un code clair. 
içi ces fonctions nous permettent également d'alléger l'application en évitant de charger des dépendances lourdes comme par exemple jQuery pour manipuler le DOM facilement.

* `qs `: Utilise la méthode `querySelector` en rentrant un argument selector (un élément) et scope (autre élément parent).
* `qsa`: Comme qs mais utilise la méthode `queryselectorAll` pour sélectionner tous les éléments.
* `$on` : créer un écouteur d'évènement sur un élément existant avec la méthode `addEventListener `.
* `$delegate` : Attache un gestionnaire d'évènements à un élément existant ou qui sera créé.
* `$parent `: Permet de récupérer le parent d'un élément html en indiquant la balise recherchée.(tagname)

# store.js
il s'agit de la **base de données**.L'objet store est stocké dans le **LocalStorage** du navigateur. 
* `Store`: Créer une nouvelle base de données sous la forme d'un objet ayant pour clé 'todos' et pour valeur une collection de tâches.Celle collection sera vide[] au démarrage de l'application.
* `Store.prototype.find` : Trouve une donnée dans la base à partir d'une requête (query)
* `Store.prototype.findAll` : Récupère toutes les données de la collection todos[].
* `Store.prototype.save` : Enregistre la tâche dans la bdd,si la tâche existe déja cela actualise ses propriétés, sinon cela créer une nouvelle tâche todo.
* `Store.prototype.remove` : Retire une tâche todo de la base.
* `Store.prototype.drop` : Efface toute la base ;en réinitialisant les todos en une collection vide [].

# model.js
Ce fichier va initialiser le model de tâche todo et s'occupera de récupérer et de gérer les informations dans la base.

* ` Model `: Créé une nouvelle instance de Model et lui associe une base de donnée dans une propriété **storage**.
* `Model.prototype.create` : Créé un nouvel objet model todo et l'enregistre dans la base.
* ` Model.prototype.read` : Recupère dans la base un modèle todo selon une requête (un nb d'id ou un nom).Si l'argument requête n'est pas rentré cela retourne toutes les todos de la base.
* `Model.prototype.update` : Met à jour un model todo selon son id.
* `Model.prototype.remove` : Supprime un model todo de la base selon son id.
* `Model.prototype.removeAll` : Supprime toutes les tâches de la base.
* `Model.prototype.getCount` : Retourne le compte de toutes les tâches todos.


# template.js
Ce fichier fourni une trame HTML qui sera gérée et actualisée par le fichier view.js
* `Template()` : Fourni un template HTML par défaut.
* `Template.prototype.show` : Récupère le template par défaut et y insert les données rentrées de la tâche todo.
* `Template.prototype.itemCounter` : Affiche le nombre de tâches actives restantes.
* `Template.prototype.clearCompletedButton` : Affiche le bouton "Clear completed" dès qu'une tâche est complétée.


# view.js
Ce fichier gère l'affichage et la manipulation du DOM à partir du template qu'on aura défini dans template.js et des données fournies par le controller (via le Model).

La fonction View permet 2 types d'actions : 

* Attache un évènement d'une tâche donnée avec un gestionnaire d'évènement **(bind)**
* Faire le rendu d'une commande avec ses options **(render)**

Les fonctions:

* `View(template)` : Définit le template rentré en paramètre et gère la manipulation du DOM via les classes CSS.
* `View.prototype._removeItem` : Supprime l'élément div contenant une tâche todo selon son id.
* `View.prototype._clearCompletedButton` : Affiche ou masque le bouton "Clear completed".
* `View.prototype._setFilter `: "Active" visuellement le bouton de filtre sélectionné.
* `View.prototype._elementComplete` : Barre ou un todo si il a la classe '.completed', ou sinon enlève la barre.
* `View.prototype._editItem` : Gère l'affichage provisoire d'un todo existant lors de l'édition de son titre.
* `View.prototype._editItemDone` : Remet un affichage normal au todo qui vient d'être modifié.
* `View.prototype.render` : Lance une des fonctions d'affichage suivantes selon la commande demandée en paramètre.

    * **showEntries** : affiche les todos.
    * **removeItem** : supprime un todo.
    * **updateElementCount**: actualise le nombre de todos.
    * **clearCompletedButton** : actualise le bouton Clear completed.
    * **contentBlockVisibility** : affiche ou masque le "footer" de la todo-list.
    * **toggleAll** : Change le statut de tous les todos en complété.
    * **setFilter** : Gère l'affichage de la vue selon les filtres.
    * **clearNewTodo** : Vide le champ texte de la todo.
    * **elementComplete** : Gère l'affichage d'un todo complété.
    * **editItem** : Gère l'affichage d'un todo en cours de modification.
    * **editItemDone** : Gère l'affichage d'un todo dont la modification vient d'être terminée.

* `View.prototype._itemId `: Récupère l'ID d'un todo.
* `View.prototype._bindItemEditDone` : Gère l'affichage lors de la perte de focus du todo en cours d'édition.
* `View.prototype._bindItemEditCancel` : Gère l'affichage du todo dont la modification est annulée.
* `View.prototype.bind` : Attache un gestionnaire d'évènement (handler) à un évènement rentré en paramètre, afin d'effectuer rendu particulier.

# controller.js
Le controller est le chef d'orchestre de l'application. il **met en relation** les données **(Model)** et l'affichage de la page **(View)** _en fonction des actions de l'utilisateur_.

* `Controller(Model,View)` : Crée le lien entre l'instance Model et l'instance View.
* ` Controller.prototype.setView` : Charge et Initialise la vue en fonction de la route de l'url demandé.
* `Controller.prototype.showAll `: Récupère et Affiche tous les todos de la base.
* `Controller.prototype.showActive` : Affiche toutes les tâches en cours (actives).
* `Controller.prototype.showCompleted` : Affiche toutes les tâches todos complétées.
* `Controller.prototype.addItem` : Ajoute dans le DOM et enregistre un nouveau todo.
* `Controller.prototype.editItem` : Lance le mode de modification d'un todo.
* `Controller.prototype.editItemSave` : Enregistrer un todo dont le titre a été modifié.
* `Controller.prototype.editItemCancel` : Annule la modification du titre d'un todo.
* `Controller.prototype.removeItem` : Supprime un todo du DOM et de la base donnée.
* `Controller.prototype.removeCompletedItems` : Supprime tous les todos complétés.(du DOM et de la base).
* `Controller.prototype.toggleComplete` : Coche ou décoche un todo et actualise le statut dans la base (completed).
* `Controller.prototype.toggleAll` : Coche ou décoche tous les todos et les actualise dans la base.
* `Controller.prototype._updateCount` : Met à jour le nombre de todos actifs restant.
* `Controller.prototype._filter` : Filtre les todos selon la route active. (All,Active ou Completed)
* `Controller.prototype._updateFilterState` : Actualise et Affiche les todos en fonction de l'url demandée.

# app.js
Ce fichier permet de lancer l'application.Il permet d'initialiser la base de donnée, le modèle, la vue et le controller.
Il gère la vue au démarrage, au chargement de la page et lors de changement d'url.

* `Todo(name)` : Initialize la classe Todo en lui donnant les propriétés storage,model,view,controller,template.
On créer ensuite notre todo-list avec une instance de la classe Todo,nommée **todo** avec en nom de database **"todos-vanillajs"** 

La base "todos-vanillajs" sera stockée dans le LocalStorage du navigateur. Elle crée une instance du model qui permettra d'intéragir avec les données (créer, lire, mettre à jour, effacer).la view par défaut est attachée au template. Le controller fait alors le lien entre le model et la view.

* ` setView()` : Gère le chargement de la vue via le controller en fonction de l'url rentrée. Cette fonction est appelée au chargement de la page et au changement de hash de la route (url).



