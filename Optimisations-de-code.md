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

annulation du `background: 'none'` et ajout d'une image en background.
````
@media screen and (-webkit-min-device-pixel-ratio:0) {

    .toggle-all,.todo-list li .toggle {

        background: none;

    }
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















