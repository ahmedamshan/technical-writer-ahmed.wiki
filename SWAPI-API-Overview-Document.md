# SWAPI API overview

SWAPI gives developers, students, and hobbyists immediate access to structured
Star Wars universe data—no sign-up, no authentication, and no cost. Whether
you're learning REST API concepts, building a Star Wars-themed app, or
prototyping a new project, SWAPI removes the setup barrier so you can start
working with real data right away.

SWAPI is a public, read-only REST API that returns data in JSON format.
Resources include people, films, planets, species, vehicles, and starships.

## Quick facts

| Feature | Details |
| --- | --- |
| **Base URL** | `https://swapi.py4e.com/api/` |
| **Authentication** | None required |
| **Rate limit** | 10,000 requests/day per IP |
| **Response format** | JSON |
| **HTTP method** | GET only (read-only) |
| **Available resources** | People, Films, Planets, Species, Vehicles, Starships |

---

## Before you begin

### Who this API is for

SWAPI is designed for:

- **Developers and students** exploring REST API concepts and HTTP fundamentals.
- **Hobbyists and app builders** creating Star Wars-themed applications.
- **Educators and workshop leads** who need a free, reliable API for teaching
  and demonstrations.

If you're evaluating SWAPI for a production project, note that it is a
community-maintained API with no SLA. For personal projects, learning, and
prototyping, it works well.

### Prerequisites

Before you start using SWAPI, make sure you have the following:

