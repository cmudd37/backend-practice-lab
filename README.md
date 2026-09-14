# Inventory API

A Spring Boot REST API for managing inventory data, including categories, suppliers, products, warehouses, and inventory transactions. The project uses a layered backend architecture with DTOs, controllers, services, repositories, JPA entities, validation, PostgreSQL configuration, and Docker packaging.

## Project Purpose

This project was built as backend architecture practice for designing and implementing a complete REST API with a realistic domain model. The main learning goals were:

- Build a layered Spring Boot application from entities through HTTP controllers.
- Model relationships between products, categories, suppliers, warehouses, and transactions.
- Use DTOs to separate API request/response bodies from persistence entities.
- Implement inventory transaction business rules in the service layer.
- Connect the application to PostgreSQL with environment-based configuration.
- Prepare the API for containerized deployment.

## Current Features

- CRUD endpoints for categories.
- CRUD endpoints for suppliers.
- CRUD endpoints for products.
- CRUD endpoints for warehouses.
- Inventory transaction creation and retrieval.
- Product-specific transaction lookup.
- Inventory stock updates based on transaction type.
- Validation for required request fields and minimum numeric values.
- PostgreSQL persistence through Spring Data JPA.
- Actuator health endpoint for deployment health checks.
- Dockerfile for building and running the API as a container.

## Technology Stack

- Java 21
- Spring Boot 4.0.6
- Spring Web MVC
- Spring Data JPA
- Jakarta Bean Validation
- PostgreSQL
- H2 Database for automated test profile
- Maven
- Docker
- Spring Boot Actuator

## High-Level Architecture

```text
HTTP Request
    |
    v
Controller
    |
    v
Request DTO
    |
    v
Service Layer
    |
    v
Repository
    |
    v
JPA Entity / PostgreSQL
    |
    v
Response DTO
    |
    v
HTTP Response
```

The codebase is organized into these main packages:

```text
com.cam.inventory_api
├── controller
├── dto
├── entity
├── enums
├── repository
└── service
```

## Domain Model

- `Category` groups products by type.
- `Supplier` represents a product supplier.
- `Product` belongs to one category and one supplier, and stores `currentStock`.
- `Warehouse` stores warehouse name, address, and capacity.
- `InventoryTransaction` records inventory events for a product and warehouse.
- `TransactionType` supports `PURCHASE`, `SALE`, `RETURN`, and `ADJUSTMENT`.

A `User` entity and repository are present in the codebase, but there are currently no user controllers or authentication endpoints implemented.

## API Endpoints

Base URL for local development:

```text
http://localhost:8080
```

### Categories

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/categories` | Create a category |
| `GET` | `/categories` | Get all categories |
| `GET` | `/categories/{id}` | Get one category by ID |
| `PUT` | `/categories/{id}` | Update a category |
| `DELETE` | `/categories/{id}` | Delete a category |

### Suppliers

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/suppliers` | Create a supplier |
| `GET` | `/suppliers` | Get all suppliers |
| `GET` | `/suppliers/{id}` | Get one supplier by ID |
| `PUT` | `/suppliers/{id}` | Update a supplier |
| `DELETE` | `/suppliers/{id}` | Delete a supplier |

### Products

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/products` | Create a product |
| `GET` | `/products` | Get all products |
| `GET` | `/products/{id}` | Get one product by ID |
| `PUT` | `/products/{id}` | Update a product |
| `DELETE` | `/products/{id}` | Delete a product |

### Warehouses

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/warehouses` | Create a warehouse |
| `GET` | `/warehouses` | Get all warehouses |
| `GET` | `/warehouses/{id}` | Get one warehouse by ID |
| `PUT` | `/warehouses/{id}` | Update a warehouse |
| `DELETE` | `/warehouses/{id}` | Delete a warehouse |

### Inventory Transactions

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/transactions` | Create an inventory transaction |
| `GET` | `/transactions` | Get all transactions |
| `GET` | `/transactions/{id}` | Get one transaction by ID |
| `GET` | `/transactions/products/{productId}` | Get transactions for one product |

### Health Check

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/actuator/health` | Application health check |

## Example Requests

### Create Category

```http
POST /categories
Content-Type: application/json
```

```json
{
  "name": "Computer Hardware",
  "description": "Internal and external computer components"
}
```

Example response:

```json
{
  "categoryId": 1,
  "name": "Computer Hardware",
  "description": "Internal and external computer components"
}
```

### Create Supplier

```http
POST /suppliers
Content-Type: application/json
```

```json
{
  "name": "Corsair",
  "email": "orders@corsair.example",
  "phoneNumber": "555-0101"
}
```

Example response:

