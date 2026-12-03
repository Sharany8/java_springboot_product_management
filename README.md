# Product Management System

A full-stack web-based application developed using Spring Boot 3 and MySQL to efficiently manage product inventory, CRUD operations, validation, and stock reports. Built as a Mini Project for Alva's Institute of Engineering & Technology (AIET).

## Key Features
- **Add New Products:** Create and store new product entries with input validation.
- **View All Products:** Display complete product inventory in a structured, responsive table with stock status badges (`Available`, `Low stock`).
- **Update Existing Products:** Edit and update details of existing products seamlessly.
- **Delete Products:** Remove obsolete or unwanted product records from the database.
- **Search Product by ID:** Quickly retrieve details of a specific product.
- **Inventory Reports:** Filter products by category and view top-stocked products.
- **Global Exception Handling:** Centralized error handling (`GlobalExceptionHandler`) for clean API responses and validation messages.
- **Responsive User Interface:** Built with Bootstrap 5 and Vanilla JavaScript using asynchronous `fetch()` API calls.

## Technologies Used
- **Backend:** Java, Spring Boot 3, Spring Web (REST API), Spring Data JPA
- **Frontend:** HTML5, CSS3, Bootstrap 5, Vanilla JavaScript (Fetch API)
- **Database:** MySQL
- **Build Tool:** Maven

## Product Details & Validation Rules
The system manages the following product information:
- **Product ID** (Auto-generated)
- **Product Name**
- **Category**
- **Price (₹)**
- **Quantity**
- **Stock Status** (Automatically reflects availability based on quantity)

### Validation Rules
- Product name is required and cannot be blank.
- Category selection is required.
- Price must be greater than 0.
- Quantity must be 0 or greater.

## Project Structure
```text
src/main/java/com/example/productmanagement/
├── ProductManagementApplication.java
├── controller/ProductController.java
├── service/ProductService.java
├── repository/ProductRepository.java
├── model/Product.java
└── exception/GlobalExceptionHandler.java

src/main/resources/
├── application.properties
└── static/
    ├── index.html
    ├── css/style.css
    └── js/app.js
```

## MySQL Setup
1. Install and start MySQL.
2. The application creates the database `product_db` automatically if the MySQL user has permission.
3. Open `src/main/resources/application.properties`.
4. Change:
   spring.datasource.username=root
   spring.datasource.password=student

## Run
Using Maven:
mvn clean spring-boot:run

Or:
mvn clean package
java -jar target/product-management-system-1.0.0.jar

Then open:
https://java-springboot-product-management.onrender.com/

 
## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/products` | Get all products |
| `GET` | `/api/products/{id}` | Get product by ID |
| `POST` | `/api/products` | Create a new product |
| `PUT` | `/api/products/{id}` | Update an existing product |
| `DELETE` | `/api/products/{id}` | Delete a product |
| `GET` | `/api/products/category/{category}` | Filter products by category |
| `GET` | `/api/products/top-stock?limit=5` | Get top-stocked products |
## Screenshots

![Screenshot 1](screenshots/screenshot1.png)

![Screenshot 2](screenshots/screenshot2.png)

![Screenshot 3](screenshots/screenshot3.png)







