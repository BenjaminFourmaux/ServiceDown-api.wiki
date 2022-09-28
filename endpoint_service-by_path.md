# Service/by_path
Get service by his path

## Methods
![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.net/service/by_path
````

## Parameters
List of url parameters available on this endpoint

| Name | Description | Type |
|------|-------------|------|
| `country` | Id of country | number |
| `path` | Path uri of the service | string (url) |

## Response
Return a [Service](type_service)
```json
{
   "id": 146,
   "name": "Orange",
   "cname": "ORANGE",
   "description": null,
   "path": "/statut/orange-france",
   "website": null,
   "twitterUsername": null,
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
```

## Errors
- [`5 - url_parameter_missing`](type_error#list-of-errors)
- [`101 - country_not_found`](type_error#list-of-errors)
- [`102 - country_not_available`](type_error#list-of-errors)
- [`201 - service_not_found`](type_error#list-of-errors)
