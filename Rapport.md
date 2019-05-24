# Rapport ---
# Introduction
Le département TIC de la HEIG-VD prévoit durant le quatrième semestre de formation, un projet de semestre à effectuer en groupe (six étudiants dans notre cas). Le dessein était d'abord de mettre en œuvre les connaissances acquises tout au long des semestres précédents. Ensuite de prendre conscience des impératifs d'organisation, de communication et de planification inhérents au travail de groupe. Enfin de réaliser un projet d'une certaine ampleur. Nous disposons de seize semaines, au terme desquelles, nous devons rendre un projet complet et fonctionnel, ainsi que des documentations adéquates. Entre autres manuel d'utilisation, guide d'installation, un rapport. Nous devons également être capables de présenter et défendre le travail effectué durant le temps imparti. Un crédit valant trente heures de travail, le temps de travail est de cinq cent quarante heures pour toute l’équipe, soit en moyenne cinq heures et demie par membres du projet, par semaine. 
L'équipe de projet est formée d'Alexandre Gabrieli (Intégration Manager/secrétaire/responsable guide de style), Tiago Póvoa Quinteiro (chef du projet), Créscence Yimnaing (remplaçante chef de projet), Francine Youndzo (git mistress), Cédric Lankeu et Max Caduff. Dans ce rapport, nous allons d'abord expliquer le déroulement du projet et sa conception. Ensuite nous aborderons nos choix d'implémentation et la réalisation du projet. Enfin nous ferons un bilan, et proposerons des manuels d'installation et d'utilisation.

