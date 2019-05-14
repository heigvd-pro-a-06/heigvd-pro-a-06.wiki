# Guide de style SQL



## Vue d'ensemble

```
Vous pouvez utiliser cet ensemble de directives, [les insérer] ou créer votre propre - le
La clé ici est que vous choisissez un style et vous y tenez. Suggérer des changements
ou corriger les bugs, ouvrez un [problème] [un problème] ou une [demande de pull] [pull] sur GitHub.

Ces instructions sont conçues pour être compatibles avec la [Programmation SQL de Joe Celko].
Style] [celko] livre à adopter pour les équipes qui ont déjà lu ce livre
Plus facile. Ce guide est un peu plus critique dans certains domaines et dans d’autres un
un peu plus détendu. Il est certainement plus succinct où [le livre de Celko] [celko]
contient des anecdotes et des raisonnements derrière chaque règle sous forme de prose réfléchie.

Il est facile d’inclure ce guide au format [Markdown] [dl-md] dans le cadre d’une
la base de code du projet ou la référence ici pour toute personne sur le projet à librement
lire - beaucoup plus difficile avec un livre physique.

Le guide de style SQL de [Simon Holywell] [simon] est sous licence Creative Commons
Attribution-ShareAlike 4.0 International License] [licence].
Basé sur un travail de [http://www.sqlstyle.guide] [sqlstyleguide].
```

## Général



### Faire

```
* Utilisez des identifiants et des noms cohérents et descriptifs.
* Faites un usage judicieux des espaces et de l'indentation pour faciliter la lecture du code.
* Stocker les informations de date et heure conformes à la norme [ISO-8601] [iso-8601]
  (`AAAA-MM-JJ HH: MM: SS.SSSSS`).
* Essayez d’utiliser uniquement des fonctions SQL standard au lieu de fonctions spécifiques au fournisseur pour
  raisons de la portabilité.
* Gardez le code succinct et exempt de SQL redondant, tel que des citations inutiles ou
  des parenthèses ou des clauses `WHERE` qui peuvent par ailleurs être dérivées.
* Inclure les commentaires dans le code SQL si nécessaire. Utilisez le style C ouvrant `/ *` et
  fermer `* /` si possible, précéder les commentaires avec `--` et terminer
  les avec une nouvelle ligne.

`` `sql
SELECT file_hash - hachage ssdeep stocké
  FROM fichier_système
 WHERE nom_fichier = '.vimrc';
`` `
`` `sql
/ * Mise à jour de l'enregistrement du fichier après l'écriture dans le fichier * /
UPDATE fichier_système
   SET file_modified_date = '1980-02-22 13: 19: 01.00000',
       taille_fichier = 209732
 WHERE nom_fichier = '.vimrc';
`` `
```

### A Éviter

```
* CamelCase: il est difficile de numériser rapidement.
* Préfixes descriptifs ou notation hongroise tels que `sp_` ou` tbl`.
* Pluriels: utilisez le terme collectif le plus naturel possible. Par exemple
  `staff` au lieu de` employés` ou `personnes` au lieu de` individus`.
* Identificateurs entre guillemets - si vous devez les utiliser, respectez les guillemets doubles SQL92
  portabilité (vous devrez peut-être configurer votre serveur SQL pour prendre en charge cette
  sur le vendeur).
* Les principes de conception orientés objet ne doivent pas être appliqués à SQL ou aux bases de données
  structures.
```

## Conventions de nommage

### Général

```
* Assurez-vous que le nom est unique et n’existe pas en tant que
  [mot clé réservé] [mot-clé réservé].
* Conservez une longueur maximale de 30 octets. En pratique, il s'agit de 30 caractères.
  sauf si vous utilisez un jeu de caractères multi-octets.
* Les noms doivent commencer par une lettre et ne peuvent pas se terminer par un trait de soulignement.
* Utilisez uniquement des lettres, des chiffres et des traits de soulignement dans les noms.
* Évitez d'utiliser plusieurs caractères de soulignement consécutifs, qui peuvent être difficiles à lire.
* Utilisez des traits de soulignement où vous voudriez naturellement inclure un espace dans le nom (en premier
  nom devient `prenom`).
* Évitez les abréviations et si vous devez les utiliser, assurez-vous qu’elles sont couramment utilisées.
  compris.

`` `sql
SELECT nom
  Du personnel;
