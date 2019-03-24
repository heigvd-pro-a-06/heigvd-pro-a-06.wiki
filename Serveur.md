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
locale -a 
```
pour installer une nouvelle (ici fr_CH) alors qu'elle n'est pas dans la liste faire 
```sh
sudo locale-gen fr_CH
sudo locale-gen fr_CH
```
Il faut ensuite redemarer le service postgres
```sh
service postgres restart
```