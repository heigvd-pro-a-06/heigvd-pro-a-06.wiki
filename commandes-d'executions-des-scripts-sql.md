# Commandes d'execution des scripts sql

Date: 23-03-2018

## Creation du user et de la base de donnée.

vous aurez besoin de votre mot de passe utilisateur postgres et du chemin vers le fichier *useranddb.sql*

```php
>psql -U postgres -a -f "chemin_vers_useranddb.sql"
```

*A fonctionné sur OSX:*
```
>psql postgres <superuser> -f useranddb_osx.sql
```


## création des tables

vous aurez besoin de votre mot de passe utilisateur(yourpass pour segdefaultapi),  du nom de la base de donnée crée plus haut (Forum) et du chemin vers le fichier *tables.sql*.

```php
>psql -U segfaultapi -d Forum -a -f "chemin_vers_tables.sql"
```

*A fonctionné sur OSX:*
```
>psql Forum segfaultapi -f tables.sql
```
 
# Commandes utiles dans une ligne de commandes *SQL*

### Afficher toutes les db:

`\l`

### Se connecter sur une db en particulier

sur windows:
` psql Forum  segfaultapi`

`\connect <nom-db>`

### Afficher toutes les relations: (tables)

`\dt`

### Afficher les utilisateurs

`\du`
