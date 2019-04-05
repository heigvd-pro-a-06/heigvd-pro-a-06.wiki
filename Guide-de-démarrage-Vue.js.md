# Guide de démarrage
## Prérequis
Il vous faudra...
* Node.js
* npm
* vue cli
## Installation
Il y a trois méthodes pour créer un projet Vue:
* en ajoutant le script CDN. Les composants de vue seront sur un server distant géré par un tier.
* En utilisant le Vue CLI (Command Line Interface)
* En utilisant Vue UI (Démarrer depuis la console, permet de faire quelques trucs en interface graphique).

## Récupérer le projet
Dans la console:
`npm install` pour récupérer les dépendances présentes dans le package.json
 
`vue ui`
Ensuite, importer le projet segfault-vue.
Dans tâches: serve et démarrer la tâche.

Sinon: `npm run serve` depuis la racine du dossier segfault-vue

Dans les deux cas, ça exécutera le serveur node avec notre app vue.js.

# Structure de Vue.js
## Composants
### Template
* HTML brut
* Interpolation

Simplement lorsque l'on a `{{quelquechose}}` On peut remplacer ce texte par quelque chose de calculé dans la partie script 
* Directives vue:
```v-text
v-html
v-show
v-if
v-else
v-else-if
v-for
v-on
v-bind
v-model
v-pre
v-cloak
v-once
```
### Script

La partie Script concerne la logique d'un composant Vue.

Data vs Props
* Data: la mémoire interne d'un composant
* Props: Pour passer des données vers un composant enfant

source: [Props vs Data in Vue](http://michaelnthiessen.com/vue-props-vs-data/)
### Style

# Axios
## Récupérer des données
Pour que Axios puisse récupérer des données sur l'API:
La route demandé doit avoir `@CrossOrigin(origins = "http://<adresse>:<port>")`
pour permettre les CrossOrigin