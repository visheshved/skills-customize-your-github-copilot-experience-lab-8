# 📘 Assignment: Database-Backed REST APIs with FastAPI

## 🎯 Objective

Build a FastAPI application that stores and retrieves data in SQLite, exposes REST endpoints, and validates request payloads with Pydantic.

## 📝 Tasks

### 🛠️ Configure the FastAPI Application

#### Description
Set up the FastAPI app and database connection so the API can persist data and return JSON responses.

#### Requirements
Completed program should:

- Create a `FastAPI()` app instance.
- Connect to a SQLite database and initialize a table for a sample resource.
- Manage the database connection cleanly using helper functions or startup/shutdown events.
- Return JSON responses from the API.


### 🛠️ Implement CRUD Endpoints

#### Description
Create endpoints to create, read, update, and delete items using path parameters.

#### Requirements
Completed program should:

- Define a Pydantic model for item data.
- Add `POST`, `GET`, `PUT`, and `DELETE` routes.
- Use path parameters to identify specific items.
- Return HTTP error responses for invalid item IDs.


### 🛠️ Add Filtering and Validation

#### Description
Use query parameters and request validation to filter responses and ensure safe API input.

#### Requirements
Completed program should:

- Accept at least one optional query parameter in a `GET` endpoint.
- Validate request body fields automatically with Pydantic.
- Return an empty list or helpful JSON when no records match a filter.
- Use HTTP status codes and messages for invalid requests.
