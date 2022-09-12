r# Service/:id
list of all services

## Methods
![](https://img.shields.io/badge/-GET-green)

## Request
````
GET api.service-down.com/service/:sevice_id
````

## Parameters
List of url parameters available on this endpoint

| Name | Description | Type |
|------|-------------|------|
| `fields` (optionnal) | List of field name you need | String List ( separated with ',' ) |

## Response
Return a [Country](type_country)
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
- [`3 - serializer_no_field`](type_error#list-of-errors)
- [`201 - service_not_found`](type_error#list-of-errors)
