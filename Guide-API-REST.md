# Guide pour faire une bonne API REST
## Des noms, pas des verbes
`/discussions`
pas 
`/getAlldiscussions`

## Utiliser des pluriels
`/discussions`
pas 
`/discussion`
## Méthode adéquate

* GET
* POST
* PUT 
* DELETE

utiliser la méthode adéquate pour l'action à acomplir

## Utiliser des paramètres

Lorsqu'il y a plusieurs informations à passer, utiliser des paramètres

## Utiliser les codes HTTP

* 200 OK
* 201 CRÉÉ
* 202 ACCEPTÉ
* 400 MAUVAISE REQUÊTE
* 401 NON AUTHORISÉ
* 403 INTERDIT
* 404 NON TROUVÉ
* 500 ERREUR INTERNE SERVEUR
* 502 MAUVAISE PASSERELLE

## Pagination

Limiter la taille des requêtes par défaut


### source:
[hackernoon-guide-resful-api](https://hackernoon.com/restful-api-design-step-by-step-guide-2f2c9f9fcdbf)