# Rapport

################# TO DO : structurer le rapport(Qu'est ce qui va dans le rapport_dev ?)

*Format temporaire pour la rédaction, après on passera sur quelque chose de plus propre*

*todos: cette section est à retirer à la fin*

> - Mettre en œuvre un maximum de notions acquises dans les cours qui précèdent
> - Acquérir des connaissances techniques / scientifiques nouvelles
> - Prendre conscience des difficultés liées au travail en groupe (organisation, planification, communication)
> - Livrer un projet : propre, documenté et opérationnel
>
> 
>
> Le rapport final inclut le manuel utilisateur, manuel d'installation et de la documentation
>
> - Pour vos rapports (principal, manuel utilisateur / d'installation), pensez à:
>   - Structurer la documentation et fournir une table des matières
>   - Etre bref / simple, mais précis
>   - Soigner la rédaction (grammaire et orthographe)
>   - Soigner la présentation (numérotation des chapitres et sous-chapitres, en-tête, pied-de- page, numérotation des pages, liste des figures…)
>   - Vérifier que les figures sont facilement lisibles
>   - Numéroter et donner une description des figures
>   - Prendre position, justifier vos choix parmi les alternatives existantes
> - Une fois vos rapports écrits, faites-les relire / corriger par vos camarades !
___

*ici table des matières*

to_complete

---

# Introduction

Le département TIC de la HEIG-VD prévoit durant le quatrième semestre de formation, un projet de semestre à effectuer en groupe (six étudiants dans notre cas). Le dessein était d'abord de mettre en œuvre les connaissances acquises tout au long des semestres précédents. Ensuite de prendre conscience des impératifs d'organisation, de communication et de planification inhérent au travail de groupe. Enfin de réaliser un projet d'une certaine ampleur. Nous disposons de seize semaines, au terme desquelles, nous devons rendre un projet complet et fonctionnel, ainsi que des documentations adéquates. Entre autres manuel d'utilisation, guide d'installation, un rapport. Nous devons également être capable de présenter et défendre le travail effectué durant le temps imparti. Un crédit valant trente heures de travail, le temps de travail est de cinq cent quarante heures pour toute l’équipe, soit en moyenne cinq heures et demie par membres du projet, par semaine. 

L'équipe de projet est formé d'Alexandre Gabrieli (Intégration Manager/secrétaire/responsable guide de style), Tiago Póvoa Quinteiro (chef du projet), Créscence Yimnaing (remplaçante chef de projet), Francine Youndzo (git mistress), Cédric Lankeu et Max Caduff. Dans ce rapport, nous allons d'abord expliquer le déroulement du projet et sa conception. Ensuite nous aborderons nos choix d'implémentation et la réalisation du projet. Enfin nous ferons un bilan, et proposerons des manuels d'installation et d'utilisation.


## Contexte

Durant les laboratoires, les assistants/professeurs reçoivent souvent plusieurs fois la même question d'étudiants différents. Donc, non seulement ils sont amenés à se répéter, aussi juste une partie de la classe récit l’information, et un absent ne profitera pas de l'information. Tels sont quelques raisons qui nous ont amené à mettre sur pied un forum de discussion web spécialisé, pour les étudiants de la HEIG-VD donc l'accès se fera via l'adresse email de l'école. Les discussions porteront sur les matières couvertes en cours ou encore des questions à intérêt personnels. Nous avons jugé nécessaire de ne pas restreindre les discussions au département car nous avons des sujets traités par des étudiants de département différents. A l'instar de l’informatique (INF ou Info) pour les départements TIC et TIN.

## Objectifs

Notre programme a pour but de proposer une application qui est un forum de discussions web, offrant un service, principalement à tous les étudiants de la HEIG-VD leur permettant de poser des questions en lien avec leurs cours ou avec l’école et répondre à d’autres étudiants posant des questions. l'application gère les fils de discussion et les réponses ainsi que le nombre de postings par page et un mécanisme de pagination pour se déplacer dans des sujets populaires. les étudiants pourront donc créer un compte, créer, modifier et supprimer des messages, répondre à des messages et faire des recherches. 

## Déroulement du projet

### Planification

Voici notre diagramme de Gannt pour la planification initiale du projet

![planif1](fichier%20source/planif1.PNG)

![planif2](fichier%20source/planif2.PNG)

Nous avons relativement bien réussi à nous y tenir. Heureusement, les différentes tâches comportaient des marges dont nous avons eu besoin pour corriger certaines erreurs.

### Organisation

Pour la gestion de l'avancement du projet, nous avons utilisé l'outil en ligne Trello qui permet de faire du "Kanban". 

![trello](fichier%20source/trello.PNG)

Nous avons ainsi pu réduire les tâches à réaliser à une petite granularité pour avancer de manière incrémentale. Aussi, nous avons utilisé le système de issues de Github en complètement. Entre ces deux outils complémentaires, plus d'une centaines de tâches ont été réalisés.  

### En bref

to_complete

Durant notre projet, nous avons effectué plus de 320 commits sur un repository de groupes. Afin de faciliter le workflow, chacun avait son fork.

![Git](fichier%20source/Git.png)

À la fin de notre projet, nous pouvons voir que nous avons majoritairement travaillé sur la partie Spring en Java. Le frontend Vuejs quant à lui occupe la seconde place suivi de Sql.

![Git](fichier%20source/Git2.png)

# Conception

Choix des technologies utilisées

Pour notre application de forum, nous avions besoin de gérer la persistance des données, de gérer la logique métier et de mettre en avant une interface accessible. 

Pour la base de données notre choix s'est porté assez naturellement sur PostgreSQL. C'est  un choix robuste et recommandé par les enseignants. De plus, l'approche générale reste très similaire à MySQL sur lequel nous avions déjà de l'expérience par le cours de BDR. Une autre alternative aurait été d'utiliser une base de données Graphes. Elle aurait pu présenter des avantages conséquents si le volume de relations était très important (de la magnitude d'un réseau sociale), mais le manque d'expérience nous a finalement préféré une voie plus sage. 

