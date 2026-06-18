# SWAPI API reference

This reference provides detailed documentation for all SWAPI endpoints, request parameters, and response formats.

**Base URL**: `https://swapi.py4e.com/api/`

> **Scope note**: This reference covers the **People** and **Films** resources as a portfolio sample. SWAPI also provides `/planets/`, `/species/`, `/vehicles/`, and `/starships/` — all follow the same URL patterns and response structures documented here.

---

## Resource: People

Use the People resource to retrieve metadata about Star Wars characters, including physical attributes, related resources, and timestamps.

### Quick reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/people/` | GET | List all people (paginated) |
| `/api/people/{id}/` | GET | Get a specific person by ID |
| `/api/people/?search={query}` | GET | Search people by name |

**Example use case**: Get information about Luke Skywalker, including his height, homeworld, and the films he appears in.

---

### Endpoints

You can access the People resource using these endpoints:

- **List all people**: `GET /api/people/`  
  Returns a paginated list of all people.  
  Example: `https://swapi.py4e.com/api/people/`

- **Get a specific person**: `GET /api/people/{id}/`  
  Returns a single person by their numeric ID.  
  Example: `https://swapi.py4e.com/api/people/1/`

### HTTP method

Use the `GET` method for all People endpoints.

### Request URL format

To get a specific person, use this URL format:
```
/api/people/{id}/
```

Replace `{id}` with the person's numeric ID. For example, to get Luke Skywalker (ID 1):
```
https://swapi.py4e.com/api/people/1/
```

---

### Path parameters

| Parameter | Required | Data Type | Allowed values | Description |
|---|---|---|---|---|
| `id` | Yes | integer | Positive integer | The unique numeric identifier for the person. |

> **Note**: Replace `{id}` in the URL with an actual person ID, such as `1` for Luke Skywalker.

---

### Response parameters

The response contains these fields:

| Parameter | Data Type | Description |
|---|---|---|
| `name` | string | The character's full name. |
| `height` | string | Height in centimeters. Stored as a string for consistency with the API. |
| `mass` | string | Mass in kilograms. Stored as a string for consistency with the API. |
| `hair_color` | string | Hair color (for example, blond, brown, or none). |
| `skin_color` | string | Skin color (for example, fair, light, or green). |
| `eye_color` | string | Eye color (for example, blue or brown). |
| `birth_year` | string | Birth year using the Battle of Yavin (BBY/ABY) notation. |
| `gender` | string | Gender identifier (for example, male, female, or n/a). |
| `homeworld` | string (URL) | URL to the character's home planet resource. |
| `films` | array of strings (URLs) | URLs to film resources where this character appears. |
| `species` | array of strings (URLs) | URLs to species resources for this character. |
| `vehicles` | array of strings (URLs) | URLs to vehicle resources this character has piloted. |
| `starships` | array of strings (URLs) | URLs to starship resources this character has piloted. |
| `created` | string (ISO 8601) | Timestamp when this resource was created in the database. |
| `edited` | string (ISO 8601) | Timestamp when this resource was last updated. |
| `url` | string (URL) | The canonical URL for this person resource. |

> **Note**: Height and mass are returned as **strings** rather than numbers. This maintains consistency with the original SWAPI design. Parse them as needed in your application.

---

### Example request

The following examples show how to retrieve Luke Skywalker's information (person ID 1).

**Using curl:**
```bash
# Send a GET request to retrieve person ID 1
curl https://swapi.py4e.com/api/people/1/
```

---

**Using Python:**

```python
import requests

# Send a GET request to the People endpoint
response = requests.get('https://swapi.py4e.com/api/people/1/')

# Check if the request was successful
if response.status_code == 200:
    # Parse the JSON response
    person = response.json()
    
    # Display the character's information
    print(f"Name: {person['name']}")
    print(f"Height: {person['height']} cm")
    print(f"Homeworld: {person['homeworld']}")
else:
    # Handle errors
    print(f"Error: {response.status_code}")
```

---

**Using JavaScript (fetch):**

```javascript
// Send a GET request to retrieve person ID 1
fetch('https://swapi.py4e.com/api/people/1/')
  .then(response => {
    // Check if the response is successful
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    // Parse the JSON response
    return response.json();
  })
  .then(person => {
    // Display the character's information
    console.log(`Name: ${person.name}`);
    console.log(`Height: ${person.height} cm`);
    console.log(`Homeworld: ${person.homeworld}`);
  })
  .catch(error => {
    // Handle errors
    console.error('Error:', error);
  });
```

---

### Example response (`200 OK`)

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

---

### Error responses

If your request fails, you receive one of these error responses:

**404 Not Found**: The person ID doesn't exist or the URL is incorrect.

```json
{
  "detail": "Not found"
}
```

> **Tip**: Use the search endpoint first to verify IDs exist before making specific requests.

**429 Too Many Requests**: You've exceeded the rate limit of 10,000 requests per day.

```json
{
  "detail": "Request was throttled. Expected available in 86400 seconds."
}
```

