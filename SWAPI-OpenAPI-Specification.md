# SWAPI OpenAPI Specification

A formal **OpenAPI 3.0.3** specification for the [Star Wars API (SWAPI)](https://swapi.py4e.com), covering the **People** and **Films** resources.

## 🔗 Interactive API Reference

Explore the full spec with a live Swagger UI:

👉 [Open Swagger UI](https://ahmedamshan.github.io/technical-writer-ahmed/)

## 📄 Raw Specification File

[View openapi.yaml](https://github.com/ahmedamshan/technical-writer-ahmed/blob/main/docs/openapi.yaml)

## 📋 Endpoints Covered

| Tag    | Method | Path                  | Description              |
|--------|--------|-----------------------|--------------------------|
| People | GET    | `/people/`            | List all people          |
| People | GET    | `/people/{id}/`       | Get a person by ID       |
| People | GET    | `/people/schema/`     | JSON schema for People   |
| Films  | GET    | `/films/`             | List all films           |
| Films  | GET    | `/films/{id}/`        | Get a film by ID         |
| Films  | GET    | `/films/schema/`      | JSON schema for Films    |

## 🔧 Spec Details

- **OpenAPI version:** 3.0.3
- **Base URL:** `https://swapi.py4e.com/api`
- **Auth:** None required
- **Rate limit:** 10,000 requests / IP / day
- **Formats:** `json` (default), `wookiee`

---

_Last updated: June 2026_
