# Country/id
list of all services

## Methods
![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.com/country/:country-id
````

## Parameters
| Parameter name | Description | Type |
|----------------|-------------|------|


## Response
Return a [Service](type_service)
```` json
{
	"name": "Orange",
	"cname": "ORANGE",
	"description": "Internet provider",
	"path": "/statut/orange",
	"website": "www.orange.fr",
	"twitterUsername": "Orange_France",
	"countries": [
		{
			"name": "France",
			"shortname": "FR",
			"domainSuffix": "fr"
		},
		{
			"name": "Belgique",
			"shortname": "BE",
			"domainSuffix": "be"
		}
	]
}

````

## Errors
- [`101 - country_not_found`](type_error.md#)
- [`102 - country_not_available`](type_error.md#list-of-errors)
## Exemple


