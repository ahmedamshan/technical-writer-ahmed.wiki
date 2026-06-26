# Getting started with SWAPI

In this tutorial, you retrieve your first Star Wars character record from the
SWAPI REST API. By the end, you'll have made a live API request, read a real
JSON response, and know how to navigate to any other resource in the API.

**Time to complete:** 10–15 minutes

**What you'll build:**

```json
{
  "name": "Luke Skywalker",
  "height": "172",
  "mass": "77",
  "birth_year": "19BBY",
  "homeworld": "https://swapi.py4e.com/api/planets/1/"
}
```

---

## Before you begin

Make sure you have the following:

- An internet connection.
- One of these HTTP tools:
  - **curl** — command-line tool, already installed on macOS and most Linux systems.
  - **Postman** — GUI tool. Download at [postman.com/downloads](https://www.postman.com/downloads/).
- (Optional) **Python 3.7+** if you want to run the Python examples.

---

## Step 1: Understand access — no authentication needed

SWAPI is completely open. You don't need to sign up, generate a key, or include any authorization headers.

- No `Authorization` header required.
- No API key in the URL.
- No account to create.

> **Note:** SWAPI has a rate limit of 10,000 requests per day per IP address. For this tutorial, you are nowhere near that limit.

---

## Step 2: Confirm you can reach the API

```shell
curl https://swapi.py4e.com/api/
```

**Expected response — `200 OK`:**

```json
{
  "people": "https://swapi.py4e.com/api/people/",
  "films": "https://swapi.py4e.com/api/films/",
  "starships": "https://swapi.py4e.com/api/starships/",
  "vehicles": "https://swapi.py4e.com/api/vehicles/",
  "species": "https://swapi.py4e.com/api/species/",
  "planets": "https://swapi.py4e.com/api/planets/"
}
```

If you see this response, you're connected and ready to continue.

---

## Step 3: Make your first request

Fetch Luke Skywalker (ID = `1`).

### Using curl

```shell
curl https://swapi.py4e.com/api/people/1/
```

### Using Postman

1. Open Postman and select **New request**.
2. Set the method to **GET**.
3. Enter the URL: `https://swapi.py4e.com/api/people/1/`
4. Click **Send**.

### Using Python

```python
import requests

response = requests.get('https://swapi.py4e.com/api/people/1/')
person = response.json()
print(person['name'])
```

---

## Step 4: Read the response

A successful request returns `200 OK` and a JSON object:

```json
{
  "name": "Luke Skywalker",
  "height": "172",
  "mass": "77",
  "birth_year": "19BBY",
  "gender": "male",
  "homeworld": "https://swapi.py4e.com/api/planets/1/",
  "films": ["https://swapi.py4e.com/api/films/1/"],
  "url": "https://swapi.py4e.com/api/people/1/"
}
```

### What each field means

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | The character's full name. |
| `height` | String | Height in centimetres. |
| `mass` | String | Weight in kilograms. |
| `birth_year` | String | BBY = Before the Battle of Yavin; ABY = After. |
| `homeworld` | URL | Link to the character's home planet resource. |
| `films` | Array of URLs | Links to every film the character appears in. |
| `url` | URL | The canonical URL for this resource. |

> **Note:** `height` and `mass` are strings. Convert them if you need arithmetic.

---

## Step 5: Follow a linked resource

Every related resource is a URL you can follow. Fetch Luke's homeworld:

```shell
curl https://swapi.py4e.com/api/planets/1/
```

**Python example:**

```python
import requests

luke = requests.get('https://swapi.py4e.com/api/people/1/').json()
print(f"Name: {luke['name']}")

homeworld = requests.get(luke['homeworld']).json()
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

## Troubleshooting

### I get a 301 instead of 200

Add the trailing slash: `curl https://swapi.py4e.com/api/people/1/`

### I get a 404

Use search to find valid IDs: `curl "https://swapi.py4e.com/api/people/?search=vader"`

### I get a 429

Exceeded 10,000 requests for the day. Wait 24 hours. See [rate limit troubleshooting](SWAPI-API-Overview-Document#rate-limit-exceeded-429-error).

### The response looks garbled

```shell
curl https://swapi.py4e.com/api/people/1/ | python3 -m json.tool
```

---

## What you've learned

- Confirmed SWAPI requires no authentication.
- Verified connectivity via the API root.
- Made your first GET request and retrieved a character record.
- Read a JSON response and understood all key fields.
- Followed a linked resource URL to fetch a related planet.

---

## What's next

- **Explore other resources.** Replace `people` with `films`, `planets`, `species`, `vehicles`, or `starships`.
- **Try search.** `curl "https://swapi.py4e.com/api/people/?search=skywalker"`
- **Paginate.** Follow the `next` URL from `curl https://swapi.py4e.com/api/people/`
- **Read the full reference.** See the [SWAPI API Reference Document](SWAPI-API-Reference-Document).

---

*End of tutorial.*