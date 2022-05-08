# Type : Service
Represents a service

## Fields
| Name |           Descrition         | Type |
|:----:|:----------------------------:|:----:|
| name | Name of the service | string |
| cname | Canomic name of the service. ex: name = Orange France, cname = ORANGEFR | string |
| description | Short description about the service | string (text) |
| path | Url path to access this service | string (url) |
| countries | List of all countries where the service is available  | list<[Country]()> |

## Exemple