## Contexte
Durant les laboratoires, les assistants/professeurs reçoivent souvent plusieurs fois la même question d'étudiants différents. Donc, non seulement ils sont amenés à se répéter, aussi juste une partie de la classe récit l’information, et un absent ne profitera pas de l'information. Telles sont quelques raisons qui nous ont amenés à mettre sur pied un forum de discussion web spécialisé, pour les étudiants de la HEIG-VD donc l'accès se fera via l'adresse email de l'école. Les discussions porteront sur les matières couvertes en cours ou encore des questions à intérêt personnel. Nous avons jugé nécessaire de ne pas restreindre les discussions au département, car nous avons des sujets traités par des étudiants de département différents. À l'instar de l’informatique (INF ou Info) pour les départements TIC et TIN.
## Objectifs
Notre programme a pour but de proposer une application qui est un forum de discussions web, offrant un service, principalement à tous les étudiants de la HEIG-VD leur permettant de poser des questions en lien avec leurs cours ou avec l’école et répondre à d’autres étudiants posant des questions. L'application gère les fils de discussion et les réponses ainsi que le nombre de postings par page et un mécanisme de pagination pour se déplacer dans des sujets populaires. Les étudiants pourront donc créer un compte, créer, modifier et supprimer des messages, répondre à des messages et faire des recherches. 
## Déroulement du projet
### Planification
Voici notre diagramme de Gannt pour la planification initiale du projet ![planif1](fichier%20source/planif1.PNG) ![planif2](fichier%20source/planif2.PNG)
Nous avons relativement bien réussi à nous y tenir. Heureusement, les différentes tâches comportaient des marges dont nous avons eu besoin pour corriger certaines erreurs.
### Organisation
Pour la gestion de l'avancement du projet, nous avons utilisé l'outil en ligne Trello qui permet de faire du "Kanban". 
![trello](fichier%20source/trello.PNG)
Nous avons ainsi pu réduire les tâches à réaliser à une petite granularité pour avancer de manière incrémentale. Aussi, nous avons utilisé le système d’issues de Github en complètement. Entre ces deux outils complémentaires, plus d'une centaine de tâches ont été réalisées.  
### En bref
Durant ce projet, nous avons travaillé en moyenne plus de 80 heures. Nous déplorons que deux de nos camarades aient eu des difficultés à garder leur journal de travail à jour, bien qu'ils aient fourni un effort appréciable à l'aventure.
![Heures](fichier%20source/heure.png)
Durant notre projet, nous avons effectué plus de 320 commits sur un repository de groupes. Afin de faciliter le workflow, chacun avait son fork. Plus de 100 pull requests ont été fermés. 
![Git](fichier%20source/Git.png)
À la fin de notre projet, nous pouvons voir que nous avons majoritairement travaillé sur la partie Spring en Java. Le frontend Vuejs quant à lui occupe la seconde place suivi de Sql.
![Git](fichier%20source/Git2.png)
# Conception 
### Choix des technologies utilisées
Pour notre application de forum, nous avions besoin de gérer la persistance des données, de gérer la logique métier et de mettre en avant une interface accessible. 
Pour la base de données notre choix s'est porté assez naturellement sur PostgreSQL. C'est  un choix robuste et recommandé par les enseignants. De plus, l'approche générale reste très similaire à MySQL sur lequel nous avions déjà de l'expérience par le cours de BDR. Une autre alternative aurait été d'utiliser une base de données Graphes. Elle aurait pu présenter des avantages conséquents si le volume de relations était très important (de la magnitude d'un réseau social), mais le manque d'expérience nous a finalement préféré une voie plus sage. 
Il restait alors à décider de la partie backend. Plusieurs alternatives existaient tel que J2EE, Play, Springboot ou même une alternative en PHP. Cette dernière a été immédiatement repoussée afin de lui préférer un framework en Java, comme chaque membre du groupe était relativement expérimenté et que l'environnement était connu. J2EE a été écarté, car trop impressionnant, Play aurait été une alternative convenable, mais ce sera Springboot qui lui sera préféré. 
Pour l'interface, nous avions le choix entre Thymeleaf (moteur de template Java pour HTML) ou l'un des fameux framework frontend qui sont Angular, React et Vue.js. La deuxième approche nous permettait de davantage découpler backend et frontend. En revanche, Angular et React nous paraissaient trop difficiles à appréhender et ce sera alors Vue.js qui sera choisi. Sa documentation de qualité et sa facilité ont fini par nous convaincre.
### Architecture du projet 
![architecture](fichier%20source/architecture.png)
Notre projet se découpe en trois parties majeures:
1. Une base de données PostgreSQL
La base de données qui assure la persistance. 
2. Une API Springboot
* Elle est chargée de faire des requêtes à la base de données
* Mais également de servir des routes HTTP pour exposer des ressources.
3. Une application web Vue.js
Un framework écrit en JavaScript qui utilise une logique de composants pour fournir une interface réactive et dynamique.
## Maquette
Afin de nous faire une idée du produit que nous allions réaliser, nous avons réalisé une charte graphique puis des maquettes de l'application. Celles-ci ont été effectuées à l'aide de l'outil Adobe XD spécialement conçu pour la création de sites web et d'interfaces d'applications. 
![Maquette_A](fichier%20source/MaquetteHome.png)
# Réalisation
Voici une capture d'écran de notre produit finale. Comme on peut le voir, on est très proche de la maquette de base. Sur cet exemple, on peut voir à l’œuvre le filtre par tags qui trie à la volée les discussions.
![Realisation](fichier%20source/real1.jpg)
Dans cette seconde capture, on peut voir une emphase donnée à un utilisateur qui a un rôle particulier. On pourrait également trier les discussions par score ou date.
![Realisation](fichier%20source/real2.jpg)
Voici un petit extrait de fonctionnalités que nous avons pu implémenter conformément au cahier des charges: 
* On peut s'inscrire, se connecter. Et ce uniquement pour des adresses @heig-vd.ch
* Ajouter des discussions où l'on nous impose un nombre de tags minimal
* On peut répondre à des discussions
* Comme dit ci-dessus, les utilisateurs spéciaux ont une emphase.
* On peut rechercher par tags.
# Améliorations possibles
Si l'on reprenait notre projet, certaines améliorations seraient envisageables, en voici un petit extrait:
* Utiliser Springboot security
* Améliorer l'efficacité des requêtes faites en db en utilisant JPQL (pour avoir des requêtes plus précises)
* Ajouter des triggers pour renforcer la résilience de la base de données.
* Et finalement, une nouvelle phase de conception nous permettrait d'imaginer de nouvelles fonctionnalités à implémenter.
# Conclusion 

## Connaissances acquises

