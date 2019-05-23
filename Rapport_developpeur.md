# Rapport de développement 

## A qui est destiner ce rapport

Ce rapport s'adresse au futur développeur qui vont reprendre , travailler sur le projet. 

## structure du projet 

![architecture_V2](./fichier%20source/architecture_V2.png)

Le client peut accéder à notre FrontEnd via une requête http sur le port 8080 de notre serveur. 

Afin de gérer les connexions et la mise à jour de notre base de donnée se fait via une API rest qui va servir de miroir de notre base de donnée (Postgress). 


# choix implémentions

### Base de données

Nous avions le choix entre plusieurs alternatives pour stocker nos données : une base de données classique (Postgress, MySQL,) une base de données orientées graphe (ArangoDB & GraphQL), laisser notre API rest générer la base de données.

Nous avons très vite écarté le choix d’une base de données orientées graphe car avec notre projet nous n'avons pas le problème de de retour de données insuffisants (*under-fetching*) ou surnuméraires (*over-fetching*) à part au niveau de la pagination des messages que nous pouvons gérer autrement sans déployer une base de données orientées graphe.

Dans notre projet nous avons choisi de ne pas générer automatiquement la base de données par l'API rest bien que cela soit réalisable, nous avons fait ce choix car nous désirions, à des fins pédagogiques, être sûr de ce qui se passe entre la base de données et l'api mais aussi de mieux maîtriser les différentes relations entre nos différentes entités à stocker. 

Une fois notre diagramme de classes fait, nous sommes passé du diagramme entité association au schéma relationnel, dans le but d'avoir une meilleure visibilité de notre base de données, ce qui met à nu toutes les jointures à réaliser côté backend. Nous aurions pu aussi, pour des raisons de performances déterminer la forme normale de notre basse de données. 

Après chaque insertion dans la table vote, le score du message voté doit être mis à jour en fonction de la valeur de la variable booléenne "up vote" du tuple inséré. Pour se faire nous avons eu recours aux triggers (déclencheurs) donc implicitement aux fonctions. Il en est de même pour le rang d'un tag, son rang est mis à jour chaque fois qu'il est lié à une discussion. Ainsi on pourra faire des rapports statistiques, et savoir par exemple les tags les plus récurrents, les messages ayant un score maximal. Il y a moyen de réaliser ces mises à jour grace procédures stockées. Les interactions au niveau de la base de données sont les mêmes pour les deux méthodes. Les procédures stockées different des triggers par la façon dont elles sont appelées. Nous aurons pu remplacer un des triggers par une procédure et ainsi faire varier nos méthodes, mais la version 9.6 de postgres ne prend pas en compte les procédures. 

UML et Use Case

![UML](./fichier%20source/UML.PNG)

Pour plus d'information nous vous prions de vous référer au document UML.md

#### Schéma relationnel

Toutes nos tables ont été traduites en relation En respectant, les régles de passe d'entités aux relations.
Pour plus de détails : [schema relationnel base de donnée](schema-relationnel-base-de-donnée)

Nous avons trois relation en plus, correspondant au passages des associations n à n en rélations. C'est notament le cas des associations est_lier, appartient et message_family

```
    Est_Lier(discussion_id, tag_id)

        Est_Lier.discussion_id reference Discussion.discussion_id, NOT NUL
       Est_Lier.tag_id reference Tag.tag_id
        
    Appartient(departement_id, utilisateur_id)

        Appartient.departement_id reference Departement.departement_id, not null.

        Appartient.utilisateur_id reference Utilisateur.utilisateur_id, not null.

    Message_Family(message_parent, message_fils).

        Message_Family.message_id reference Messages.message_id, not null.

        Message_Family.message_id reference Messages.message_id, not null.
    
```

### ---

### API Springboot

Springboot est un framework très populaire en Java. Dans notre projet, il nous sert à l'API. En particulier, c'est l'intermédiaire entre la base de donnée et le monde externe.

Le code est structure en différents packages:

#### Repository

Les repository sont des interfaces Java qui permettent à JPA de générer des requêtes SQL pour nous. Cette couche d'abstraction permet aux développeurs Java de ne pas avoir à connaître en détail le dialecte SQL de la base de données. Il est également possible d'ajouter des méthodes à ces interfaces qu'on pourra utiliser ailleurs dans notre code, sans jamais avoir à les écrire nous-mêmes. 

