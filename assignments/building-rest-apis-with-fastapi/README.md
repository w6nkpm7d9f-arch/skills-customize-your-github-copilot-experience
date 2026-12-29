# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API with FastAPI, using HTTP methods, path parameters, request validation, and appropriate status codes. You will keep the data in memory so you can focus on designing and testing API endpoints.

## 📝 Tasks

### 🛠️ Create a FastAPI Application

#### Description
Create a Python application that starts a FastAPI server and provides a health-check endpoint. Install FastAPI and its standard development tools, then run the server locally.

```bash
python -m pip install "fastapi[standard]"
uvicorn main:app --reload
```

#### Requirements
Completed program should:

- Create a FastAPI application instance named `app` in `main.py`
- Provide `GET /health` that returns `{"status": "ok"}`
- Start successfully with the command `uvicorn main:app --reload`
- Make the automatic API documentation available at `/docs`


### 🛠️ Add Item Creation and Read Endpoints

#### Description
Create an `Item` model with Pydantic and use a Python dictionary to store items while the server is running. Add endpoints to list items, retrieve one item by ID, and create a new item.

#### Requirements
Completed program should:

- Define an `Item` model with a non-empty `name` and a `price` greater than zero
- Provide `GET /items` to return all stored items
- Provide `GET /items/{item_id}` to return one item by its ID
- Provide `POST /items` to validate and store a new item, returning the created item with HTTP status `201`
- Return HTTP status `404` when a requested item ID does not exist


### 🛠️ Complete and Test Item CRUD

#### Description
Extend the API so clients can update and delete items. Use the interactive documentation to test both valid requests and common error cases.

#### Requirements
Completed program should:

- Provide `PUT /items/{item_id}` to validate and replace an existing item
- Provide `DELETE /items/{item_id}` to remove an existing item
- Return HTTP status `404` when attempting to update or delete an item that does not exist
- Confirm invalid item data is rejected with a clear validation response
- Test the create, read, update, and delete endpoints through `/docs`
