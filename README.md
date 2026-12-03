# Product Management System

A full-stack web-based application developed using Spring Boot 3 and MySQL to efficiently manage product inventory, CRUD operations, and stock reports. Built as a Mini Project for Alva's Institute of Engineering & Technology (AIET).

## Key Features
* **Add New Products:** Create and store new product entries with input validation.
* **View All Products:** Display complete product inventory in a structured, responsive table.
* **Update Existing Products:** Edit and update details of existing products seamlessly.
* **Delete Products:** Remove obsolete or unwanted product records from the database.
* **Search Product by ID:** Quickly retrieve details of a specific product.
* **Inventory Reports:** Filter products by category and view top-stocked products.
* **Global Exception Handling:** Centralized error handling (`GlobalExceptionHandler`) for clean API responses and validation messages.
* **Responsive User Interface:** Built with Bootstrap 5 and Vanilla JavaScript using asynchronous `fetch()` API calls.

## Technologies Used
* **Backend:** Java, Spring Boot 3, Spring Web (REST API), Spring Data JPA
* **Frontend:** HTML5, CSS3, Bootstrap 5, Vanilla JavaScript (Fetch API)
* **Database:** MySQL
* **Build Tool:** Maven

## System Architecture
```text
Frontend (HTML5 + Bootstrap 5 + Vanilla JS)
        │
        │ fetch() / JSON
        ▼
ProductController (REST Layer)
        │
        ▼
ProductService (Business Logic)
        │
        ▼
ProductRepository (Spring Data JPA)
        │
        ▼
MySQL (`product_db` -> `products` table)

src/
├── main/
│   ├── java/com/example/productmanagement/
│   │   ├── ProductManagementApplication.java
│   │   ├── controller/
│   │   │   └── ProductController.java
│   │   ├── service/
│   │   │   └── ProductService.java
│   │   ├── repository/
│   │   │   └── ProductRepository.java
│   │   ├── model/
│   │   │   └── Product.java
│   │   └── exception/
│   │       └── GlobalExceptionHandler.java
│   └── resources/
│       ├── application.properties
│       └── static/
│           ├── index.html
│           ├── css/
│           │   └── style.css
│           └── js/
│               └── app.js