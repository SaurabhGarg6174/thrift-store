# Thrift Store — Backend

Spring Boot backend for a thrift/second-hand e-commerce platform. Early-stage work in progress.

## Status

🚧 Early WIP — data model and one working endpoint so far. Product and User controllers are scaffolded but not yet implemented.

## Current Features

- `GET /category` — list all categories

## Tech Stack

Java 17, Spring Boot 3.4.1, Spring Data JPA, MySQL, Lombok, Bean Validation

## Data Model

- `User` — with `Role` (buyer/seller/admin-style role field)
- `Category`
- `Product`

## Getting Started

### Prerequisites
- Java 17
- MySQL running locally

### Setup

Set environment variables (no credentials are committed):

```bash
export DB_URL=jdbc:mysql://localhost:3306/thrift
export DB_USERNAME=your_mysql_user
export DB_PASSWORD=your_mysql_password
```

Run:

```bash
./mvnw spring-boot:run
```

## Roadmap

- [ ] Product CRUD endpoints
- [ ] User registration/auth endpoints
- [ ] Role-based access control
- [ ] Category CRUD (currently read-only)
