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
  "homeworld": "https://swapi.py4e.com/api/planets/1/",
  ...
}
```

---

## Before you begin

Make sure you have the following:

- An internet connection.
- One of these HTTP tools:
  - **curl** — command-line tool, already installed on macOS and most Linux
    systems. To check, run `curl --version` in your terminal.
  - **Postman** — GUI tool, good if you prefer not to use the command line.
    Download it at [postman.com/downloads](https://www.postman.com/downloads/).
- (Optional) **Python 3.7+** if you want to run the Python examples.

---

## Step 1: Understand access — no authentication needed

Most APIs require an API key or token before you can make requests. SWAPI is
different: it is completely open. You don't need to sign up, generate a key,
or include any authorization headers.

What this means for your requests:

- No `Authorization` header required.
- No API key in the URL.
- No account to create.

You can make your first request right now.

> **Note:** Because SWAPI is open and free, it has a rate limit of 10,000
> requests per day per IP address. For a getting-started tutorial, you are
> nowhere near that limit.

---

## Step 2: Confirm you can reach the API

Before fetching specific data, verify that the API is reachable from your
machine.

Run the following command in your terminal:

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

This is the API root. It lists the URLs for all six available resources.
If you see this response, you're connected and ready to continue.

**If you get an error:** Check your internet connection, or paste
`https://swapi.py4e.com/api/` directly into your browser to confirm the
server is reachable.

---

## Step 3: Make your first request

Now fetch your first resource — Luke Skywalker, whose ID in the API is `1`.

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

A successful request returns a `200 OK` status and a JSON object like this:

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
    "https://swapi.py4e.com/api/films/1/",
    "https://swapi.py4e.com/api/films/2/",
    "https://swapi.py4e.com/api/films/3/",
    "https://swapi.py4e.com/api/films/6/",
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

### What each field means

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | The character's full name. |
| `height` | String | Height in centimetres. |
| `mass` | String | Weight in kilograms. |
| `birth_year` | String | Birth year using the in-universe calendar. `BBY` = Before the Battle of Yavin; `ABY` = After. |
| `homeworld` | URL | Link to the character's home planet resource. |
| `films` | Array of URLs | Links to every film the character appears in. |
| `species` | Array of URLs | Links to species records. Empty if the character's species is unspecified. |
| `vehicles` | Array of URLs | Links to vehicles the character has piloted. |
| `starships` | Array of URLs | Links to starships the character has piloted. |
| `url` | URL | The canonical URL for this resource. |

> **Note:** Fields like `height` and `mass` are returned as strings, not
> numbers. If you need to do arithmetic on them, convert them in your
> application code.

---

## Step 5: Follow a linked resource

One of SWAPI's most useful features is that every related resource is
represented as a URL. You can follow those links to retrieve more data without
knowing the IDs in advance.

In Luke's record, `homeworld` is a URL. Fetch it to get Tatooine's details:

```shell
curl https://swapi.py4e.com/api/planets/1/
```

**Response:**

```json
{
  "name": "Tatooine",
  "rotation_period": "23",
  "orbital_period": "304",
  "diameter": "10465",
  "climate": "arid",
  "gravity": "1 standard",
  "terrain": "desert",
  "surface_water": "1",
  "population": "200000",
  "residents": [
    "https://swapi.py4e.com/api/people/1/",
    "https://swapi.py4e.com/api/people/2/",
    "https://swapi.py4e.com/api/people/4/",
    "https://swapi.py4e.com/api/people/6/",
    "https://swapi.py4e.com/api/people/7/",
    "https://swapi.py4e.com/api/people/8/",
    "https://swapi.py4e.com/api/people/9/",
    "https://swapi.py4e.com/api/people/11/",
    "https://swapi.py4e.com/api/people/43/",
    "https://swapi.py4e.com/api/people/62/"
  ],
  "films": [
    "https://swapi.py4e.com/api/films/1/",
    "https://swapi.py4e.com/api/films/3/",
    "https://swapi.py4e.com/api/films/4/",
    "https://swapi.py4e.com/api/films/5/",
    "https://swapi.py4e.com/api/films/6/"
  ],
  "created": "2014-12-09T13:50:49.641000Z",
  "edited": "2014-12-20T20:58:18.411000Z",
  "url": "https://swapi.py4e.com/api/planets/1/"
}
```

You can chain these requests as deeply as you need. This is how SWAPI is
designed to be used.

**Python example — character and homeworld in one script:**

```python
import requests

# Fetch Luke Skywalker.
luke = requests.get('https://swapi.py4e.com/api/people/1/').json()
print(f"Name: {luke['name']}")

# Follow the homeworld URL.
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

You're missing the trailing slash. SWAPI requires it.

```shell
# Incorrect
curl https://swapi.py4e.com/api/people/1

# Correct
curl https://swapi.py4e.com/api/people/1/
```

### I get a 404

The resource ID doesn't exist. SWAPI has 82 people, 6 films, 60 planets, 37
species, 39 vehicles, and 36 starships. Use the search endpoint to find a
valid ID:

```shell
curl "https://swapi.py4e.com/api/people/?search=vader"
```

### I get a 429

You've exceeded 10,000 requests for the day from your IP. Wait 24 hours or
switch networks. For code solutions, see the
[rate limit troubleshooting](SWAPI-API-Overview-Document#rate-limit-exceeded-429-error)
section in the API overview.

### The response looks garbled in my terminal

Add a JSON formatter to make it readable:

```shell
curl https://swapi.py4e.com/api/people/1/ | python3 -m json.tool
```

---

## What you've learned

In this tutorial, you:

- Confirmed that SWAPI requires no authentication.
- Verified connectivity by calling the API root.
- Made your first GET request and retrieved a character record.
- Read and understood a JSON response, including all key fields.
- Followed a linked resource URL to fetch a related planet record.

---

## What's next

Now that you've made your first request, here are some things to try:

- **Explore other resources.** Replace `people` with `films`, `planets`,
  `species`, `vehicles`, or `starships` in the URL and use the same patterns.
- **Try the search parameter.** Run
  `curl "https://swapi.py4e.com/api/people/?search=skywalker"` to find all
  Skywalkers.
- **Paginate results.** Run `curl https://swapi.py4e.com/api/people/` to get
  the first page of all characters, then follow the `next` URL to page through
  the rest.
- **Read the full reference.** See the
  [SWAPI API Reference Document](SWAPI-API-Reference-Document) for complete
  endpoint and field documentation.

---

*End of tutorial.*