`` `
```

### Les tables

```
* Utilisez un nom collectif ou, moins idéalement, une forme plurielle. Par exemple (par ordre de
  préférence) `personnel` et` employés`.
* Ne pas préfixer par `tbl` ou tout autre préfixe descriptif ou hongrois
  notation.
* Ne donnez jamais le même nom à une table qu'à l'une de ses colonnes et inversement.
* Évitez, dans la mesure du possible, de concaténer deux noms de table pour créer le nom.
  d'une table de relation. Plutôt que `cars_mechanics`, préférez les 'services`.
```

### Colonnes

```
* Toujours utiliser le nom singulier.
* Dans la mesure du possible, évitez d'utiliser simplement `id` comme identifiant principal de la table.
* N'ajoutez pas une colonne portant le même nom que sa table et inversement.
* Utilisez toujours des minuscules, sauf s'il est logique de ne pas utiliser de noms propres.
```

### Corrélations

```
* Doit avoir un rapport quelconque avec l’objet ou l’expression qu’ils aliasent.
* En règle générale, le nom de la corrélation doit être la première lettre de chaque mot.
  dans le nom de l'objet.
* S'il existe déjà une corrélation avec le même nom, ajoutez un numéro.
* Toujours inclure le mot-clé `AS` — le rend plus facile à lire car il est explicite.
* Pour les données calculées (`SUM ()` ou `AVG ()`), utilisez le nom que vous lui donneriez s'il était
  une colonne définie dans le schéma.

`` `sql
SELECT prénom AS fn
  DE personnel AS s1
  REJOINDRE les étudiants AS s2
    ON s2.mentor_id = s1.staff_num;
`` `
`` `sql
SELECT SUM (s.monitor_tally) AS moniteur_total
  FROM staff AS s;
`` `
```

### Procédures stockées

```
* Le nom doit contenir un verbe.
* Ne préfixez pas `sp_` ou tout autre préfixe descriptif ou hongrois
  notation.
```

### Suffixes uniformes

```
Les suffixes suivants ont une signification universelle garantissant la lecture des colonnes.
et compris facilement à partir du code SQL. Utilisez le suffixe approprié, le cas échéant.

* `_id` - un identifiant unique tel qu'une colonne qui est une clé primaire.
* `_status`: la valeur du drapeau ou un autre statut, de type quelconque, tel que
  `publication_status`.
* `_total` - le total ou la somme d'une collection de valeurs.
* `_num` - indique que le champ contient n'importe quel type de nombre.
* `_name` - signifie un nom tel que` first_name`.
* `_seq` - contient une séquence contiguë de valeurs.
* `_date` - indique une colonne contenant la date de quelque chose.
* `_tally` - un compte.
* `_size` - la taille de quelque chose comme une taille de fichier ou un vêtement.
* `_addr`: une adresse pour l'enregistrement peut être physique ou intangible, telle que
  `ip_addr`.
```

## Syntaxe de requête

### Mots réservés

```
Toujours utiliser les majuscules pour les [mots-clés réservés] [mots-clés réservés]
comme `SELECT` et` WHERE`.

Il est préférable d’éviter les mots-clés abrégés et d’utiliser ceux de longueur complète où
disponible (préférez ABSOLU à ABS).

N'utilisez pas de mots clés spécifiques au serveur de base de données lorsqu'un mot clé SQL ANSI est déjà défini.
existe remplissant la même fonction. Cela contribue à rendre le code plus portable.

