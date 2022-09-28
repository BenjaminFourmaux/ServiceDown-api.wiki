# Status/types
Retrieve all stats type

## Methods
![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.net/status/types
````

## Response
Return a list of  [Status](type_status)
```json
[
	{
		"id": 1,
		"label": "ok"
	},
	{
		"id": 2,
		"label": "warning"
	},
	{
		"id": 3,
		"label": "error"
	}
]
```




