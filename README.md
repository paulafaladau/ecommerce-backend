# Ecommerce Backend

Backend pentru o aplicație ecommerce realizată cu:

- Java
- Spring Boot
- Spring Data JPA
- PostgreSQL

## Funcționalități

- listare produse
- paginare produse
- căutare produse
- API REST

## Endpoint

GET

/api/products

Exemplu:

http://localhost:8080/api/products?page=0&size=10

## Structura proiect

product
- Product.java
- ProductController.java
- ProductRepository.java

config
- SecurityConfig.java

common
- GlobalExceptionHandler.java