`` `sql
SELECT numéro de modèle
  DE téléphones comme p
 WHERE date_publication> '2014-09-30';
`` `
```

### Espace blanc

```
Pour faciliter la lecture du code, il est important que le bon complément de
l'espacement est utilisé. Ne surchargez pas le code et ne supprimez pas les espaces de langage naturel.
```

#### Les espaces

```
Les espaces doivent être utilisés pour aligner le code afin que les mots-clés racine se terminent tous par
la même limite de caractère. Cela forme une rivière au milieu le rendant facile pour
les yeux des lecteurs pour parcourir le code et séparer les mots-clés de la
détail de mise en œuvre. Les rivières sont [mauvaises en typographie] [rivières], mais utiles ici.

`` `sql
(SELECT f.species_name,
        AVG (f.height) AS average_height, AVG (f.diameter) AS average_diameter
   DE LA flore AS
  WHERE f.species_name = 'Banksia'
     OU f.species_name = 'Sheoak'
     OU f.species_name = 'Wattle'
  GROUP BY f.species_name, f.observation_date)

  UNION TOUS

(SELECT b.species_name,
        AVG (b.height) AS average_height, AVG (b.diameter) AS average_diameter
   DE botanic_garden_flora AS b
  WHERE b.species_name = 'Banksia'
     OU b.species_name = 'Sheoak'
     OU b.species_name = 'Wattle'
  GROUP BY b.species_name, b.observation_date)
`` `

Notez que `SELECT`,` FROM`, etc. sont parfaitement alignés tandis que la colonne actuelle
les noms et les détails spécifiques à la mise en œuvre sont alignés à gauche.

Bien que non exhaustif, toujours inclure des espaces:

* avant et après égal (`=`)
* après les virgules (`,`)
* entourant les apostrophes (`'`) sauf entre parenthèses ou avec un tiret
  virgule ou point-virgule.

`` `sql
SELECT a.title, a.release_date, a.recording_date
  FROM albums AS a
 WHERE a.title = 'Charcoal Lane'
    OU a.title = 'Le nouveau danger';
`` `
```

#### Interligne

```
Toujours inclure les nouvelles lignes / espaces verticaux:

* avant `AND` ou` OR`
* après des points-virgules pour séparer les requêtes pour une lecture plus facile
* après chaque définition de mot clé
* après une virgule lors de la séparation de plusieurs colonnes en groupes logiques
* pour séparer le code en sections connexes, ce qui facilite la lisibilité des
  gros morceaux de code.

Garder tous les mots-clés alignés à droite et les valeurs à gauche
crée un espace uniforme au milieu de la requête. Il est beaucoup plus facile de numériser
la définition de la requête est rapidement terminée.

`` `sql
INSERT INTO albums (titre, date de publication, date d'enregistrement)
VALEURS («Charcoal Lane», «1990-01-01 01: 01: 01.00000», «1990-01-01 01: 01: 01.00000»),
       ('The New Danger', '2008-01-01 01: 01: 01.00000', '1990-01-01 01: 01: 01.00000');
`` `

`` `sql
UPDATE albums
   SET release_date = '1990-01-01 01: 01: 01.00000'
 WHERE title = 'Le nouveau danger';
`` `

`` `sql
SELECT a.title,
       a.release_date, a.recording_date, a.production_date - dates regroupées
  FROM albums AS a
 WHERE a.title = 'Charcoal Lane'
    OU a.title = 'Le nouveau danger';
`` `
```

### Indentation

```
Pour que le code SQL soit lisible, il est important que les normes d'indentation
sont suivis.
```

#### Joins

```
Les jointures doivent être en retrait de l’autre côté de la rivière et regroupées avec un nouveau
ligne si nécessaire.

