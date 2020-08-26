Le projet est bâti sur une architecture MVC en JavaScript.

![Schéma d'une architecture MVC](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Mod%C3%A8le-vue-contr%C3%B4leur_%28MVC%29_-_fr.png/370px-Mod%C3%A8le-vue-contr%C3%B4leur_%28MVC%29_-_fr.png)

Des variables globales, qui seront utiles dans tout le reste du code, sont définies dans le fichier **helpers.js**. Il s'agit de fonction servant à manipuler le DOM et à gérer les événements. De plus, dans le fichier **app.js**, tous les composants (storage, model, template, view, controller) sont instanciés.

## Le contrôleur

Comme nous le voyons sur l'illustration, le parcours dans les fichiers qui composent l'architecture MVC est déclenché par l'utilisateur qui fait une requête. Le contrôleur récupère cette requête. Dans **app.js**, deux événements, qui se déclenchent au chargement de la page et au changement d'URL, permettent l'appel de la fonction setView du contrôleur.