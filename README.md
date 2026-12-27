# Library Management API

An OpenAPI-based project documenting a fictional Library Management API, built to gain hands-on experience with API concepts, API specifications, and technical documentation.

## About the Project

As a **SaaS Technical Writer**, I developed this project as a practical learning exercise to strengthen my understanding of REST APIs and the process of documenting them.

Working with APIs is an important part of SaaS technical writing. Understanding how endpoints, HTTP methods, authentication, request and response schemas, and error codes work helps technical writers create accurate, useful, and developer-friendly documentation.

Rather than focusing exclusively on the writing side, I wanted to explore the technical foundations behind API documentation and gain practical experience working with the OpenAPI Specification.

The project simulates a Library Management API, providing endpoints for managing books and retrieving author information.

## Project Objectives

- Gain hands-on experience with REST API concepts and architecture.
- Learn how to structure and write API specifications using OpenAPI.
- Understand HTTP methods and endpoint definitions.
- Explore request parameters, request bodies, and response schemas.
- Document authentication requirements using JWT bearer tokens.
- Understand pagination and API error handling.
- Generate and visualize API documentation using Swagger UI.
- Strengthen my ability to collaborate with developers and document SaaS APIs.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| OpenAPI 3.0.3 | Defining the API specification |
| YAML | Writing and structuring API definitions |
| Swagger UI 5 | Rendering interactive API documentation |
| HTML | Providing the Swagger UI interface |
| REST API concepts | Defining resources, endpoints, and HTTP methods |

## API Overview

The Library Management API describes operations for managing a library's book inventory and retrieving author information.

### Books

| Method | Endpoint | Description |
|---|---|---|
| GET | `/books` | Retrieve a paginated list of books |
| POST | `/books` | Add a new book |
| PUT | `/books/{id}` | Update an existing book |
| DELETE | `/books/{id}` | Delete a book |

The `GET /books` endpoint supports filtering by author ID and pagination through query parameters.

### Authors

| Method | Endpoint | Description |
|---|---|---|
| GET | `/authors` | Retrieve a paginated list of authors |

## API Documentation Features

The OpenAPI specification includes:

### Authentication

The API uses JSON Web Token (JWT) bearer authentication.

Requests must include an authorization header:

`Authorization: Bearer <your_jwt_token>`

### Pagination

Collection endpoints support offset-based pagination:

- `limit`: Maximum number of records to return (default: 20).
- `offset`: Number of records to skip (default: 0).

### Error Handling

The specification documents standardized HTTP error responses:

| Status Code | Description |
|---|---|
| 400 | Bad Request – Invalid request or validation failure |
| 401 | Unauthorized – Missing, invalid, or expired token |
| 404 | Not Found – Requested resource does not exist |

Error responses follow a common structure containing a code, message, and timestamp.

### Data Models

The specification defines reusable schemas for:

- `Book`
- `BookInput`
- `Author`
- `ErrorModel`

These schemas help maintain consistency across API requests and responses.

## Project Structure

```text
library_mock_api/
│
├── README.md
├── index.html
└── openapi.yaml
