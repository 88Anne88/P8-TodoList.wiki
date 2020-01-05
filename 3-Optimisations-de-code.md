Les améliorations suivantes ont permis d'optimiser le code de l'application.

# Corrections de bugs:

* **Faute de frappe**:

Dans le fichier **controller.js**, l.17, la méthode `addItem(title)` comportait une faute de frappe, indiquée *adddItem(title)*.Ceci empéchait la création de todos.

````
self.view.bind('newTodo', function (title) {

    self.**addItem(title)**; //correction1

});
````

* **conflit possible entre deux IDs identiques**:

Dans le fichier **store.js**, l.87, la fonction générant les ID des todos comportait une faille, car plusieurs todos pouvaient potentiellement se voir attribuer la même ID.

J'ai donc ajouté une vérification qui regénère une newId si une Id est similaire. 
````
// Generate an ID
		var newId = "";
		var charset = "0123456789";

		for (var i = 0; i < 6; i++) {
			newId += charset.charAt(Math.floor(Math.random() * charset.length));
		}

		//Correction2:  Check and make sure the newId generated doesn't already exist
		todos.forEach(t => {
			while(t.id === newId){
				newId += charset.charAt(Math.floor(Math.random() * charset.length));
				}
			});

````
* **Bug Css**:
Une partie de code empéchait l'affichage des checkbox pour définir les tâches complétées.
J'ai donc fait quelques modifications dans le fichier **node_modules/todomvc-app-css/`index.css`**.

Annulation du `background: 'none'` dans les requêtes Media.
````
@media screen and (-webkit-min-device-pixel-ratio:0) {

    .toggle-all,.todo-list li .toggle {

        background: none;

    }
}
````
Ajout d'une image en background et changé le "content" en none pour les "checked".
````
.todo-list li .toggle:checked {
	background-image: url('data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20width%3D%2240%22%20height%3D%2240%22%20viewBox%3D%22-10%20-18%20100%20135%22%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2250%22%20r%3D%2250%22%20fill%3D%22none%22%20stroke%3D%22%23bddad5%22%20stroke-width%3D%223%22/%3E%3Cpath%20fill%3D%22%235dc2af%22%20d%3D%22M72%2025L42%2071%2027%2056l-4%204%2020%2020%2034-52z%22/%3E%3C/svg%3E');content: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="-10 -18 100 135"><circle cx="50" cy="50" r="50" fill="none" stroke="#bddad5" stroke-width="3"/><path fill="#5dc2af" d="M72 25L42 71 27 56l-4 4 20 20 34-52z"/></svg>');
    content: none;
}

````
# Optimisation de Code:

* **Suppression d'un console/log inutile:**

 dans le fichier controller.js l.172.
````
self.model.remove(id, function () {
    self.view.render('removeItem', id);
    console.log("Element with ID: " + id + " has been removed.");	
});

````
* **Suppression de fichiers inutiles:**

Suppression dans le fichier **index.html** des liens vers les fichiers **base.css** et **base.js**.
En effet le script **base.js** appel un fichier **learn.json** manquant qui provoque une erreure, 
et pénalise la performance du site.
Ce fichier n'est pas utile à notre projet, il ajoute un sidebar avec des informations sur le langage javascript.

De même le fichier base.css nous est inutile, c'est une feuille de style associée au fichier learn.json.

`<!link rel="stylesheet" href="node_modules/todomvc-common/base.css">`

`<!script src="node_modules/todomvc-common/base.js"><!/script>`

# Tests unitaires:
Nous testons l'application avec **Jasmine** installé avec la commande `npm install` dans le dossier **node_modules**.
Tous les tests se trouvent dans le fichier **controllerSpec.js**.
Les tests suivants ont été ajoutés pour vérifier le controller:

* show entries on start-up L.61
* show active entries L.85
* show completed entries L.97
* highlight "All" filter by default L.151
* highlight "Active" filter when switching to active view L.160
* should toggle all todos to completed L.169
* update the view L.183
* add a new todo to the model L.198
* remove an entry from the model L.243















