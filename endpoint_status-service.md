# Status/service
Get current status of a service from a country

## Methods
![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.net/status/service/:service_id/country/:country_id
````

## Response
Return current [Status](type_status) and [Stats 24h](type_stats) with the service Orange
```json
{
	"currentStatus": {
		"id": 1,
		"label": "ok"
	},
	"stats24h": {
		"id": 22,
		"service": 146,
		"country": 74,
		"intervals": [
			1,
			4,
			3,
			4,
			7,
			20,
			14,
			8,
			1,
			0,
			0,
			0,
			2,
			4,
			4,
			9,
			12,
			10,
			6,
			2,
			0,
			1,
			5,
			0,
		],
		"totalReport": 123
	}
}
```

## Errors
- [`101 - country_not_found`](type_error#list-of-errors)
- [`102 - country_not_available`](type_error#list-of-errors)
- [`201 - service_not_found`](type_error#list-of-errors)
- [`202 - service_not_in_country`](type_error#list-of-errors)
