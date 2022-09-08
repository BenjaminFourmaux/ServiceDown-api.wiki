# Report/create
list of all services

## Methods
 ![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.com/report/:service_id/:country_id
````

## Parameters
List of parameters available on this endpoint

| Name | Description | Type |
|------|-------------|------|
| `:service_id` | Service ID | number |
| `:country_id` | Country ID | number |

## Response
Return a list of  [Report](type_report) when request successful
```json
[
	{
		"id": 1,
		"service": 146,
		"country": 74,
		"submittedAt": "2022-08-10T18:41:39.659931"
	},
	{
		"id": 2,
		"service": 146,
		"country": 74,
		"submittedAt":"2022-09-05T18:20:10"
	},
	{
		"id": 3,
		"service": 146,
		"country": 74,
		"submittedAt":  "2022-09-05T18:27:47"
	}
]
```

## Errors
- [`101 - country_not_found`](type_error#list-of-errors)
- [`102 - country_not_available`](type_error#list-of-errors)
- [`201 - service_not_found`](type_error#list-of-errors)
- [`202 - service_not_in_country`](type_error#list-of-errors)
