# Lecture: Simple CRUD API with FastAPI for Beginners

## Lesson Goal
 

CRUD means:

| Letter | Meaning | Description |
|---|---|---|
| C | Create | Add new data |
| R | Read | Get existing data |
| U | Update | Change existing data |
| D | Delete | Remove data |

By the end of this lesson, students will be able to create a simple API for managing products.

---

## 1. What is FastAPI?

**FastAPI** is a modern Python framework for building APIs.

It is used to create backend applications where the frontend, mobile app, or another system can send requests and receive responses.

Example:

```text
Frontend / Mobile App  --->  FastAPI Backend  --->  Data
```

FastAPI is popular because it is:

- simple to learn
- fast
- easy to test
- good for real backend projects
- automatically creates API documentation

---

## 2. What is an API?

API means **Application Programming Interface**.

In simple words, an API allows two programs to communicate with each other.

Example:

```text
User clicks button
Frontend sends request
Backend returns response
```

For example, when we open:

```text
GET /products
```

The backend can return a list of products.

---

## 3. HTTP Methods

In CRUD APIs, we usually use these HTTP methods:

| Method | Purpose | Example |
|---|---|---|
| GET | Read data | Get all products |
| POST | Create data | Add a new product |
| PUT | Update data | Edit a product |
| DELETE | Delete data | Remove a product |

---

## 4. Project Setup

First, create a new folder:

```bash
mkdir fastapi-crud
cd fastapi-crud
```

Install FastAPI and Uvicorn:

```bash
pip install fastapi uvicorn
```

### What is Uvicorn?

**Uvicorn** is a server used to run FastAPI applications.

FastAPI is the framework, and Uvicorn runs the project.

---

## 5. Create `main.py`

Create a file named:

```text
main.py
```

Inside this file, we will write our FastAPI application.

---

## 6. Full Code

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()


# Schema for creating and updating a product
class ProductCreate(BaseModel):
    name: str
    price: float


# Temporary database
products = []
next_id = 1


# READ ALL
@app.get("/products")
def get_products():
    return products


# READ ONE
@app.get("/products/{product_id}")
def get_product(product_id: int):
    for product in products:
        if product["id"] == product_id:
            return product

    raise HTTPException(status_code=404, detail="Product not found")


# CREATE
@app.post("/products")
def create_product(product: ProductCreate):
    global next_id

    new_product = {
        "id": next_id,
        "name": product.name,
        "price": product.price
    }

    products.append(new_product)
    next_id += 1

    return new_product


# UPDATE
@app.put("/products/{product_id}")
def update_product(product_id: int, product: ProductCreate):
    for item in products:
        if item["id"] == product_id:
            item["name"] = product.name
            item["price"] = product.price
            return item

    raise HTTPException(status_code=404, detail="Product not found")


# DELETE
@app.delete("/products/{product_id}")
def delete_product(product_id: int):
    for item in products:
        if item["id"] == product_id:
            products.remove(item)
            return {"message": "Product deleted successfully"}

    raise HTTPException(status_code=404, detail="Product not found")
```

---

## 7. Code Explanation

### Import FastAPI

```python
from fastapi import FastAPI, HTTPException
```

`FastAPI` is used to create the application.

`HTTPException` is used to return HTTP errors, for example:

```text
404 Product not found
```

---

### Import BaseModel

```python
from pydantic import BaseModel
```

`BaseModel` is used to create schemas.

A schema describes what data the API should receive.

---

### Create FastAPI App

```python
app = FastAPI()
```

This line creates the FastAPI application.

All endpoints will be connected to this `app`.

---

## 8. Product Schema

```python
class ProductCreate(BaseModel):
    name: str
    price: float
```

This class says that when we create or update a product, we need two fields:

| Field | Type | Example |
|---|---|---|
| name | string | `"Laptop"` |
| price | float | `1200.5` |

If the user sends wrong data, FastAPI will automatically return a validation error.

Example of correct JSON:

```json
{
  "name": "Laptop",
  "price": 1200
}
```

---

## 9. Temporary Database

```python
products = []
next_id = 1
```

Here we use a simple Python list as a temporary database.

Important:

> This is not a real database.  
> When the server restarts, all data will be lost.

For beginners, this method is useful because it helps students understand CRUD logic without database complexity.

---

## 10. READ ALL Endpoint

```python
@app.get("/products")
def get_products():
    return products
```

This endpoint returns all products.

Request:

```text
GET /products
```

Example response:

```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 1200
  }
]
```

---

## 11. READ ONE Endpoint

```python
@app.get("/products/{product_id}")
def get_product(product_id: int):
    for product in products:
        if product["id"] == product_id:
            return product

    raise HTTPException(status_code=404, detail="Product not found")
