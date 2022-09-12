# Search/service
Find services by name

## Methods
 ![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.com/search/service
````

## Parameters
List of url parameters available on this endpoint

| Name | Description | Type |
|------|-------------|------|
| `q` | Query parameter | string (url encoded) |


## Response
Return a list of [Service](type_service) corresponding at research query
````
GET https://api.service-down.com/search/service?q=oran
````

```json
[
	{
		"id": 146,
		"name": "Orange",
		"cname": "ORANGE",
		"description": "French Internet provider",
		"path": "/status/orange-france",
		"webiste": "www.orange.fr",
		"twitterUsername": "orange",
		"countries": [
			{
				"id": 74,
				"name": "France",
				"shortname": "FR",
				"domainSuffix": "fr",
				"isAvailable": true
			}
		]
	},
	{
		"id": 147,
		"name": "Orange Bank",
		"cname": "ORANGEBANK",
		"description": null,
		"path": "/status/orange-bank",
		"webiste": null,
		"twitterUsername": "OrangeBankFR",
		"countries": [
			{
				"id": 74,
				"name": "France",
				"shortname": "FR",
				"domainSuffix": "fr",
				"isAvailable": true
			}
		]
	}
]
```

## Errors
- [`401 - missing_query_parameter`](type_error#list-of-errors)
