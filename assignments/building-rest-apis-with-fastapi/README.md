# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API with FastAPI to manage a book catalog. Practice defining endpoints, validating request data, and returning appropriate HTTP status codes.

## 📝 Tasks

### 🛠️ Create a Book Catalog API

#### Description
Create a FastAPI application that stores book records in memory. Each book should have an ID, title, author, and publication year. Add endpoints to create, list, retrieve, update, and delete books.

#### Requirements
Completed program should:

- Define a Pydantic model for book data and assign each new book a unique ID
- Implement `GET /books` to list books and `GET /books/{book_id}` to retrieve one book
- Implement `POST /books` to add a book, `PUT /books/{book_id}` to update it, and `DELETE /books/{book_id}` to remove it
- Return a `404 Not Found` response when a requested book ID does not exist


### 🛠️ Validate and Test the API

#### Description
Add validation for book data and verify that the API behaves correctly for both successful requests and common errors. Use FastAPI's interactive documentation to explore and test the endpoints.

#### Requirements
Completed program should:

- Require a non-empty title and author, and a valid publication year
- Return a `201 Created` response when a book is added
- Check that list, retrieve, create, update, and delete operations work as expected
- Verify that invalid book data is rejected and missing book IDs return `404 Not Found`
- Run the application with Uvicorn and test the endpoints using `/docs`
