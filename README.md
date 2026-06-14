# ProductsAPI
# Assignment: Build a "Product Info" REST API

Goal

- Create a Spring Boot application that manages a simple list of products using in‑memory storage (no database yet).

What You'll Practice

· Project setup via Spring Initializr
· Creating a REST controller
· Using @GetMapping, @PostMapping, @PathVariable, @RequestBody
· Working with a simple service layer

Requirements

1. Product model

· Fields: id (int), name (String), price (double)
· Constructor, getters, setters (or use Lombok if you're ready)

2. ProductService (component)

· Store products in an ArrayList<Product>
· Implement methods:
  · addProduct(Product p) – add with auto‑incremented ID
  · getAllProducts() – return all products
  · getProductById(int id) – return product or throw exception
  · deleteProduct(int id)

3. ProductController

Endpoint Method Description
/products GET Return all products
/products/{id} GET Return product by ID
/products POST Add a new product (send JSON body)
/products/{id} DELETE Delete product by ID

4. Validation & error handling (bonus)

· Return 404 with a custom message if product ID not found
· Return 400 if price is negative or name is empty (simple check in service)

Example API calls (test with Postman or curl)

POST /products

```json
{
  "name": "Laptop",
  "price": 999.99
}
```

Response: Product added with ID: 1

GET /products → Returns list of all products

GET /products/1 → Returns that product

DELETE /products/1 → Product deleted

Deliverables

1. A working Spring Boot project (upload to GitHub or zip it)
2. Screenshots of Postman/curl showing:
   · Adding two products
   · Getting all products
   · Getting a product by ID
   · Deleting a product
   · Trying to get a deleted product (404 error)

Hints

· Use @RestController, not @Controller
· Use ResponseEntity<?> for custom HTTP status codes
· For the ID generator: private int nextId = 1; then p.setId(nextId++);

Stretch goals (if you finish early)

· Add a PUT /products/{id} endpoint to update price or name
· Add a GET /products/search?name=keyword endpoint

Good luck! Let me know if you get stuck or want to see a sample solution.
