## POST:

Permets de soumetre les données statistiques d'un jeu.
Cette API devras etres appelée à chaque fois qu'un nouvelle tranche de statistiqes ceras disponible de votre coté.
L'API ceras consultable via l'url suivante :

> https://{URL Api Gamify}/stats/{id_api_game}/

Donés attendu au format json:

````json
{
	"0":{
		"id": "identifiant unique de la donnée",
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
		"id": "identifiant unique de la donné",
		"origine": "origine de la donnée",
		"number_call": "nombre d'appels",
		"number_unfactured_call": "temps cumulé des appels non facturé en ms",
		"number_sms": "nombre de sms",
		"calling_duration": "temps cumulé des appels en ms",
		"calling_average": "temps moyens des appels en ms",
		"start_at": "date time indiquand le début de la tranche donnée, au format: (0000-00-00 00:00:00)",
		"end_at": "date time indiquand la fin de la tranche donnée, au format: (0000-00-00 00:00:00)",
	},
	"2":{
		"id": "identifiant unique de la donné",
		"origine": "origine de la donnée",
		"number_call": "nombre d'appels",
		"number_unfactured_call": "temps cumulé des appels non facturé en ms",
		"number_sms": "nombre de sms",
		"calling_duration": "temps cumulé des appels en ms",
		"calling_average": "temps moyens des appels en ms",
		"start_at": "date time indiquand le début de la tranche donnée, au format: (0000-00-00 00:00:00)",
		"end_at": "date time indiquand la fin de la tranche donnée, au format: (0000-00-00 00:00:00)",
	},
	[ ... ]
}
````