# Status/service
Get current status of a service from a country

## Methods
![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.com/status/service/:service_id/country/:country_id
````

## Response
Return [Status](type_status)
```json
{
	"id": 1,
	"label": "ok"
}
```

## Errors
- [`101 - country_not_found`](type_error#list-of-errors)
- [`102 - country_not_available`](type_error#list-of-errors)
- [`201 - service_not_found`](type_error#list-of-errors)
- [`202 - service_not_in_country`](type_error#list-of-errors)
