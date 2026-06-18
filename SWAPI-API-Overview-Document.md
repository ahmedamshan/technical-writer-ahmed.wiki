# SWAPI API overview

Welcome to **SWAPI**, the Star Wars API. You can use SWAPI to retrieve Star Wars data, including people, films, planets, species, vehicles, and starships. SWAPI is a public, read-only REST API that returns data in JSON format.

> **Note**: This is a **free, open API** with no authentication required. Perfect for learning, prototyping, and building Star Wars-themed applications.

### Quick facts

| Feature | Details |
|---------|----------|
| **Base URL** | `https://swapi.py4e.com/api/` |
| **Authentication** | None required |
| **Rate limit** | 10,000 requests/day per IP |
| **Response format** | JSON |
| **HTTP method** | GET only (read-only) |
| **Available resources** | People, Films, Planets, Species, Vehicles, Starships |

---

## Before you begin

### Prerequisites

Before you start using SWAPI, ensure you have:

- ✓ An internet connection.
- ✓ An HTTP client, such as [curl](https://curl.se/docs/), [HTTPie](https://httpie.io/docs), or [Postman](https://www.postman.com/downloads/). New to curl? Use Postman as a GUI alternative.
- ✓ A programming environment if you want to use code examples (Python 3.7+ or Node.js 14+).

> **Tip**: New to APIs? Start with curl in your terminal or use a GUI tool like Postman to explore SWAPI interactively before writing code.

---

## Getting started

To use SWAPI, follow these steps:

1. **Choose a resource**, such as `people`, `films`, or `planets`.
2. **Build a URL** using the pattern `/api/{resource}/{id}/`.
3. **Send a GET request** to retrieve the data.
4. **Parse the JSON response** in your application.

**Verify connectivity**: Before proceeding, confirm you can reach the API:

```bash
curl https://swapi.py4e.com/api/
```

You should receive a `200 OK` with a JSON object listing all available resource URLs. If you get an error, check your internet connection or try the URL in your browser.

> **Important**: In this documentation, curly braces `{like_this}` indicate **placeholders** that you replace with actual values. For example, replace `{id}` with `1` to get `/api/people/1/`.

### Quick example

To retrieve data about Tatooine (planet ID 1), send a GET request to:

```bash
curl https://swapi.py4e.com/api/planets/1/
```

**Response**: `200 OK` with `Content-Type: application/json`

> **Tip**: Try this in your browser! Just paste `https://swapi.py4e.com/api/planets/1/` into your address bar to see the JSON response.

---

## Key concepts

### Resources

SWAPI provides six main resources:

| Resource | Description | Example |
|----------|-------------|---------|
| **People** | Star Wars characters | Luke Skywalker, Darth Vader |
| **Films** | Star Wars films | A New Hope, The Empire Strikes Back |
| **Planets** | Planets in the Star Wars universe | Tatooine, Alderaan |
| **Species** | Character species | Human, Wookiee, Droid |
| **Vehicles** | Ground and atmospheric vehicles | AT-AT, Speeder Bike |
| **Starships** | Spacecraft | X-wing, Millennium Falcon |

All resources follow the same URL patterns and response structures.

### Authentication and authorization

You don't need authentication to use SWAPI. The API is completely open and supports only read operations (GET requests).

### Rate limits

**Limit**: 10,000 requests per day per IP address

If you exceed this limit, you receive a `429 Too Many Requests` response.

> **Best practice**: Implement exponential backoff and cache responses locally to stay within limits. See the [Troubleshooting](#troubleshooting) section for retry logic examples.

### Status codes

SWAPI returns standard HTTP status codes:

| Code | Status | Meaning |
|------|--------|----------|
| `200` | OK | Your request was successful. |
| `404` | Not Found | The resource doesn't exist or the URL path is incorrect. |
| `429` | Too Many Requests | You've exceeded the rate limit. Wait before retrying. |

> **Caution**: Always check status codes before parsing responses to avoid errors in your application.

### Headers

When you make requests to SWAPI:

* **Request `Content-Type`**: Not required for GET requests (no request body).
* **Accept**: Optionally set to `application/json`.
* **Response `Content-Type`**: Always `application/json`.

### Pagination

When you request a list of resources, SWAPI returns paginated results with the following structure:

* `count`: The total number of resources.
* `next`: The URL to the next page, or `null` if you're on the last page.
* `previous`: The URL to the previous page, or `null` if you're on the first page.
* `results`: An array containing the resource objects for the current page.

Example paginated response:
```json
{
  "count": 82,
  "next": "https://swapi.py4e.com/api/people/?page=2",
  "previous": null,
  "results": [
    { /* person object */ }
  ]
}
```

### Search

You can search any resource collection using the `?search=` query parameter. Search features include:
- Case-insensitive partial matching.
- Searches across multiple fields (such as name, title, and model).
- Paginated results.

For example, to search for characters with "skywalker" in their name:
```
https://swapi.py4e.com/api/people/?search=skywalker
```

### Optional features

You can enhance your requests with these optional query parameters:

| Parameter | Purpose | Example |
|-----------|---------|----------|
| `?search=` | Case-insensitive partial search | `/api/people/?search=r2` |
| `?page=` | Navigate paginated results | `/api/people/?page=2` |
| `?format=wookiee` | Get data in Wookiee language (fun!) | `/api/people/1/?format=wookiee` |

> **Note**: For schema introspection, access `/api/{resource}/schema` to discover field definitions programmatically.

---

## Traversing related resources

SWAPI uses URLs to link related resources. To access related data, you send additional requests to the linked URLs.

> **Key concept**: SWAPI uses **HATEOAS** (Hypermedia as the Engine of Application State). Resources contain URLs to related resources, allowing you to navigate the data graph naturally.

**Example: Get Luke Skywalker's homeworld**

This example shows how to retrieve a character's information and then follow the `homeworld` URL to get planet details:

```python
import requests

# Step 1: Send a GET request to retrieve Luke Skywalker's data
luke = requests.get('https://swapi.py4e.com/api/people/1/').json()
print(f"Name: {luke['name']}")

# Step 2: Extract the homeworld URL from the response
homeworld_url = luke['homeworld']

# Step 3: Send a GET request to the homeworld URL
homeworld = requests.get(homeworld_url).json()

# Step 4: Display the homeworld information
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

These examples demonstrate practical patterns for working with SWAPI data.

### Use case 1: List all characters from a film

This example shows how to retrieve a film and then fetch information about each character:

```python
import requests

# Step 1: Get the film data for "A New Hope" (Episode IV, ID 1)
film = requests.get('https://swapi.py4e.com/api/films/1/').json()
print(f"Film: {film['title']}")
print(f"\nCharacters:")

# Step 2: Loop through the first 5 character URLs
for character_url in film['characters'][:5]:  # Limiting to 5 for brevity
    # Step 3: Fetch each character's data
    character = requests.get(character_url).json()
    # Step 4: Display the character's name
    print(f"  - {character['name']}")
```

### Use case 2: Search and filter

This example shows how to search for characters whose names contain specific text:

```python
import requests

# Step 1: Send a search request for characters with "sky" in their name
response = requests.get('https://swapi.py4e.com/api/people/?search=sky').json()

# Step 2: Display the total count
print(f"Found {response['count']} characters:")

# Step 3: Loop through the results and display each character
for person in response['results']:
    print(f"  - {person['name']} (born {person['birth_year']})")
```

### Use case 3: Iterate through paginated results

This example shows how to retrieve all pages of results automatically:

```python
import requests

# Step 1: Start with the first page
url = 'https://swapi.py4e.com/api/people/'
page = 1

# Step 2: Continue fetching pages until there are no more
while url:
    # Step 3: Send a GET request to the current page URL
    response = requests.get(url).json()
    print(f"\nPage {page}:")
    
    # Step 4: Display all people on the current page
    for person in response['results']:
        print(f"  - {person['name']}")
    
    # Step 5: Get the URL for the next page (will be None on the last page)
    url = response['next']
    page += 1
```

---

## Troubleshooting

This section provides solutions to common problems you might encounter when using SWAPI.

> **Tip**: Most issues can be avoided by checking status codes, handling errors gracefully, and implementing retry logic with exponential backoff.

### Problem: Getting 404 errors

**Cause**: You're using an invalid resource ID or an incorrect URL path.

**Solution**: Try these steps:
1. Verify that the ID exists. For example, there are only 82 people in the database.
2. Check that the URL format is correct. The URL must include a trailing slash: `/api/people/{id}/`.
3. Use the search endpoint to find valid IDs before making specific requests.

**Example**:

```bash
# Incorrect - missing trailing slash
curl https://swapi.py4e.com/api/people/1
# Returns: 301 Moved Permanently

# Correct - includes trailing slash
curl https://swapi.py4e.com/api/people/1/
# Returns: 200 OK
```

### Problem: Rate limit exceeded (429 error)

**Cause**: You've exceeded the limit of 10,000 requests per day from your IP address.

**Solution**: Try these approaches:
1. Implement exponential backoff retry logic in your code.
2. Cache responses locally to reduce the number of API calls.
3. Batch your operations where possible to minimize requests.

**Example - Implementing retry logic with exponential backoff**:

```python
import requests
import time

def get_with_retry(url, max_retries=3):
    """Send a GET request with automatic retry on rate limit errors."""
    for attempt in range(max_retries):
        # Send the GET request
        response = requests.get(url)
        
        if response.status_code == 200:
            # Success - return the parsed JSON
            return response.json()
        elif response.status_code == 429:
            # Rate limited - wait before retrying
            wait_time = 2 ** attempt  # Exponential backoff: 1s, 2s, 4s
            print(f"Rate limited. Waiting {wait_time}s before retry...")
            time.sleep(wait_time)
        else:
            # Other error - raise an exception
            response.raise_for_status()
    
    # All retries exhausted
    raise Exception("Max retries exceeded")

# Example usage
data = get_with_retry('https://swapi.py4e.com/api/people/1/')
print(f"Retrieved: {data['name']}")
```

### Problem: Empty search results

**Cause**: No resources match your search query.

**Solution**: Try these approaches:
1. Remember that search is case-insensitive but requires partial matches.
2. Check your spelling and try broader search terms.
3. Use the list endpoint to browse all available resources.

**Example**:

```bash
# Incorrect search - no Star Wars character named "batman"
curl "https://swapi.py4e.com/api/people/?search=batman"
# Returns: {"count": 0, "next": null, "previous": null, "results": []}

# Correct search - valid Star Wars character
curl "https://swapi.py4e.com/api/people/?search=vader"
# Returns: Darth Vader's information
```

### Problem: Related resource URLs return errors

**Cause**: The linked resource might not exist, or the URL might be malformed.

**Solution**: Follow these best practices:
1. Always check HTTP status codes before parsing JSON responses.
2. Handle 404 errors gracefully in your code.
3. Remember that some resources might have empty arrays (for example, `vehicles: []` for characters who don't pilot vehicles).

**Example - Safe resource retrieval with error handling**:

```python
import requests

def get_resource_safely(url):
    """Safely retrieve a resource with comprehensive error handling."""
    try:
        # Send the GET request
        response = requests.get(url)
        # Raise an exception for 4xx/5xx status codes
        response.raise_for_status()
        # Parse and return the JSON response
        return response.json()
    except requests.exceptions.HTTPError as e:
        # Handle HTTP errors (404, 429, etc.)
        print(f"HTTP Error: {e}")
        return None
    except requests.exceptions.RequestException as e:
        # Handle other request failures (network issues, timeouts, etc.)
        print(f"Request failed: {e}")
        return None

# Example usage
person = get_resource_safely('https://swapi.py4e.com/api/people/1/')
if person:
    print(f"Name: {person['name']}")
else:
    print("Failed to retrieve person data")
```

---

## Additional resources

### Available resources

SWAPI provides these resources:

| Resource | Endpoint | Example entities |
|----------|----------|------------------|
| **People** | `/api/people/` | Luke Skywalker, Darth Vader, Leia Organa |
| **Films** | `/api/films/` | A New Hope, The Empire Strikes Back |
| **Planets** | `/api/planets/` | Tatooine, Alderaan, Hoth |
| **Species** | `/api/species/` | Wookiee, Droid, Human |
| **Vehicles** | `/api/vehicles/` | Sand Crawler, AT-AT, Speeder Bike |
| **Starships** | `/api/starships/` | X-wing, Millennium Falcon, Star Destroyer |

> **Note**: All resources follow the same patterns with GET endpoints for both lists and individual items.

### Schema introspection

You can discover field definitions programmatically using JSON Schema endpoints. Every resource provides a schema endpoint:

```bash
# Get the schema for the People resource
curl https://swapi.py4e.com/api/people/schema
```

This returns complete field definitions, data types, and descriptions in JSON Schema format.

### Wookiee format

For fun, you can request data in Wookiee language by adding the `?format=wookiee` parameter:

```bash
# Get Luke Skywalker's data in Wookiee format
curl "https://swapi.py4e.com/api/people/1/?format=wookiee"
```

This returns the same data with field names translated to Wookiee:
```json
{
  "whrascwo": "Shwrao Cohrayhahooanwoorwa",
  "acwoahrracao": "172",
  ...
}
```

---

## What's next

Now that you understand how to use SWAPI, you can:

### Recommended next steps

1. **Explore all resources**: Try the Planets, Species, Vehicles, and Starships endpoints using the same patterns.
2. **Build a project**: Create a Star Wars character database, film browser, or interactive quiz using SWAPI data.
3. **Implement caching**: Improve your application's performance by caching frequently accessed resources.
4. **Use pagination efficiently**: Implement the pagination examples to retrieve complete datasets.

### Learn more

- 🌐 [Official SWAPI documentation](https://swapi.py4e.com/documentation)
- 🔧 [SWAPI GraphQL endpoint](https://graphql.org/swapi-graphql/) - Alternative query interface
- 💬 Community forums and examples

> **Tip**: Share your SWAPI-powered projects with the community! Many developers use SWAPI for learning REST APIs, building portfolios, and teaching web development.

---

*End of documentation.*