`` `sql
SELECT nom_last
  DE coureurs AS r
       INNER JOIN bikes AS b
       ON r.bike_vin_num = b.vin_num
          ET b.engine_tally> 2

       INNER JOIN crew AS c
       ON r.crew_chief_name: c.last_name
          AND c.chief = 'Y';
`` `
```



#### Sous-requêtes

```
Les sous-requêtes doivent également être alignées sur le côté droit de la rivière, puis posées
en utilisant le même style que toute autre requête. Parfois, il sera logique d'avoir
la parenthèse fermante sur une nouvelle ligne à la même position de caractère que sa
partenaire d'ouverture: cela est particulièrement vrai lorsque vous avez des sous-requêtes imbriquées.

`` `sql
SELECT nom_last,
       (SELECT MAX (ANNÉE (date du championnat))
          DE champions AS c
         WHERE c.last_name = r.last_name
           AND c.confirmed = 'Y') AS last_championship_year
  DE coureurs AS r
 WHERE r.last_name IN
       (SELECT c.last_name
          DE champions AS c
         WHERE YEAR (date du championnat)> '2008'
           AND c.confirmed = 'Y');
`` `
```

### Formalismes préférés

```
* Utilisez «BETWEEN» si possible au lieu de combiner plusieurs instructions
  avec `ET`.
* De même, utilisez `IN ()` au lieu de plusieurs clauses `OR`.
* Si une valeur doit être interprétée avant de quitter la base de données, utilisez le `CASE`
  expression. Les instructions `CASE` peuvent être imbriquées pour former des structures logiques plus complexes.
* Évitez autant que possible d'utiliser des clauses `UNION` et des tables temporaires. Si la
  schéma peut être optimisé pour éliminer la dépendance sur ces fonctionnalités alors il le plus
  devrait probablement être.

`` `sql
SELECT CASE code postal
       QUAND 'BN1' PUIS 'Brighton'
       QUAND 'EH1' ALORS 'Edinburgh'
       Ville de fin
  FROM office_locations
 O pays = 'Royaume-Uni'
   ET Opening_time ENTRE 8 ET 9
   ET code postal IN ('EH1', 'BN1', 'NN1', 'KW1')
`` `
```

## Créer une syntaxe

```
Lors de la déclaration des informations de schéma, il est également important de maintenir la
code lisible. Pour faciliter cela, assurez-vous que les définitions de colonne sont ordonnées et
groupés où il est logique de le faire.

Indent les définitions de colonne de quatre (4) espaces dans la définition `CREATE`.
```

### Choix des types de données

```
* Dans la mesure du possible, n'utilisez pas de types de données spécifiques au fournisseur - ils ne sont pas portables et
  peut ne pas être disponible dans les anciennes versions du logiciel du même fournisseur.
* Utilisez uniquement les types `REAL` ou` FLOAT` où il est strictement nécessaire pour les opérations flottantes.
  les mathématiques ponctuelles préfèrent autrement `NUMERIC` et` DECIMAL` à tout moment. Flottant
  les erreurs d'arrondi sont gênantes!
```

### Spécification des valeurs par défaut

```
* La valeur par défaut doit être du même type que la colonne - si une colonne est déclarée
  `DECIMAL` ne fournit pas de valeur` INTEGER` par défaut.
* Les valeurs par défaut doivent suivre la déclaration du type de données et précéder toute
  Instruction `NOT NULL`.
```

### Contraintes et clés

```
Les contraintes et leur sous-ensemble, les clés, sont un élément très important de tout
définition de la base de données. Ils peuvent rapidement devenir très difficiles à lire et à raisonner
Il est donc important de suivre un ensemble de directives standard.
```

#### Choix des clés

```
Le choix des colonnes qui formeront les clés dans la définition devrait être un
une activité soigneusement étudiée car elle affectera les performances et l’intégrité des données.

1. La clé doit être unique dans une certaine mesure.
2. Cohérence en termes de type de données pour la valeur dans le schéma et valeur inférieure
   probabilité que cela change dans le futur.
3. La valeur peut-elle être validée par rapport à un format standard (tel que celui publié par
   ISO)? Encourager la conformité au point 2.
4. Garder la clé aussi simple que possible sans avoir peur d'utiliser un composé
   clés si nécessaire.

