# Report/create
list of all services

## Methods
 ![](https://img.shields.io/badge/-POST-red)

## Request
````
POST api.service-down.net/report
````

## Parameters
List of body parameters available on this endpoint

| Name | Description | Type |
|------|-------------|------|
| `service` | Service ID | number |
| `country` | Country ID | number |

## Response
Return a [Report](type_report) when request successful
```json
{
   "id": 77,
   "service": 146,
   "country": 74,
   "submittedAt": "2022-09-08T15:10:11.724117"
}
```

## Errors
- [`3 - serializer_no_field`](type_error#list-of-errors)
- [`101 - country_not_found`](type_error#list-of-errors)
- [`102 - country_not_available`](type_error#list-of-errors)
- [`201 - service_not_found`](type_error#list-of-errors)
-  [`202 - service_not_in_country`](type_error#list-of-errors)
