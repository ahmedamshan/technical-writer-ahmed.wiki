## Overview

Welcome to **SWAPI — the Star Wars API**. This guide explains the available resources and how to query them with simple HTTP requests.

SWAPI is a public, read-only REST API exposing Star Wars data as JSON.

- **Resources:** people, films, planets, species, vehicles, starships  
- **Schemas:** JSON Schema endpoints let you introspect resource shapes programmatically.

## Getting Started

- Pick a resource (e.g., `people`) and build a URL, e.g., `/api/people/1/`.
- Search any collection with `?search=` (case-insensitive partial match), e.g., `/api/people/?search=r2`.
- Discover schemas at `/api/<resource>/schema` to inspect field names and types.
- Choose an encoding: default JSON or **Wookiee** via `?format=wookiee`.

### Example

`https://swapi.py4e.com/api/planets/1/`

Returns **200 OK** with `Content-Type: application/json`.

## Prerequisites

- Internet access and any HTTP client (curl, HTTPie, Postman).  
- No API keys are required.

## Authorization / Authentication

None required. SWAPI is a completely open API; only **GET** is supported (read-only).

## Status Codes

- **200 OK:** Successful retrieval.  
- **404 Not Found:** The path/base URL is wrong or the resource doesn’t exist.

## Headers

- **Request `Content-Type`:** not required for GET (no request body).  
- **Accept:** `application/json` (optional)  
- **Response `Content-Type`:** `application/json`

## Rate Limits

- **10,000 requests per day per IP address.** If you hit the cap, wait and retry later.
