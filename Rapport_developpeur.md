# Rapport de développement 

## A qui est destiner ce rapport

Ce rapport s'adresse au futur développeur qui vont reprendre , travailler sur le projet. 

## structure du projet 

![architecture_V2](./fichier%20source/architecture_V2.png)

Le client peut accéder à notre FrontEnd via une requête http sur le port 8080 de notre serveur. 

Afin de gérer les connexions et la mise à jour de notre base de donnée se fait via une API rest qui va servir de miroir de notre base de donnée (Postgress). 

##commande d'installation des services sur docker 
Schéma

## Guides de styles du projet

### SQL
[Sql coding style guide](Sql-coding-style-guide)
### Java
voir la page suivante:
[Guide de Style Java](Guide-de-Style-Java)
***
### Vue.js
[Convetions officielles](https://fr.vuejs.org/v2/style-guide/)
### CSS
> Utiliser sass/scss pour vos styles
* Utiliser des variables pour stocker les styles récurents
* todo

### wiki gitHub 

#### Que mettre sur le wiki

Tout les documents qui s'adresse au développeur doivent être accessible sur le GitHub du projet.

##### Langage

 Ce document doit être rédiger en markdown

##### insertion d'une image 

* le format de l'image doit être "PNG".

* mettre les images en racine du wiki (pas d'autre solution):
 <center><div>![titre](monImage.PNG)</div></center>

		un exemple :

<center><div>![diagram UML](Diagrame_UML.PNG)</div></center>