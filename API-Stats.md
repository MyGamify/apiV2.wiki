## POST:

Permet de soumettre les données statistiques d'un jeu.
Cette API devra être appelée à chaque fois qu'une nouvelle tranche de statistiques sera disponible de votre coté.
L'API sera consultable via l'url suivante :

> https://{URL Api Gamify}/stats/{id_api_game}/

Données attendues au format json:

````json
{
	"0":{
		"key": "identifiant unique de la donnée",
		"origine": "origine de la donnée",
		"number_call": "nombre d'appels",
		"number_unfactured_call": "temps cumulé des appels non facturés en ms",
		"number_sms": "nombre de sms",
		"calling_duration": "temps cumulé des appels en ms",
		"calling_average": "temps moyens des appels en ms",
		"start_at": "date time indiquant le début de la tranche donnée, au format: (0000-00-00 00:00:00)",
		"end_at": "date time indiquant la fin de la tranche donnée, au format: (0000-00-00 00:00:00)",
	},
	"1":{
		"key": "identifiant unique de la donnée",
		"origine": "origine de la donnée",
		"number_call": "nombre d'appels",
		"number_unfactured_call": "temps cumulé des appels non facturé en ms",
		"number_sms": "nombre de sms",
		"calling_duration": "temps cumulé des appels en ms",
		"calling_average": "temps moyens des appels en ms",
		"start_at": "date time indiquant le début de la tranche donnée, au format: (0000-00-00 00:00:00)",
		"end_at": "date time indiquant la fin de la tranche donnée, au format: (0000-00-00 00:00:00)",
	},
	"2":{
		"key": "identifiant unique de la donnée",
		"origine": "origine de la donnée",
		"number_call": "nombre d'appels",
		"number_unfactured_call": "temps cumulé des appels non facturé en ms",
		"number_sms": "nombre de sms",
		"calling_duration": "temps cumulé des appels en ms",
		"calling_average": "temps moyens des appels en ms",
		"start_at": "date time indiquant le début de la tranche donnée, au format: (0000-00-00 00:00:00)",
		"end_at": "date time indiquand la fin de la tranche donnée, au format: (0000-00-00 00:00:00)",
	},
	[ ... ]
}
````