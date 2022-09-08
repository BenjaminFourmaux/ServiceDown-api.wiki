# Service/stats
Get stats of a service with country
Can be stats 1 Hour or stats 24 Hours

## Methods
![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.com/service/:sevice_id/country/:country_id/stats_1h
or
GET api.service-down.com/service/:sevice_id/country/:country_id/stats_24h
````

## Parameters
nothing

## Response
Return a [Stats](type_stats)
```json
{
   "id": 234,
   "service": 146,
   "country": 74,
   "intervals": [
	   	2,
		4,
		6,
		8,
		10,
		12,
		14,
		16,
		18,
		20,
		22,
		24,
   ],
   "totalReport": 156
}
```

## Errors
- [`101 - country_not_found`](type_error#list-of-errors)
- [`102 - country_not_available`](type_error#list-of-errors)
- [`202 - service_not_in_country`](type_error#list-of-errors)



