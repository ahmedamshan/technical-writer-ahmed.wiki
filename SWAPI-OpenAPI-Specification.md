# SWAPI OpenAPI Specification

A formal **OpenAPI 3.0.3** specification for the [Star Wars API (SWAPI)](https://swapi.py4e.com), covering the **People** and **Films** resources. This spec was written as a portfolio piece to demonstrate API documentation skills using the OpenAPI standard.

## � Spec Details

- **OpenAPI version:** 3.0.3
- **Base URL:** `https://swapi.py4e.com/api`
- **Auth:** None required
- **Rate limit:** 10,000 requests / IP / day
- **Response formats:** `json` (default), `wookiee`
- **Tools used:** OpenAPI 3.0.3, Swagger UI, YAML

## 📋 Endpoints Covered

| Tag    | Method | Path                  | Description              |
|--------|--------|-----------------------|--------------------------|
| People | GET    | `/people/`            | List all people          |
| People | GET    | `/people/{id}/`       | Get a person by ID       |
| People | GET    | `/people/schema/`     | JSON schema for People   |
| Films  | GET    | `/films/`             | List all films           |
| Films  | GET    | `/films/{id}/`        | Get a film by ID         |
| Films  | GET    | `/films/schema/`      | JSON schema for Films    |

## � View the Specification

| Format | Link |
|--------|------|
| Interactive Swagger UI | 👉 [Open Swagger UI](https://ahmedamshan.github.io/technical-writer-ahmed/) |
| Raw YAML file | 📄 [View openapi.yaml](https://github.com/ahmedamshan/technical-writer-ahmed/blob/main/docs/openapi.yaml) |

## 🧪 How to use the Swagger UI

1. Open [Swagger UI](https://ahmedamshan.github.io/technical-writer-ahmed/).
2. Click any endpoint (for example, `GET /people/{id}/`) to expand it.
3. Click **Try it out**, enter an ID (such as `1`), then click **Execute**.
4. Review the **Response body** and **Response code** returned by the live API.

> **Tip**: No authentication is required. All endpoints can be tested directly in the browser.

---

_Last updated: June 11, 2026_