Il s’agit d’un acte pondéré et réfléchi qui doit être effectué à la définition.
d'une base de données. Si les exigences évoluent à l’avenir, il est possible de faire
modifications apportées aux définitions pour les tenir à jour.
```

#### Définir les contraintes

```
Une fois que les clés sont décidées, il est possible de les définir dans le système en utilisant
contraintes avec validation de la valeur de champ.
```

##### Général

```
* Les tableaux doivent avoir au moins une clé pour être complets et utiles.
* Un nom personnalisé devrait être attribué aux contraintes, à l'exception de `UNIQUE`,` PRIMARY KEY`
  et `FOREIGN KEY` où le fournisseur de base de données fournira généralement suffisamment
  noms intelligibles automatiquement.
```

##### Mise en page et commande

```
* Spécifiez la clé primaire en premier, juste après l'instruction `CREATE TABLE`.
* Les contraintes doivent être définies directement sous la colonne à laquelle elles correspondent.
  Indentez la contrainte afin qu'elle s'aligne à droite du nom de la colonne.
* S'il s'agit d'une contrainte multi-colonne, envisagez de la placer au plus près des deux.
  définitions de colonne que possible et où cela est difficile en dernier recours
  incluez-les à la fin de la définition `CREATE TABLE`.
* S'il s'agit d'une contrainte au niveau de la table qui s'applique à la table entière, alors
  devrait également apparaître à la fin.
* Utilisez l'ordre alphabétique où `ON DELETE` vient avant` ON UPDATE`.
* Si cela vous semble logique, alignez chaque aspect de la requête sur le même caractère
  position. Par exemple, toutes les définitions `NOT NULL` peuvent commencer à la même
  position du personnage. Ce n'est pas difficile et rapide, mais cela rend certainement le code
  beaucoup plus facile à numériser et à lire.
```

##### Validation

```
* Utilisez les contraintes `LIKE` et` SIMILAR TO` pour assurer l'intégrité des chaînes
  où le format est connu.
* Lorsque la plage ultime d’une valeur numérique est connue, elle doit être écrite sous la forme
  gamme `CHECK ()` pour empêcher les valeurs incorrectes d'entrer dans la base de données ou
  troncature des données trop volumineuse pour correspondre à la définition de la colonne. En tout cas
  devrait vérifier que la valeur est supérieure à zéro dans la plupart des cas.
* Les contraintes `CHECK ()` doivent être conservées dans des clauses séparées pour faciliter le débogage.
```

##### Exemple

```
`` `sql
CREATE TABLE personnel (
    PRIMARY KEY (staff_num),
    staff_num INT (5) NOT NULL,
    prenom VARCHAR (100) NON NUL,
    pens_in_drawer INT (2) NON NUL,
                   CONSTRAINT pens_in_drawer_range
                   CHECK (pens_in_drawer> = 1 ET pens_in_drawer <100)
)
`` `
```

### Designs à éviter

```
* Les principes de conception orientés objet ne se traduisent pas efficacement en relationnel
  bases de données - évitez cet écueil.
* Placer la valeur dans une colonne et les unités dans une autre colonne. La colonne
  rendre les unités évidentes pour éviter l'obligation de combiner
  colonnes à nouveau plus tard dans l'application. Utilisez `CHECK ()` pour vous assurer que des données valides sont
  inséré dans la colonne.
* Tables [EAV (Entity Attribute Value)] [eav]: utilisez un produit spécialisé destiné à
  gérer ces données sans schéma à la place.
* Fractionnement des données qui devraient être dans une table sur plusieurs en raison d'arbitraire
  des préoccupations telles que l'archivage temporel ou la localisation dans une multinationale
  organisation. Les requêtes ultérieures doivent ensuite fonctionner sur plusieurs tables avec `UNION`
  plutôt que de simplement interroger une table.
```

## References 

https://www.sqlstyle.guide/

https://www.jetbrains.com/help/idea/settings-code-style-sql.html