Il restait alors à décider de la partie backend. Plusieurs alternatives existaient tel que J2EE, Play, Springboot ou même une alternative en PHP. Cette dernière a été immédiatement repoussée afin de lui préférer un framework en Java, comme chaque membre du groupe était relativement expérimenté et que l'environnement était connu. J2EE a été écarté car trop impressionnant, Play aurait été une alternative convenable mais ce sera Springboot qui lui sera préféré. 

Pour l'interface, nous avions le choix entre Thymeleaf (moteur de template Java pour HTML) ou l'un des fameux framework frontend qui sont Angular, React et Vue.js. La deuxième approche nous permettait de davantage découpler backend et frontend. En revanche, Angular et React nous paraissaient trop difficiles à appréhender et ce sera alors Vue.js qui sera choisit. Sa documentation de qualité et sa facilité ont finit par nous convaincre.

### Architecture du projet 

![architecture](fichier%20source/architecture.png)

Notre projet se découpe en trois partie majeures:

1. Une base de données PostgreSQL

   La base de données qui assure la persistance. 

2. Une API Springboot
   * Elle est chargé de faire des requêtes à la base de données
   * Mais également de servir des routes http pour exposer des ressources.

3. Une application web Vue.js

   Un framework écrit en javascript qui utilise une logique de composants pour fournir une interface réactive et dynamique.

## Maquette

Afin de se faire une idée du produit que nous allions réaliser, nous avons réalisé une charte graphique puis des maquettes de l'application. Celles-ci ont été effectuées à l'aide de l'outil Adobe XD spécialement conçu pour la création de sites web et d'interfaces d'applications. 

![Maquette_A](fichier%20source/MaquetteHome.png)

