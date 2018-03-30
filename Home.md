# API Http principe général
* [API Gift](https://github.com/MyGamify/api/wiki/API-Gift) 
* [API Played](https://github.com/MyGamify/api/wiki/API-Played)
* [API Stats](https://github.com/MyGamify/api/wiki/API-Stats)

## Informations sur l'authentification

L'authentification sera effectuée par une clef dynamique transmise dans header HTTP via cURL.
la clef devra être compsée d'un token unique et d'une partie qui évolue chaque jour.
Ne connaissant pas les languages utilisés par highCo voici un éxemple php (d'autre exemple pouron etres fournis sur demande)
Exemple possibles en php:

````php
<?php
$token = sha1( "{clef fournis par gamify}" . md5( date('Y-m-d') ) );
?>
````

## Informations sur l'intégrité des données

L'ensemble des données devront être fournies au format JSON validé par [json lint](https://jsonlint.com/).
Les champs "vide" devront être tout de même transmises avec la valeur `null`.

## Informations sur les message d'erreur et de succes

Les message d'erreurs seron transmis au format JSON, transmis de la maniere suivante:

**tout est ok:**
````json
{
	"succes": "Les donnés {API Name} ont biens était importé dans gamify",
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

**Erreur authentication:**
````json
{
	"error": "La clef d'autentification est incalide",
	"error_code": "2"
}
````

**Erreur id game:**
````json
{
	"error": "Le jeux {id_api_game} n'éxiste pas",
	"error_code": "3"
}
````

**Erreur formatage json:**
````json
{
	"error": "Les donnés son corompue",
	"error_code": "4"
}
````

**Erreur donés dupliqué:**
````json
{
	"error": "Les donnés ont déjà était transmise à gamify",
	"error_code": "5",
	"error_detail": "liste des ids dupliqué séparé par des ';'"
}
````

**Erreur donés mal formaté:**
````json
{
	"error": "Les donnés transmise sont invalide",
	"error_code": "6",
	"error_detail": "liste des ids invalide séparé par des ';'"
}
````


**Erreur methode pas encore implémenté:**
````json
{
	"error": "Not implemented yet.",
	"error_code": "7",
}
````