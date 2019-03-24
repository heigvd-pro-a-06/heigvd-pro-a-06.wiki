# Serveur

## connexion via ssh

### Windows

```sh
ssh heiguser@IP.IP.IP.IP
```

## instalation faite
* git
* postgres 

## commande 
### pour avoir le rôle postegres 
```sh
sudo -u postgres -i 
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
### problème de locate
trouver celle installer sur la machine avec 
```sh
locate -a 
```