## Base de données


### choix implémentions

Nous avions le choix entre plusieurs alternatives pour stocker nos données : une base de données classique (Postgress, MySQL,) une base de données orientées graphe (ArangoDB & GraphQL), laisser notre API rest générer la base de données.

Nous avons très vite écarté le choix d’une base de données orientées graphe car avec notre projet nous n'avons pas le problème de de retour de données insuffisants (*under-fetching*) ou surnuméraires (*over-fetching*) à part au niveau de la pagination des messages que nous pouvons gérer autrement sans déployer une base de données orientées graphe.

Dans notre projet nous avons choisi de ne pas générer automatiquement la base de données par l'API rest bien que cela soit réalisable, nous avons fait ce choix car nous désirions, à des fins pédagogiques, être sûr de ce qui se passe entre la base de données et l'api mais aussi de mieux maîtriser les différentes relations entre nos différentes entités à stocker. 

Une fois notre diagramme de classes fait, nous sommes passé du diagramme entité association au schéma relationnel, dans le but d'avoir une meilleure visibilité de notre base de données, ce qui met à nu toutes les jointures à réaliser côté backend. Nous aurions pu aussi, pour des raisons de performances déterminer la forme normale de notre basse de données. 

Après chaque insertion dans la table vote, le score du message voté doit être mis à jour en fonction de la valeur de la variable booléenne "up vote" du tuple inséré. Pour se faire nous avons eu recours aux triggers (déclencheurs) donc implicitement aux fonctions. Il en est de même pour le rang d'un tag, son rang est mis à jour chaque fois qu'il est lié à une discussion. Ainsi on pourra faire des rapports statistiques, et savoir par exemple les tags les plus récurrents, les messages ayant un score maximal. Il y a moyen de réaliser ces mises à jour grace procédures stockées. Les interactions au niveau de la base de données sont les mêmes pour les deux méthodes. Les procédures stockées different des triggers par la façon dont elles sont appelées. Nous aurons pu remplacer un des triggers par une procédure et ainsi faire varier nos méthodes, mais la version 9.6 de postgres ne prend pas en compte les procédures. 

### UML et Use Case

![UML](./fichier%20source/UML.PNG)

Pour plus d'information nous vous prions de vous référer au document UML.md

### Schéma relationnel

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

## Application front end

### Maquette

to_complete

# Réalisation

to_complete

# Bilan

## Connaissances acquises

to_complete

## Bilans personnels

### Gabrielli Alexandre
Durant ce projet j'ai particulièrement acquis de l'expérience dans le travail de groupe dans le domaine très particulier de l'informatique. En effet notre projet demandait une bonne synchronisation entre les différents membres car chacun dépendait du travail (et de la réussite) de l'autre. Bien que l'utilisation d'outils tels que git/gant/Kanban nous aide la communication reste un point essentiel.

### Créscence Yimnaing
La réalisation du projet du groupe a été bénéfique pour moi. Dans la mesure où j'ai approfondi mes connaissances dans la gestion des bases de données qui est un domaine qui me passionne. Également dans le développement d'applications web en passant par le déploiement d'une base de données sur docker. La cohésion du groupe, l'entraide et la disponibilité des membres ont été des facteurs importants dans l'accomplissement du projet. J’ai particulièrement apprécié l'organisation du travail en des taches collectives et individuelles, car chaque membre a pu soumettre ses propositions aux autres membres, et ainsi avoir leurs avis et inversement.

# Annexes

## Manuel d'installation

### Dépendances / Prérequis

PostgreSQL 9.6.12

Java JDK 11 

Springboot 2.1.3 

Voir pom.xml pour les dépendances supplémentaires du backend.



Node.js 11.11.0 

npm 6.9.0 

Vue.js 3.5.1 

Voir package.json pour les dépendances supplémentaires du frontend.

### Build et installation

to_complete

## Manuel d'utilisation

to_complete