Durant ce projet, nous avons appris les connaissances suivantes:
Gestion de projet Kanban, travail collaboratif avec Github, outils de collaborations Google Drive.
PostgreSQL: Écriture de scripts sql conséquents, création de triggers et de fonctions. Utilisation d'une base de données avec une interface en lignes de commandes. 
Springboot: Approche MVC, Utilisation de Lombok, annotations Java avancées, requêtes HTTP, sérialisation Json, concepts des API Rest, tokens JWT.
Vue.js: fondamentaux du web, JavaScript, design pattern store et interfaces en composants. Création de composants réactifs. Utilisation de données fetch dans une API.
Déploiement Docker complet avec Dockerfile, volumes, docker-compose, créations de scripts, déploiement sur serveur Linux. 
## Bilans personnels 
### Gabrielli Alexandre
Durant ce projet j'ai particulièrement acquis de l'expérience dans le travail de groupe dans le domaine très particulier de l'informatique. En effet notre projet demandait une bonne synchronisation entre les différents membres, car chacun dépendait du travail (et de la réussite) de l'autre. Bien que l'utilisation d'outils tels que git/gant/Kanban nous aide la communication reste un point essentiel.
### Yimnaing Créscence
La réalisation du projet de groupe a été bénéfique pour moi. Dans la mesure où j'ai approfondi mes connaissances dans la gestion des bases de données qui est un domaine qui me passionne. Également dans le développement d'applications web en passant par le déploiement d'une base de données sur docker. La cohésion du groupe, l'entraide et la disponibilité des membres ont été des facteurs importants dans l'accomplissement du projet. J’ai particulièrement apprécié l'organisation du travail en des tâches collectives et individuelles, car chaque membre a pu soumettre ses propositions aux autres membres, et ainsi avoir leurs avis et inversement.
### Youndzo Francine
C'est la première fois que je travaille sur un projet d'une telle envergure et avec autant de personnes impliquées dans le développement.Ce fut une expérience très enrichissante sur plusieurs aspects à savoir: la rédaction du cahier de charge d'une application, le développement de A à Z de ce dernier, la collaboration entre les membres de l'équipe, la gestion des tâches. Ce projet m'a permis de découvrir et de me familiariser avec plusieurs technologies telles que Spring boot, PostgreSQL et vueJs. Mon implication  dans la réalisation du backend m'a permis d'approfondir mes connaissances en programmation java avec Spring Boot qui m'aideront dans la réalisation d'autres projets. Étant étudiante de l'orientation TR j'ai beaucoup appris sur le déploiement des services d'une application sur Docker.
J'aurai désiré m'impliquer autant dans le front-end comme je l'ai fait avec le back-end mais je n'ai malheureusement pas eu cette opportunité, car ces technologies étaient toutes nouvelles pour moi, il fallait les apprendre avant de pouvoir les utiliser , le temps m'était imparti.
Pour ce qui concerne le management de l'équipe, Tiago a été un bon chef de projet qui a su donner des directives claires pour l'avancement du projet.Il a été toujours disponible lorsque nous avions des soucis quitte à nous rencontrer individuellement et a su régler à son niveau les petits soucis internes à l'équipe.
Globalement je pense que c'est une expérience inoubliable qui m'aura permis de bâtir d'excellentes bases pour mes projets futurs.
### Lankeu Cedric
Ce projet a été pour moi une grande expérience. J'ai appris de nouveaux outils(Trello, Git, PostMan, Swagger et bien d'autres...) et de nouvelles technologies utiles pour le développement d'applications web. Ça a aussi été une bonne expérience de travailler en groupe, car j'ai apprécié l'entraide entre les membres et la stratégie utilisée par le chef de groupe pour l'organisation des taches. 
### Tiago Póvoa
Ce projet a été avant tout une expérience humaine. Avoir été chef de projet et gérer de bout en bout de la planification à l'organisation quotidienne était très enrichissant. 
Aussi, j'ai beaucoup apprécié développer des compétences dans le web, étant de cette profession initialement. Je pense, à titre personnel, qu'un projet web de ce type là, avant d'avoir eu les cours associés de troisième année, aura été un challenge et nous aura permis de bien nous préparer pour la dernière étape de nos études.