```json
{
  "supplierId": 1,
  "name": "Corsair",
  "email": "orders@corsair.example",
  "phoneNumber": "555-0101"
}
```

### Create Product

Products require an existing `categoryId` and `supplierId`.

```http
POST /products
Content-Type: application/json
```

```json
{
  "name": "Vengeance 32GB DDR5 RAM",
  "supplierId": 1,
  "categoryId": 1,
  "price": 89.99,
  "currentStock": 50
}
```

Current response shape:

```json
{
  "productId": 1,
  "productName": "Vengeance 32GB DDR5 RAM",
  "supplierId": null,
  "supplier": "Computer Hardware",
  "categoryId": null,
  "category": "Corsair",
  "price": 89.99,
  "currentStock": 50
}
```

Note: the current `ProductResponse` exposes supplier and category fields, but the relationship ID/name mapping should be reviewed before relying on those fields in a client application.

### Create Warehouse

```http
POST /warehouses
Content-Type: application/json
```

```json
{
  "name": "Main Distribution Center",
  "address": "100 Industrial Parkway",
  "location": "Dallas, TX",
  "capacity": 5000
}
```

Example response:

```json
{
  "warehouseId": 1,
  "name": "Main Distribution Center",
  "location": "100 Industrial Parkway",
  "capacity": 5000
}
```

Note: the current request DTO includes both `address` and `location`, but the service stores and returns the warehouse address as the response `location` field.

## Inventory Transaction Examples

Transactions require an existing `productId` and `warehouseId`.

### Purchase Inventory

`PURCHASE` increases the product's current stock.

```http
POST /transactions
Content-Type: application/json
```

```json
{
  "productId": 1,
  "warehouseId": 1,
  "transactionQuantity": 25,
  "transactionType": "PURCHASE"
}
```

Example response:

```json
{
  "transactionId": 1,
  "productId": 1,
  "productName": "Vengeance 32GB DDR5 RAM",
  "warehouseId": 1,
  "warehouseName": "Main Distribution Center",
  "transactionQuantity": 25,
  "transactionType": "PURCHASE",
  "transactionDate": "2026-08-18T16:30:00"
}
```

If the product started with `currentStock` of `50`, this transaction updates it to `75`.

### Sell Inventory

`SALE` decreases the product's current stock. If the sale quantity is greater than the current stock, the service throws an insufficient inventory error.

```json
{
  "productId": 1,
  "warehouseId": 1,
  "transactionQuantity": 10,
  "transactionType": "SALE"
}
```

If the product has `currentStock` of `75`, this transaction updates it to `65`.

### Return Inventory

`RETURN` increases the product's current stock.

```json
{
  "productId": 1,
  "warehouseId": 1,
  "transactionQuantity": 5,
  "transactionType": "RETURN"
}
```

If the product has `currentStock` of `65`, this transaction updates it to `70`.

### Adjust Inventory

`ADJUSTMENT` sets the product's current stock to the transaction quantity.

```json
{
  "productId": 1,
  "warehouseId": 1,
  "transactionQuantity": 100,
  "transactionType": "ADJUSTMENT"
}
```

This transaction sets `currentStock` to `100`.

### Get Transactions For A Product

```http
GET /transactions/products/1
```

Example response:

```json
[
  {
    "transactionId": 1,
    "productId": 1,
    "productName": "Vengeance 32GB DDR5 RAM",
    "warehouseId": 1,
    "warehouseName": "Main Distribution Center",
    "transactionQuantity": 25,
    "transactionType": "PURCHASE",
    "transactionDate": "2026-08-18T16:30:00"
  }
]
```

## Validation

The request DTOs use Jakarta Bean Validation annotations:

- Required string fields use `@NotBlank`.
- Required IDs and enum values use `@NotNull`.
- Numeric inventory quantities and capacities use `@Min`.
- Transaction quantity must be at least `1`.

## Local Setup

### Prerequisites

- Java 21
- Maven 3.9 or the included Maven wrapper
- PostgreSQL
- Docker, optional for containerized local runs
- Postman, optional for manual API testing

### Database

For local development, create a PostgreSQL database. The local profile defaults to:

```text
jdbc:postgresql://localhost:5432/pracdb
```

The local profile also defaults the database username to:

```text
postgres
```

Set the database password with the `DB_PASSWORD` environment variable.

## Environment Variables

| Variable | Required | Description | Example |
| --- | --- | --- | --- |
| `SPRING_PROFILES_ACTIVE` | Recommended | Active Spring profile | `local`, `prod`, `test` |
| `PORT` | No | HTTP server port. Defaults to `8080` | `8080` |
| `DB_URL` | Yes outside local defaults | PostgreSQL JDBC URL | `jdbc:postgresql://localhost:5432/pracdb` |
| `DB_USERNAME` | Yes outside local defaults | PostgreSQL username | `postgres` |
| `DB_PASSWORD` | Yes | PostgreSQL password | `your-password` |
| `DDL_AUTO` | No | Hibernate schema mode. Defaults to `update` | `update` |
| `SHOW_SQL` | No | Enables SQL logging when set to `true` | `false` |
| `FORMAT_SQL` | No | Formats SQL logs when set to `true` | `false` |