- An internet connection.
- An HTTP client such as [curl](https://curl.se/docs/),
  [HTTPie](https://httpie.io/docs), or
  [Postman](https://www.postman.com/downloads/).
  New to curl? Use Postman as a GUI alternative.
- A programming environment if you want to run the code examples
  (Python 3.7+ or Node.js 14+).

> **Tip:** If you're new to APIs, start with curl in your terminal or use
> Postman to explore SWAPI interactively before writing code.

---

## Getting started

To use SWAPI, follow these steps:

1. **Choose a resource**, such as `people`, `films`, or `planets`.
2. **Build a URL** using the pattern `/api/{resource}/{id}/`.
3. **Send a GET request** to retrieve the data.
4. **Parse the JSON response** in your application.

**Verify connectivity:** Before you proceed, confirm you can reach the API:

```shell
curl https://swapi.py4e.com/api/
```

You should receive a `200 OK` response with a JSON object listing all available
resource URLs. If you get an error, check your internet connection or paste the
URL into your browser.

> **Important:** In this documentation, curly braces `{like_this}` are
> placeholders. Replace them with actual values. For example, replace `{id}`
> with `1` to get `/api/people/1/`.

### Quick example

To retrieve data about Tatooine (planet ID 1), send a GET request:

```shell
curl https://swapi.py4e.com/api/planets/1/
```

**Response:** `200 OK` with `Content-Type: application/json`

> **Tip:** Try this in your browser. Paste
> `https://swapi.py4e.com/api/planets/1/` into the address bar to see the
> JSON response directly.

---

## Key concepts

### Resources

SWAPI provides six main resources:

| Resource | Description | Example |
| --- | --- | --- |
| **People** | Star Wars characters | Luke Skywalker, Darth Vader |
| **Films** | Star Wars films | A New Hope, The Empire Strikes Back |
| **Planets** | Planets in the Star Wars universe | Tatooine, Alderaan |
| **Species** | Character species | Human, Wookiee, Droid |
| **Vehicles** | Ground and atmospheric vehicles | AT-AT, Speeder Bike |
| **Starships** | Spacecraft | X-wing, Millennium Falcon |

All resources follow the same URL patterns and response structures.

### How SWAPI works

When you send a GET request to SWAPI, the API returns a JSON response for the
resource you requested. Related resources are linked by URL, so you can follow
those links with additional requests to traverse the data graph. This pattern
is called [HATEOAS](#traversing-related-resources).

```
Your app  →  GET request  →  swapi.py4e.com  →  JSON response  →  Your app
```

No request body or authentication headers are needed.

### Authentication and authorization

You don't need authentication to use SWAPI. The API is completely open and
supports only read operations (GET requests).

### Rate limits

**Limit:** 10,000 requests per day per IP address.

If you exceed this limit, you receive a `429 Too Many Requests` response.

> **Best practice:** Implement exponential backoff and cache responses locally
> to stay within limits. See [Troubleshooting](#troubleshooting) for retry
> logic examples.

### Status codes

SWAPI returns standard HTTP status codes:

| Code | Status | Meaning |
| --- | --- | --- |
| `200` | OK | Your request was successful. |
| `404` | Not Found | The resource doesn't exist or the URL path is incorrect. |
| `429` | Too Many Requests | You've exceeded the rate limit. Wait before retrying. |

> **Caution:** Always check status codes before parsing responses to avoid
> errors in your application.

### Headers

When you make requests to SWAPI:

- **Request `Content-Type`:** Not required for GET requests (no request body).
- **Accept:** Optionally set to `application/json`.
- **Response `Content-Type`:** Always `application/json`.

### Pagination

When you request a list of resources, SWAPI returns paginated results with the
following fields:

- `count`: The total number of resources.
- `next`: The URL to the next page, or `null` if you're on the last page.
- `previous`: The URL to the previous page, or `null` if you're on the first page.
- `results`: An array of resource objects for the current page.

Example paginated response:

```json
{
  "count": 87,
  "next": "https://swapi.py4e.com/api/people/?page=2",
  "previous": null,
  "results": [
    { }
  ]
}
```

### Search

You can search any resource collection using the `?search=` query parameter.
Search is case-insensitive and matches partial strings across multiple fields
such as name, title, and model. Results are paginated.

For example, to search for characters with "skywalker" in their name:

```
https://swapi.py4e.com/api/people/?search=skywalker
```

### Optional query parameters

| Parameter | Purpose | Example |
| --- | --- | --- |
| `?search=` | Case-insensitive partial search | `/api/people/?search=r2` |
| `?page=` | Navigate paginated results | `/api/people/?page=2` |
| `?format=wookiee` | Get data in Wookiee language | `/api/people/1/?format=wookiee` |

> **Note:** To inspect field definitions, access `/api/{resource}/schema`.

---

## Traversing related resources

SWAPI uses URLs to link related resources. To access related data, send
additional GET requests to the linked URLs.

> **Key concept:** SWAPI uses **HATEOAS** (Hypermedia as the Engine of
> Application State). Resources contain URLs to related resources, so you can
> navigate the data graph naturally.

**Example: Get Luke Skywalker's homeworld**

```python
import requests

# Step 1: Retrieve Luke Skywalker's data.
luke = requests.get('https://swapi.py4e.com/api/people/1/').json()
print(f"Name: {luke['name']}")

# Step 2: Extract the homeworld URL from the response.
homeworld_url = luke['homeworld']

# Step 3: Send a GET request to the homeworld URL.
homeworld = requests.get(homeworld_url).json()

# Step 4: Display the homeworld information.
print(f"Homeworld: {homeworld['name']}")
print(f"Climate: {homeworld['climate']}")
```

**Output:**

```
Name: Luke Skywalker
Homeworld: Tatooine
Climate: arid
```

---

## Common use cases

The following examples show practical patterns for working with SWAPI data.

### List all characters from a film

```python
import requests

# Step 1: Get the film data for "A New Hope" (Episode IV, ID 1).
film = requests.get('https://swapi.py4e.com/api/films/1/').json()
print(f"Film: {film['title']}")
print(f"\nCharacters:")

# Step 2: Loop through the first 5 character URLs.
for character_url in film['characters'][:5]:
    character = requests.get(character_url).json()
    print(f"  - {character['name']}")
```

### Search and filter

```python
import requests

# Step 1: Search for characters with "sky" in their name.
response = requests.get('https://swapi.py4e.com/api/people/?search=sky').json()

# Step 2: Display the total count.
print(f"Found {response['count']} characters:")

# Step 3: Display each result.
for person in response['results']:
    print(f"  - {person['name']} (born {person['birth_year']})")
```

### Iterate through paginated results

```python
import requests

# Step 1: Start with the first page.
url = 'https://swapi.py4e.com/api/people/'
page = 1

# Step 2: Fetch pages until there are no more.
while url:
    response = requests.get(url).json()
    print(f"\nPage {page}:")

    for person in response['results']:
        print(f"  - {person['name']}")

    url = response['next']
    page += 1
```

---

## Troubleshooting

> **Tip:** Most issues are avoided by checking status codes, handling errors
> gracefully, and implementing retry logic with exponential backoff.

### 404 errors

**Cause:** Invalid resource ID or incorrect URL path.

**Solution:**

1. Verify the ID exists. For example, there are only 87 people in the database.
2. Check that the URL includes a trailing slash: `/api/people/{id}/`.
3. Use the search endpoint to find valid IDs before making specific requests.

```shell
# Incorrect — missing trailing slash.
curl https://swapi.py4e.com/api/people/1
# Returns: 301 Moved Permanently

# Correct — includes trailing slash.
curl https://swapi.py4e.com/api/people/1/
# Returns: 200 OK
```

### Rate limit exceeded (429 error)

**Cause:** You've exceeded 10,000 requests per day from your IP address.

**Solution:**

1. Implement exponential backoff retry logic.
2. Cache responses locally to reduce API calls.
3. Batch operations where possible.

```python
import requests
import time

def get_with_retry(url, max_retries=3):
    """Send a GET request with automatic retry on rate limit errors."""
    for attempt in range(max_retries):
        response = requests.get(url)

        if response.status_code == 200:
            return response.json()
        elif response.status_code == 429:
            wait_time = 2 ** attempt
            print(f"Rate limited. Waiting {wait_time}s before retry...")
            time.sleep(wait_time)
        else:
            response.raise_for_status()

    raise Exception("Max retries exceeded")

data = get_with_retry('https://swapi.py4e.com/api/people/1/')
print(f"Retrieved: {data['name']}")
```

### Empty search results

**Cause:** No resources match your query.

**Solution:**

1. Search is case-insensitive but requires partial matches—check your spelling.
2. Try broader search terms.
3. Use the list endpoint to browse all available resources.

```shell
# No match.
curl "https://swapi.py4e.com/api/people/?search=batman"

# Valid match.
curl "https://swapi.py4e.com/api/people/?search=vader"
```

### Related resource URLs return errors

**Cause:** The linked resource doesn't exist or the URL is malformed.

**Solution:**

1. Always check HTTP status codes before parsing JSON.
2. Handle 404 errors gracefully.
3. Note that some resources have empty arrays—for example, `vehicles: []` for
   characters who don't pilot vehicles.

```python
import requests

def get_resource_safely(url):
    """Retrieve a resource with error handling."""
    try:
        response = requests.get(url)
        response.raise_for_status()
        return response.json()
    except requests.exceptions.HTTPError as e:
        print(f"HTTP Error: {e}")
        return None
    except requests.exceptions.RequestException as e:
        print(f"Request failed: {e}")
        return None

person = get_resource_safely('https://swapi.py4e.com/api/people/1/')
if person:
    print(f"Name: {person['name']}")
```

---

## Additional resources

### Available resources

| Resource | Endpoint | Example entities |
| --- | --- | --- |
| **People** | `/api/people/` | Luke Skywalker, Darth Vader, Leia Organa |
| **Films** | `/api/films/` | A New Hope, The Empire Strikes Back |
| **Planets** | `/api/planets/` | Tatooine, Alderaan, Hoth |
| **Species** | `/api/species/` | Wookiee, Droid, Human |
| **Vehicles** | `/api/vehicles/` | Sand Crawler, AT-AT, Speeder Bike |
| **Starships** | `/api/starships/` | X-wing, Millennium Falcon, Star Destroyer |

### Schema introspection

Every resource provides a schema endpoint to discover field definitions:

```shell
curl https://swapi.py4e.com/api/people/schema
```

This returns complete field definitions, data types, and descriptions in JSON
Schema format.

### Wookiee format

For fun, request data in Wookiee language using the `?format=wookiee`
parameter:

```shell
curl "https://swapi.py4e.com/api/people/1/?format=wookiee"
```

---

## What's next

Now that you understand how SWAPI works, here are some suggested next steps:

1. **Explore all resources.** Try the Planets, Species, Vehicles, and
   Starships endpoints using the same patterns shown in this guide.
2. **Build a project.** Create a Star Wars character database, film browser,
   or interactive quiz using SWAPI data.
3. **Implement caching.** Improve performance by caching frequently accessed
   resources locally.
4. **Use pagination efficiently.** Use the pagination examples to retrieve
   complete datasets.

### Learn more

- [Official SWAPI documentation](https://swapi.py4e.com/documentation)
- [SWAPI GraphQL endpoint](https://graphql.org/swapi-graphql/) — alternative
  query interface
- [SWAPI API Reference Document](SWAPI-API-Reference-Document) — detailed
  endpoint reference for this API

---

*End of documentation.*