Exemple: `List<Discussion> findDistinctBySUjetContaining(String aTrouver); `

Cette méthode est équivalent à un `SELECT DISTINCT * FROM... WHERE ... LIKE` mais à un niveau d'abstraction différent.

#### Model

Correspondances entre la base de donnée (entité) et les classes Java. Afin de faciliter la lecture de ces classes, nous avons utiliser lombok pour avoir des getter/setter ainsi que des constructors générés. 

La magie de ces classes se situe au niveau des annotations:

* Entity: spécifie que c'est une classe qui joue le rôle de model
* GeneratedValue: correspond à un auto incrément en SQL
* JoinColumn, JoinTable, OneToMany, ManyToMany, etc. qui permettent de faire des jointures entre nos différents modèles. 
* JsonIgnore: lorsque l'on ne souhaite pas générer du Json à partir d'un attribut.

En complément aux modèles, on peut utiliser des mécanismes de projection tel que les DTO où les interfaces de projection. Si on sérialise un objet de ce type là, tous les getter seront sérialisés. Ainsi, on peut avoir des projections particulières et plus précises.

#### Controller

Les controllers sont les classes où l'on va préciser quelles routes nous allons exposer dans notre API.

La forme générale est de définir une classe avec l'annotation RestController et RequestMapping. On pourra alors définir des méthodes qui fourniront des routes HTTP en GET/POST/PUT/DELETE. Puis on renverra les objets adéquats, sérialisés dans le corps de la requête, et les codes adéquates dans l'entête. 

Un mécanisme intéressant est l'annotation Autowired qui permet de définir un attribut repository directement lié dans le controller et qui sera garantit persistant (donc lié à la db).

#### Authentification(JWT)

JWT(Json Web Token) est un jeton permettant d’échanger des informations de manière sécurisée. Ce jeton est composé de trois parties, dont la dernière, la signature, permet d’en vérifier la légitimité. JWT est très souvent utilisé pour offrir une authentification sans état au sein d’applications. Plusieurs librairies permettent de manipuler ces tokens évitant ainsi l’écriture d’un code personnel pouvant donner lieu à des vulnérabilités.  


#### Pour aller plus loin

Actuellement, notre application utilise un système de token JWT. Une amélioration possible serait l'utilisation de SpringBoot Security.

Dans un registre différent, un développeur qui souhaiterait modifier les paramètres généraux de l'application devrait le faire dans application.properties. (Connexion à la db, port utilisé, etc.)

### Vue.js

Pour la partie interface, nous avons choisis le célèbre framework javascript Vue.js. 

Une application Vue est composée de "vues" et de "composants". À la manière d'un arbre, on part d'un composant racine dans lequel sont inclus tous les autres composants.

Chaque fichier vue est découpé en trois sections:

* la section **template** qui est du code HTML. Cette section peut contenir des interpolations avec des "moustaches" `{{some property}}` ou des directives v-if, v-for, etc. Celles-ci seront alors converties par Vue en HTML valide et réactif.
* La section **style** qui correspond au CSS du composant. On pourrait également utiliser un style préprocesseur tel que sass, scss, etc.
* **Script** permet de définir les propriétés en tant qu'objet logique de notre composant. On pourra y mettre des attributs, des méthodes, etc. Pour plus de détails sur le fonctionnement d'un composant, il est bien d'avoir en tête le cycle de vie d'un composant Vue. 

#### Modules supplémentaires

Afin de permettre de passer d'une page à l'autre sans rechargement, nous avons utiliser le module vue-router. À cet effet, le fichier router.js permet de déclarer de nouvelles routes.

Autre aspect important: **Vuex**. Lorsque l'on a beaucoup de données et d'états qui doivent rester cohérents entre plusieurs composants d'une application, nous avons besoin d'une seule source de vérité. C'est ce rôle que joue Vuex. Il nous permet de mettre en place un design pattern courant pour gérer les états à travers des getter, mutations et setter. Le tout facilite grandement l'aspect réactif de l'applicaiton.

Finalement, pour faire des requêtes à l'api, nous utilisons Axios.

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