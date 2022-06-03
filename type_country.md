# Type : Service
Represents a contry 

## Fields
| Name |          Description         | Type |
|------|------------------------------|------|
| name | Country name | string |
| shortname | The country shortname in ISO 3166 Alpha-2 format | string |
| domainSuffix | Internet domain suffix for the country. ex: .fr .com .net . But whithout the first dot  | string |
 | serviceCount | Calculated property. Give the number of services available in this country | number | 

## Exemple
An exemple with France 
````json
{
	"name": "France",
	"shortname": "FR",
	"domainSuffix": "fr",
	"serviceCount": 238
}
````