> **Warning**: When you receive a 429 error, implement exponential backoff. Don't retry immediately or you'll extend your lockout period.

---

### List all people

To retrieve a paginated list of all people, send a GET request to the `/api/people/` endpoint:

```bash
# Get the first page of people (default: 10 results)
curl https://swapi.py4e.com/api/people/
```

**Response (200 OK):**
```json
{
  "count": 82,
  "next": "https://swapi.py4e.com/api/people/?page=2",
  "previous": null,
  "results": [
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
    // ... more people
  ]
}
```

---

### Search for people

To search for people by name, add the `?search=` parameter:

```bash
# Search for people with "r2" in their name
curl "https://swapi.py4e.com/api/people/?search=r2"
```

**Response (200 OK):**
```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "name": "R2-D2",
      "height": "96",
      "mass": "32",
      "hair_color": "n/a",
      "skin_color": "white, blue",
      "eye_color": "red",
      "birth_year": "33BBY",
      "gender": "n/a",
      "homeworld": "https://swapi.py4e.com/api/planets/8/",
      "films": [
        "https://swapi.py4e.com/api/films/2/",
        "https://swapi.py4e.com/api/films/5/",
        "https://swapi.py4e.com/api/films/4/",
        "https://swapi.py4e.com/api/films/6/",
        "https://swapi.py4e.com/api/films/3/",
        "https://swapi.py4e.com/api/films/1/",
        "https://swapi.py4e.com/api/films/7/"
      ],
      "species": [
        "https://swapi.py4e.com/api/species/2/"
      ],
      "vehicles": [],
      "starships": [],
      "created": "2014-12-10T15:11:50.376000Z",
      "edited": "2014-12-20T21:17:50.311000Z",
      "url": "https://swapi.py4e.com/api/people/3/"
    }
  ]
}
```

---

## Resource: Films

Use the Films resource to retrieve information about Star Wars films, including titles, episode numbers, release dates, and related characters, planets, and vehicles.

### Quick reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/films/` | GET | List all films (not paginated - only 7 films) |
| `/api/films/{id}/` | GET | Get a specific film by ID |

**Example use case**: Get the complete cast list for "A New Hope" by retrieving the film and following character URLs.

---

### Endpoints

You can access the Films resource using these endpoints:

- **List all films**: `GET /api/films/`  
  Returns a complete list of all films (not paginated because there are only 7 films).  
  Example: `https://swapi.py4e.com/api/films/`

- **Get a specific film**: `GET /api/films/{id}/`  
  Returns a single film by its numeric ID.  
  Example: `https://swapi.py4e.com/api/films/1/`

### HTTP method

Use the `GET` method for all Films endpoints.

### Request URL format

To get a specific film, use this URL format:
```
/api/films/{id}/
```

Replace `{id}` with the film's numeric ID. For example, to get "A New Hope" (ID 1):
```
https://swapi.py4e.com/api/films/1/
```

> **Important**: Film IDs **don't match** episode numbers. Episode I (The Phantom Menace) is ID 4, while Episode IV (A New Hope) is ID 1. Use the `episode_id` field to get the actual episode number.

---

### Path parameters

| Parameter | Required | Data Type | Allowed values | Description |
|---|---|---|---|---|
| `id` | Yes | integer | 1-7 | The unique numeric identifier for the film. |

> **Note**: Replace `{id}` in the URL with an actual film ID between 1 and 7.

---

### Response parameters

The response contains these fields:

| Parameter | Data Type | Description |
|---|---|---|
| `title` | string | The film's title. |
| `episode_id` | integer | The episode number in the Star Wars saga (for example, 4 for Episode IV). |
| `opening_crawl` | string | The complete opening text crawl that appears at the beginning of the film. |
| `director` | string | The film's director. |
| `producer` | string | The film's producer or producers. |
| `release_date` | string (date) | The theatrical release date in ISO 8601 format (YYYY-MM-DD). |
| `characters` | array of strings (URLs) | URLs to people resources for characters in this film. |
| `planets` | array of strings (URLs) | URLs to planet resources featured in this film. |
| `starships` | array of strings (URLs) | URLs to starship resources appearing in this film. |
| `vehicles` | array of strings (URLs) | URLs to vehicle resources appearing in this film. |
| `species` | array of strings (URLs) | URLs to species resources appearing in this film. |
| `created` | string (ISO 8601) | Timestamp when this resource was created in the database. |
| `edited` | string (ISO 8601) | Timestamp when this resource was last updated. |
| `url` | string (URL) | The canonical URL for this film resource. |

---

### Example request

The following examples show how to retrieve information about "A New Hope" (film ID 1).

**Using curl:**
```bash
# Send a GET request to retrieve film ID 1
curl https://swapi.py4e.com/api/films/1/
```

---

**Using Python:**

```python
import requests

# Send a GET request to the Films endpoint
response = requests.get('https://swapi.py4e.com/api/films/1/')

# Check if the request was successful
if response.status_code == 200:
    # Parse the JSON response
    film = response.json()
    
    # Display the film's information
    print(f"Title: {film['title']}")
    print(f"Episode: {film['episode_id']}")
    print(f"Director: {film['director']}")
    print(f"Release Date: {film['release_date']}")
else:
    # Handle errors
    print(f"Error: {response.status_code}")
```

