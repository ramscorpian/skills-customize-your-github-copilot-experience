# 📘 Assignment: Testing FastAPI Applications

## 🎯 Objective

Practice writing automated tests with `pytest` for a FastAPI book catalog. Use FastAPI's `TestClient` to check successful requests, invalid data, and missing books without manually testing each endpoint in `/docs`.

## 📝 Tasks

### 🛠️ Set Up pytest and the Test Client

#### Description
Use your book catalog API from the Building REST APIs with FastAPI assignment. Create a test file and write a first test for the book list endpoint.

#### Requirements
Completed program should:

- Install `pytest` and `httpx` in the API project's environment
- Create `tests/test_main.py` and import the FastAPI `app` and `TestClient`
- Create a test client and verify that `GET /books` returns status `200` and a JSON list
- Adjust the import to match the Python module where the API's `app` is defined


### 🛠️ Test Successful Book Requests

#### Description
Write tests that create a book and use its returned ID to check that listing, retrieving, updating, and deleting books work as expected.

#### Requirements
Completed program should:

- Send a valid book to `POST /books` and verify the `201 Created` response and returned book data
- Verify that the new book appears in `GET /books` and can be retrieved with `GET /books/{book_id}`
- Update the book with `PUT /books/{book_id}` and verify the changed data
- Delete the book and verify that a later request for its ID returns `404 Not Found`


### 🛠️ Test Invalid Requests

#### Description
Check that the API responds clearly when a client requests a book that does not exist or submits invalid book data.

#### Requirements
Completed program should:

- Verify that requesting an unknown book ID returns `404 Not Found`
- Verify that a book with a missing title or author, or an invalid publication year, is rejected with `422 Unprocessable Entity`
- Run all tests with `pytest -q` and confirm they pass