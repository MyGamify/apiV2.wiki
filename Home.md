# API Http principe général
* [API Gift](https://github.com/MyGamify/api/wiki/API-Gift) 
* [API Played](https://github.com/MyGamify/api/wiki/API-Played)
* [API Stats](https://github.com/MyGamify/api/wiki/API-Stats)

## Informations sur l'authentification

L'authentification sera effectuée par une clef dynamique transmise dans header HTTP via cURL.
la clef devra être composée d'un token unique et d'une partie qui évolue chaque jour.
Ne connaissant pas les langages utilisés par highCo voici un exemple php (d'autre exemples pourront être fournis sur demande)
Exemples possibles en php:

````php
<?php
$token = sha1( "{clef fournis par gamify}" . md5( date('Y-m-d') ) );
?>
````

## Informations sur l'intégrité des données

L'ensemble des données devront être fournies au format JSON validé par [json lint](https://jsonlint.com/).
Les champs "vide" devront être tout de même transmis avec la valeur `null`.

## Informations sur les messages d'erreur et de succès

Les message d'erreurs seront transmis au format JSON, transmis de la manière suivante:

**tout est ok:**
````json
{
	"succes": "Les donnés {API Name} ont bien été importées dans gamify",
	"error_code": "0"
}
````

**Erreur inconue:**
````json
{
	"error": "Erreur inconue",
	"error_code": "1"
}
````

**Erreur authentification:**
````json
{
	"error": "La clef d'authentification est invalide",
	"error_code": "2"
}
````

**Erreur id game:**
````json
{
	"error": "Le jeux {id_api_game} n'existe pas",
	"error_code": "3"
}
````

**Erreur formatage json:**
````json
{
	"error": "Les données sont corrompues",
	"error_code": "4"
}
````

**Erreur données dupliquées:**
````json
{
	"error": "Les données ont déjà été transmises à gamify",
	"error_code": "5",
	"error_detail": "liste des ids dupliquées séparées par des ';'"
}
````

**Erreur données mal formatées:**
````json
{
	"error": "Les données transmises sont invalides",
	"error_code": "6",
	"error_detail": "liste des ids invalides séparées par des ';'"
}
````


**Erreur méthode pas encore implémentée:**
````json
{
	"error": "Not implemented yet.",
	"error_code": "7",
}
````