# Serveur

## connexion via ssh

### Windows

```sh
ssh heiguser@IP.IP.IP.IP
<<<<<<< HEAD
=======
```

## instalation faite
* git
* postgres
* nouvelle locale fr_CH
* maven

## commande 
### suprimer un dossier non vide
```sh
rm -r mydir
```


### pour avoir le rôle postegres 
```sh
sudo -u postgres -i 
```
#### se connecter a une database 
```sh
sql Forum
```
##### info de connection
```sh
\conninfo
```
### pour voir la liste des users
```sh
sudo postgres -c '\du' 
```
### Lancer les script sql 
```sh
sudo -u postgres -i 
psql -a -f "/home/git/heigvd-pro-a-06/script_db/useranddb.sql"
```
### problème de locale
trouver celle installer sur la machine avec 
```sh
locale -a 
```
pour installer une nouvelle (ici fr_CH) alors qu'elle n'est pas dans la liste faire 
```sh
sudo locale-gen fr_CH
```
Il faut ensuite redemarer le service postgres
```sh
service postgres restart
```
Attention cela ne suffit pas il faut que la database soit créer avec un encodage qui correspond au type ainsi que template0 qui permet d'avoir un encodage différent entre le script (UTF8 et la dataBase), pour notre base de donner voici nos option de locale, encodage, et template.
```postgresql
    ENCODING = 'LATIN1'
    LC_COLLATE = 'fr_CH'
    LC_CTYPE = 'fr_CH'
    TEMPLATE template0
>>>>>>> e6f85cf2fee39b4725c97d90cf05772aa1ee9dd7
```