## Resource: **People**

The **People** resource returns metadata about a Star Wars character (e.g., *Luke Skywalker*): physical attributes, related resources, and standard metadata (`created`, `edited`, `url`).

## Base URL
https://swapi.py4e.com

## Endpoints
- **`/people/`** — Returns a paginated list of people resources.  
  **Example:** https://swapi.py4e.com/api/people/

- **`/people/{id}/`** — Returns a single person resource by numeric ID.  
  **Example:** https://swapi.py4e.com/api/people/{id}/

## Method
**GET**

### Request URL
`/api/people/{id}/`

**Example:** https://swapi.py4e.com/api/people/1/

## Path Parameters
| Parameter | Required | Data Type | Allowed values | Description |
|---|---|---|---|---|
| `id` | Yes | integer | positive | The numeric identifier of the person resource. |

## Response Parameters
| Parameter | Data Type | Values (if any) | Description |
|---|---|---|---|
| `name` | string | — | Person’s full name. |
| `height` | string | centimeters | Height as a string (per SWAPI). |
| `mass` | string | kilograms | Mass as a string. |
| `hair_color` | string | e.g., blond, brown, none | Hair color. |
| `skin_color` | string | e.g., fair, light, green | Skin color. |
| `eye_color` | string | e.g., blue, brown | Eye color. |
| `birth_year` | string | e.g., 19BBY | Birth year (Before/After Battle of Yavin). |
| `gender` | string | e.g., male, female, n/a | Gender. |
| `homeworld` | URL | — | Link to the planet resource. |
| `films` | array of URL | — | Links to film resources featuring the person. |
| `species` | array of URL | — | Links to species resources. |
| `vehicles` | array of URL | — | Links to vehicle resources the person has piloted. |
| `starships` | array of URL | — | Links to starship resources the person has piloted. |
| `created` | string (ISO datetime) | — | When this resource was created. |
| `edited` | string (ISO datetime) | — | When this resource was last edited. |
| `url` | string (URL) | — | URL for this person resource. |

## Example Request (no body)
```
GET https://swapi.py4e.com/api/people/1/
```

> Note: `GET` has no sample request body.

## Example Response (200 OK)
```json
{
  "name": "Luke Skywalker",
  "height": "172",
  "mass": "77",
  "hair_color": "blond",
  "skin_color": "fair",
  "eye_color": "blue",
  "birth_year": "19BBY",
  "gender": "male",
  "homeworld": "https://swapi.py4e.com/api/planets/1/",
  "films": [
    "https://swapi.py4e.com/api/films/2/",
    "https://swapi.py4e.com/api/films/6/",
    "https://swapi.py4e.com/api/films/3/",
    "https://swapi.py4e.com/api/films/1/",
    "https://swapi.py4e.com/api/films/7/"
  ],
  "species": [
    "https://swapi.py4e.com/api/species/1/"
  ],
  "vehicles": [
    "https://swapi.py4e.com/api/vehicles/14/",
    "https://swapi.py4e.com/api/vehicles/30/"
  ],
  "starships": [
    "https://swapi.py4e.com/api/starships/12/",
    "https://swapi.py4e.com/api/starships/22/"
  ],
  "created": "2014-12-09T13:50:51.644000Z",
  "edited": "2014-12-20T21:17:56.891000Z",
  "url": "https://swapi.py4e.com/api/people/1/"
}
```