Reference values are provided in `.env.example`. Real credentials should not be committed to source control.

## Configuration Files

| File | Purpose |
| --- | --- |
| `src/main/resources/application.properties` | Shared application settings and environment-variable based database configuration |
| `src/main/resources/application-local.properties` | Local PostgreSQL defaults and SQL logging for development |
| `src/main/resources/application-prod.properties` | Production profile settings with SQL logging disabled |
| `src/test/resources/application-test.properties` | Test profile using an in-memory H2 database |

## Run Locally

Using Maven:

```powershell
$env:SPRING_PROFILES_ACTIVE="local"
$env:DB_PASSWORD="your-local-postgres-password"
mvn spring-boot:run
```

Using the Maven wrapper on Windows:

```powershell
$env:SPRING_PROFILES_ACTIVE="local"
$env:DB_PASSWORD="your-local-postgres-password"
.\mvnw.cmd spring-boot:run
```

The API will be available at:

```text
http://localhost:8080
```

Health check:

```text
GET http://localhost:8080/actuator/health
```

## Run With Docker

Build the image:

```powershell
docker build -t inventory-api .
```

Run the container against a PostgreSQL database:

```powershell
docker run --rm -p 8080:8080 `
  -e SPRING_PROFILES_ACTIVE=prod `
  -e DB_URL="jdbc:postgresql://host.docker.internal:5432/pracdb" `
  -e DB_USERNAME="postgres" `
  -e DB_PASSWORD="your-password" `
  inventory-api
```

The `host.docker.internal` value is for local Docker runs. In AWS, `DB_URL` should point to the deployed PostgreSQL database endpoint.

## Testing

### Automated Tests

The project includes a Spring Boot context test:

```text
src/test/java/com/cam/inventory_api/InventoryApiApplicationTests.java
```

The test profile uses H2:

```text
src/test/resources/application-test.properties
```

Run automated tests with:

```powershell
mvn test
```

### Manual Postman Testing

The API has been manually tested with Postman for the main local workflow:

1. Create a category.
2. Create a supplier.
3. Create a product using the category and supplier IDs.
4. Create a warehouse.
5. Create inventory transactions using the product and warehouse IDs.
6. Verify transaction business rules for `PURCHASE`, `SALE`, `RETURN`, `ADJUSTMENT`, and insufficient inventory.

No Postman collection file is currently included in the repository.

## Current Deployment Readiness

The project is partially prepared for deployment:

- Runtime database values are environment-variable based.
- A production profile exists.
- SQL logging is disabled by default.
- A health endpoint is available at `/actuator/health`.
- A Dockerfile is present for container builds.
- `.dockerignore` excludes unnecessary local files from Docker builds.

Deployment infrastructure has not been created in this repository. There are currently no Terraform, CloudFormation, AWS CDK, ECS task definition, GitHub Actions deployment workflow, or live deployment configuration files.

## Planned AWS Deployment

AWS deployment has not been completed yet. A planned deployment path is:

1. Create an Amazon RDS PostgreSQL database.
2. Build the Docker image.
3. Push the image to Amazon ECR.
4. Run the container with Amazon ECS Fargate.
5. Store database credentials using ECS secrets or AWS Secrets Manager.
6. Configure networking so the ECS service can reach RDS.
7. Expose the API through an Application Load Balancer.
8. Use `/actuator/health` as the load balancer health check path.
9. Run the existing Postman workflow against the deployed API URL.

Planned ECS environment values:

```text
SPRING_PROFILES_ACTIVE=prod
PORT=8080
DB_URL=jdbc:postgresql://<rds-endpoint>:5432/<database-name>
DB_USERNAME=<database-user>
DB_PASSWORD=<database-password>
DDL_AUTO=update
```

## Future Improvements

- Add a global exception handler for consistent API error responses.
- Replace generic `RuntimeException` usage with domain-specific exceptions.
- Add unit and integration tests for service-layer business rules.
- Add a committed Postman collection for repeatable API testing.
- Add OpenAPI/Swagger documentation.
- Add database migrations with Flyway or Liquibase.
- Add authentication and authorization if user management becomes part of the API.
- Add CI checks for build and tests.
- Add AWS infrastructure-as-code for repeatable deployment.
- Review and refine product response mapping and warehouse request/response naming for consistency.
