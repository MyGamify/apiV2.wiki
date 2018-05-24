## POST:

Permet de soumettre l'ensemble des lots d'un jeux, elle devra être appelée une fois par jeu, avant le début de l'opération.
Des calls complémentaires manuels doivent être envisageables en cas d'ajout de lots en cours d'opération.
L'API sera consultable via l'url suivante :

> https://{URL Api Gamify}/gift/{id_api_game}

Données attendues au format json:

````json
{
	"0":{
		"id": "identifiant unique du lot",
                "id_type": "identifiant du type de lot",
		"origine": "origine gift",
		"name": "nom du lot",
		"ig": "date time instant gagnant au format: (0000-00-00 00:00:00)"
	},
	"1":{
		"id": "identifiant unique du lot",
                "id_type": "identifiant du type de lot",
		"origine": "origine gift",
		"name": "nom du lot",
		"ig": "date time instant gagnant au format: (0000-00-00 00:00:00)"
	},
	"2":{
		"id": "identifiant unique du lot",
                "id_type": "identifiant du type de lot",
		"origine": "origine gift",
		"name": "nom du lot",
		"ig": "date time instant gagnant au format: (0000-00-00 00:00:00)"
	},
	[ ... ]
}
````
