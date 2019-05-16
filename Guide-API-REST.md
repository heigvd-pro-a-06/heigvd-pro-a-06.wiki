# Guide pour faire une bonne API REST

## Api spec: (disponible)

### /discussions:

/all 
```
[
    {
        "sujet":, 
        "messageID":,
        "score":,
        "auteur":, {
            "utilisateurID":
            "nomUtilisateur": 
        },
        "messageDate":
    }, etc..
]
```

/create

```json
{
    "sujet": ,
    "contenu": ,
    "utilisateurID": 
}
```
### /messages

*Répondre à un message spécifique*

/create 

```
    {
        "contenu": "yoyoyoyoyoyo",
        "messageID": 23,
        "utilisateurID": 1
   }
```

### /tags
/all
```json
[
    {
        "tagId":,
        "nom": ,
        "prioritaire": ,
        "rang":
    },
```
/create

*Même format que le /all*

### /votes

*Les deux retournent quelque chose formaté pareil*

/all

/{id}
```
[
    {
        "upVote": ,
        "messageID": ,
        "utilisateurID":,
        "messageScore":
    }, etc...
]
```

/create

```
    {
        "upVote": true,
        "messageID": 12,
        "utilisateurID": 1
        }
```

---

## Api spec: (proposition)

/Users:

	/validate:
		params: {user: username | email: email, pass: password}
		returns: 200 { jwt: jwt, username: username, role: user | assistant | teacher | admin}

	/new:
		params: {user: username, email: email, pass: password}
		returns: 201 | 500 { error:"error msg" }

	// to check if user exists
	/{username}:
		returns: 200 { exists: true | false}

	/{username}/edit:
		// les champs non modifiés peuvent être vides.
		// accès réservé à l'utilisateur et aux admins (et profs/assist. pour upgrade un utilisateur en assistant)
		params: {jwt: jwt, password: newPassword, role: newRole }
		returns: 200 | 500 { error:"error msg" }
		


/Departments:

	/all: 
		returns: 200 {departments: [dept1, dept2, dept3, …] }

	/add/{newDepartment}: 
		// admins, teachers & assistants only
		params: {jwt: jwt}
		returns: 200 | 500 { error:"error msg" }

	/delete/{department}:
		// admins only
		// est-ce qu'on a vraiment besoin de pouvoir supprimer des départements..?
		params: {jwt: jwt}
		returns: 200 | 500 { error:"error msg" }

/Tags:

	/all: 
		returns: 200 {tags: [tag1, tag2, tag3, …] }

	/add: 
		// logged only
		params: {jwt: jwt, tags: [tag1, tag2, tag3,…] }
		returns: 201 | 500 { error:"error msg" }

	/delete/{tag}: 
		// admins only
		// il faut pouvoir remplacer le tag supprimé par un autre, dans le cas où il y ait juste une faute p. ex.
		params: {jwt: jwt, mergeWith: tagName (optional) }
		returns: 200 | 500 { error:"error msg" }


/Discussions:

	/new:
		// logged only
		params: {jwt: jwt, title: "new title", text: "message text", tags: [tag1, tag2, tag3, …] }
		returns: 201 | 500 { error:"error msg" }

	/subjects:
		params: {filter: latest | popular | username, tags: [tag1, tag2, tag3, …]}
		returns: 200 { subjects: [	 {title: "title 1", id:msgID1, tags: [tag1, tag2, tag3, …]},
						 {title: "title 2", id:msgID2, tags: [tag4, tag5, tag6, …]}, … ] }


	/{id}:
		// le jwt permet de récupérer si l'utilisateur a déjà voté pour les messages ou non, pas envoyé si ! logged.
		// TODO: gérer le cas des messages désignés comme "bonne réponse" par les profs/assist.
		params: {jwt: jwt}
		returns: 200 { title: "disc. title",  messages:  [ <message1>,  <message2>, … ] }
		where <message> = {id: msgID, author: username, date:YYYY-MM-DD-HH-mm-ss, text: "message text", score: nbVotes, hasVoted: up | down | no, childMsg: [ <message1>, <message2>, … ] }


/Messages:

	/new:
		params: {jwt: jwt, parent: msgID, text: "new text message"}
		returns: 201 | 500 { if false: error:"error msg"  }

	/edit:
		// je sais plus trop ce qu'on avait dit sur ça, je trouvais que c'était pas une méga bonne idée (sauf si on fait une review ou on garde l'historique des modifs, mais c'est relou)
		params: {jwt: jwt, id: msgID, text: "edited text message"}
		returns: 200 | 500 { error:"error msg"  }
	/vote
		// logged only
		params: {jwt: jwt, id: msgID, vote: up | down | no }
		returns: 200 | 500 { error:"error msg"  }


---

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