---

**Using JavaScript (fetch):**

```javascript
// Send a GET request to retrieve film ID 1
fetch('https://swapi.py4e.com/api/films/1/')
  .then(response => {
    // Check if the response is successful
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    // Parse the JSON response
    return response.json();
  })
  .then(film => {
    // Display the film's information
    console.log(`Title: ${film.title}`);
    console.log(`Episode: ${film.episode_id}`);
    console.log(`Director: ${film.director}`);
    console.log(`Release Date: ${film.release_date}`);
  })
  .catch(error => {
    // Handle errors
    console.error('Error:', error);
  });
```

---

### Example response (`200 OK`)

```json
{
  "title": "A New Hope",
  "episode_id": 4,
  "opening_crawl": "It is a period of civil war.\r\nRebel spaceships, striking\r\nfrom a hidden base, have won\r\ntheir first victory against\r\nthe evil Galactic Empire.\r\n\r\nDuring the battle, Rebel\r\nspies managed to steal secret\r\nplans to the Empire's\r\nultimate weapon, the DEATH\r\nSTAR, an armored space\r\nstation with enough power\r\nto destroy an entire planet.\r\n\r\nPursued by the Empire's\r\nsinister agents, Princess\r\nLeia races home aboard her\r\nstarship, custodian of the\r\nstolen plans that can save her\r\npeople and restore\r\nfreedom to the galaxy....",
  "director": "George Lucas",
  "producer": "Gary Kurtz, Rick McCallum",
  "release_date": "1977-05-25",
  "characters": [
    "https://swapi.py4e.com/api/people/1/",
    "https://swapi.py4e.com/api/people/2/",
    "https://swapi.py4e.com/api/people/3/",
    "https://swapi.py4e.com/api/people/4/",
    "https://swapi.py4e.com/api/people/5/",
    "https://swapi.py4e.com/api/people/6/",
    "https://swapi.py4e.com/api/people/7/",
    "https://swapi.py4e.com/api/people/8/",
    "https://swapi.py4e.com/api/people/9/",
    "https://swapi.py4e.com/api/people/10/",
    "https://swapi.py4e.com/api/people/12/",
    "https://swapi.py4e.com/api/people/13/",
    "https://swapi.py4e.com/api/people/14/",
    "https://swapi.py4e.com/api/people/15/",
    "https://swapi.py4e.com/api/people/16/",
    "https://swapi.py4e.com/api/people/18/",
    "https://swapi.py4e.com/api/people/19/",
    "https://swapi.py4e.com/api/people/81/"
  ],
  "planets": [
    "https://swapi.py4e.com/api/planets/2/",
    "https://swapi.py4e.com/api/planets/3/",
    "https://swapi.py4e.com/api/planets/1/"
  ],
  "starships": [
    "https://swapi.py4e.com/api/starships/2/",
    "https://swapi.py4e.com/api/starships/3/",
    "https://swapi.py4e.com/api/starships/5/",
    "https://swapi.py4e.com/api/starships/9/",
    "https://swapi.py4e.com/api/starships/10/",
    "https://swapi.py4e.com/api/starships/11/",
    "https://swapi.py4e.com/api/starships/12/",
    "https://swapi.py4e.com/api/starships/13/"
  ],
  "vehicles": [
    "https://swapi.py4e.com/api/vehicles/4/",
    "https://swapi.py4e.com/api/vehicles/6/",
    "https://swapi.py4e.com/api/vehicles/7/",
    "https://swapi.py4e.com/api/vehicles/8/"
  ],
  "species": [
    "https://swapi.py4e.com/api/species/5/",
    "https://swapi.py4e.com/api/species/3/",
    "https://swapi.py4e.com/api/species/2/",
    "https://swapi.py4e.com/api/species/1/",
    "https://swapi.py4e.com/api/species/4/"
  ],
  "created": "2014-12-10T14:23:31.880000Z",
  "edited": "2015-04-11T09:46:52.774897Z",
  "url": "https://swapi.py4e.com/api/films/1/"
}
```

---

### Error responses

If your request fails, you receive one of these error responses:

**404 Not Found**: The film ID doesn't exist or the URL is incorrect.
```json
{
  "detail": "Not found"
}
```

**429 Too Many Requests**: You've exceeded the rate limit of 10,000 requests per day.

```json
{
  "detail": "Request was throttled. Expected available in 86400 seconds."
}
```

> **Warning**: When you receive a 429 error, implement exponential backoff. Don't retry immediately or you'll extend your lockout period.

---

### Search films

The `?search=` parameter is not supported for Films. To find a specific film, use the list endpoint and filter by `title` or `episode_id` in your code, or request a film directly by its numeric ID.

> **Note**: This differs from the People resource, which does support `?search=`. Use `/api/films/{id}/` directly if you know the film ID.

---

*End of documentation.*
