# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Learn how to build a simple REST API using FastAPI by creating endpoints that handle requests, validate input, and return JSON responses.

## 📝 Tasks

### 🛠️ Create API Endpoints

#### Description
Set up FastAPI and implement routes to handle basic CRUD-like operations for a sample resource.

#### Requirements
Completed program should:

- Install and import `FastAPI`.
- Create an app instance with `FastAPI()`.
- Define at least two endpoints using `@app.get()` and `@app.post()`.
- Return JSON responses from each endpoint.


### 🛠️ Validate Request Data

#### Description
Add request validation and model definitions using Pydantic so the API can safely process incoming JSON data.

#### Requirements
Completed program should:

- Define a Pydantic model for request data.
- Use the model as the request body type for at least one `POST` endpoint.
- Validate input fields automatically and return appropriate validation errors.


### 🛠️ Use Query Parameters and Path Parameters

#### Description
Implement endpoints that accept both path parameters and optional query parameters to retrieve or filter resource data.

#### Requirements
Completed program should:

- Use a path parameter in at least one endpoint.
- Use an optional query parameter in at least one endpoint.
- Return different JSON content depending on the provided parameters.
