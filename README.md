# Product Inventory REST API

## Description

This project is a REST API built with Spring Boot that manages product inventory.

The API allows users to create, read, update, and delete products.

## Features

* Get all products
* Get a product by ID
* Add a new product
* Update an existing product
* Delete a product

## Technologies Used

* Java
* Spring Boot
* Spring Web
* Spring Data JPA
* Maven
* H2 Database
* Postman

## API Endpoints

### GET /products

Retrieve all products.

### GET /products/{id}

Retrieve a product by ID.

### POST /products

Add a new product.

### PUT /products/{id}

Update an existing product.

### DELETE /products/{id}

Delete a product.

## Project Architecture

The project follows a standard Spring Boot layered architecture.

```
src/main/java
│
├── controller   → Handles REST API requests
├── model        → Contains the Product data model
└── application  → Spring Boot application entry point
```