```

This endpoint returns one product by ID.

Request:

```text
GET /products/1
```

If product exists, it returns the product.

If product does not exist, it returns:

```json
{
  "detail": "Product not found"
}
```

---

## 12. CREATE Endpoint

```python
@app.post("/products")
def create_product(product: ProductCreate):
    global next_id

    new_product = {
        "id": next_id,
        "name": product.name,
        "price": product.price
    }

    products.append(new_product)
    next_id += 1

    return new_product
```

This endpoint creates a new product.

Request:

```text
POST /products
```

Body:

```json
{
  "name": "Phone",
  "price": 500
}
```

Response:

```json
{
  "id": 1,
  "name": "Phone",
  "price": 500
}
```

### Why do we use `global next_id`?

Because `next_id` is outside the function.

We use it to give every product a unique ID.

---

## 13. UPDATE Endpoint

```python
@app.put("/products/{product_id}")
def update_product(product_id: int, product: ProductCreate):
    for item in products:
        if item["id"] == product_id:
            item["name"] = product.name
            item["price"] = product.price
            return item

    raise HTTPException(status_code=404, detail="Product not found")
```

This endpoint updates an existing product.

Request:

```text
PUT /products/1
```

Body:

```json
{
  "name": "Gaming Laptop",
  "price": 1500
}
```

Response:

```json
{
  "id": 1,
  "name": "Gaming Laptop",
  "price": 1500
}
```

---

## 14. DELETE Endpoint

```python
@app.delete("/products/{product_id}")
def delete_product(product_id: int):
    for item in products:
        if item["id"] == product_id:
            products.remove(item)
            return {"message": "Product deleted successfully"}

    raise HTTPException(status_code=404, detail="Product not found")
```

This endpoint deletes a product by ID.

Request:

```text
DELETE /products/1
```

Response:

```json
{
  "message": "Product deleted successfully"
}
```

---

## 15. Run the Project

Run the server:

```bash
uvicorn main:app --reload
```

Explanation:

| Part | Meaning |
|---|---|
| uvicorn | Runs the FastAPI app |
| main | The file name `main.py` |
| app | The FastAPI object |
| --reload | Restarts server after code changes |

---

## 16. Open Swagger Documentation

After running the project, open:

```text
http://127.0.0.1:8000/docs
```

FastAPI automatically creates Swagger documentation.

There you can test:

- GET `/products`
- GET `/products/{product_id}`
- POST `/products`
- PUT `/products/{product_id}`
- DELETE `/products/{product_id}`

---

## 17. Testing Order

Students should test the API in this order:

### Step 1: Get all products

```text
GET /products
```

Expected result:

```json
[]
```

---

### Step 2: Create product

```text
POST /products
```

Body:

```json
{
  "name": "Laptop",
  "price": 1200
}
```

---

### Step 3: Get all products again

```text
GET /products
```

Now the list should contain one product.

---

### Step 4: Get one product

```text
GET /products/1
```

---

### Step 5: Update product

```text
PUT /products/1
```

Body:

```json
{
  "name": "Gaming Laptop",
  "price": 1500
}
```

---

### Step 6: Delete product

```text
DELETE /products/1
```

---

## 18. Common Beginner Mistakes

### Mistake 1: Wrong file name

If your file is `main.py`, run:

```bash
uvicorn main:app --reload
```

If your file is `app.py`, run:

```bash
uvicorn app:app --reload
```

---

### Mistake 2: Server is not running

Before opening `/docs`, make sure the server is running.

Correct URL:

```text
http://127.0.0.1:8000/docs
```

---

### Mistake 3: Wrong JSON body

Wrong:

```json
{
  "name": "Laptop",
  "price": "hello"
}
```

Correct:

```json
{
  "name": "Laptop",
  "price": 1200
}
```

---

## 19. Why This Example Does Not Use a Database

This lesson is for beginners.

Using a list makes CRUD logic easier to understand.

Later, this project can be improved with:

- SQLite
- PostgreSQL
- SQLAlchemy
- SQLModel
- Alembic migrations

---

## 20. Class Practice

Create the same CRUD system for `students`.

Each student should have:

| Field | Type |
|---|---|
| id | integer |
| name | string |
| age | integer |
| course | string |

Required endpoints:

```text
GET /students
GET /students/{student_id}
POST /students
PUT /students/{student_id}
DELETE /students/{student_id}
```

---

## 21. Homework

Create a simple CRUD API for books.

Each book should have:

| Field | Type |
|---|---|
| id | integer |
| title | string |
| author | string |
| price | float |

Required endpoints:

```text
GET /books
GET /books/{book_id}
POST /books
PUT /books/{book_id}
DELETE /books/{book_id}
```

Example JSON for creating a book:

```json
{
  "title": "Python Basics",
  "author": "John Smith",
  "price": 25
}
```

---

## 22. Summary

In this lesson, we learned:

- what FastAPI is
- what API means
- what CRUD means
- how to create endpoints
- how to use GET, POST, PUT, and DELETE
- how to use Pydantic schemas
- how to return 404 errors
- how to test API using Swagger

This is the first step before learning FastAPI with a real database.
