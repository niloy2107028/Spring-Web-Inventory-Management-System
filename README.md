# Inventory Management System

## 1. Project Overview

### What this project does

This is a **Spring Boot web application** for managing inventory and sales in a multi-shop organization setup.

It supports:

- Organization admins
- Shop managers
- Employees
- Customers (limited buyer demo flow)

### The problem it solves

It helps businesses track:

- Products and stock levels
- Sales and invoices
- Categories, suppliers, customers
- Shops and staff assignments
- Audit logs and reports

### System type

This is a **monolithic MVC web application**:

- Not a microservices system
- Not a pure REST API backend
- Server-side rendered HTML using Thymeleaf templates

### Main features

- User registration and login (Spring Security form login)
- Role-based authorization (admin/manager/employee/customer)
- Product CRUD with stock adjustment history
- Sales creation with stock validation and invoice page
- Reports (sales, inventory, seller activity)
- Shop and organization management
- Audit logging for key actions

---

## 2. Technology Stack

### Core framework

- **Spring Boot 3.2.3**
  - Why: auto-configuration and fast production-ready setup for Java web apps.

### Web

- **spring-boot-starter-web**
  - Why: MVC controllers, request mapping, view rendering support.

### Views

- **spring-boot-starter-thymeleaf**
  - Why: server-side HTML templates in `src/main/resources/templates`.
- **thymeleaf-extras-springsecurity6**
  - Why: show/hide UI elements based on roles directly in templates.

### Security

- **spring-boot-starter-security**
  - Why: authentication, authorization, login/logout, CSRF protection.
- **Session-based auth (JSESSIONID)**
  - Why: simpler browser login model for MVC apps.
- **No JWT in this project**
  - Authentication is form login + HTTP session, not token-based JWT.

### Data layer

- **spring-boot-starter-data-jpa**
  - Why: repository abstraction and ORM integration.
- **Hibernate (via JPA)**
  - Why: entity mapping and schema management.
- **PostgreSQL (runtime)**
  - Why: production/development relational database.
- **H2 (test scope)**
  - Why: fast in-memory database for tests.

### Validation

- **spring-boot-starter-validation**
  - Why: `@Valid`, `@NotBlank`, `@Min`, `@Email` checks on DTOs/entities.

### Dev and build

- **Maven**
  - Why: dependency management and build lifecycle.
- **spring-boot-maven-plugin**
  - Why: package and run Spring Boot application.
- **Lombok**
  - Why: reduce boilerplate (`@Getter`, `@Setter`, `@Builder`, etc.).
- **DevTools**
  - Why: development convenience (hot reload-like workflow).

### Testing

- **spring-boot-starter-test**
  - Why: JUnit + Spring test ecosystem.
- **spring-security-test**
  - Why: easier security-aware tests.

### Containerization

- **Docker (multi-stage Dockerfile)**
  - Why: consistent build/runtime across machines.
- **Docker Compose**
  - Why: run app + PostgreSQL together with one command.

---

## 3. Project Folder Structure

```text
archive/
|-- src/
|   |-- main/
|   |   |-- java/com/inventory/
|   |   |   |-- config/
|   |   |   |-- controller/
|   |   |   |-- dto/
|   |   |   |-- exception/
|   |   |   |-- model/
|   |   |   |-- repository/
|   |   |   |-- security/
|   |   |   |-- service/
|   |   |   \-- InventoryApplication.java
|   |   \-- resources/
|   |       |-- application.properties
|   |       |-- data.sql
|   |       \-- templates/
|   \-- test/
|       |-- java/com/inventory/
|       \-- resources/application-test.properties
|-- scripts/reset_db.sql
|-- pom.xml
|-- Dockerfile
|-- docker-compose.yml
|-- .env.example
\-- .github/workflows/ci.yml
```

### Folder responsibilities

- `config/`
  - Application configuration classes.
  - Used to configure security, authentication, filters, and other system settings.

- `controller/`
  - Handles HTTP requests from the frontend.
  - Receives requests, calls services, and returns responses or views.

- `service/`
  - Contains the main business logic of the application.
  - Performs validation, processes operations (sales, stock updates), and applies rules.

- `repository/`
  - Database access layer using Spring Data JPA.
  - Responsible for saving, fetching, updating, and deleting data.

- `model/`
  - Defines JPA entities that represent database tables.
  - Contains relationships between entities.

- `dto/`
  - Data Transfer Objects used to receive and validate input data.
  - Commonly used for forms such as register, login, or sale requests.

- `security/`
  - Handles authentication and authorization.
  - Loads users from the database and manages roles/permissions.
- `exception/`
  - Custom exceptions and global MVC error handling.
- `resources/templates/`
  - Thymeleaf HTML views for pages and forms.
- `resources/application.properties`
  - Main app configuration.
- `resources/data.sql`
  - Seed data (roles, sample customer account, categories).
- `scripts/reset_db.sql`
  - Helper SQL to wipe and recreate `public` schema.
- `src/test/`
  - Test classes and test profile configuration.

---

## 4. Application Architecture

### Pattern used

- **Layered Architecture**
- **Spring MVC pattern**

### Layer flow

`Controller -> Service -> Repository -> Database`

### How layers interact

- Controller receives HTTP request and validated form data.
- Service enforces business rules and role constraints.
- Repository executes queries.
- Database stores and returns persistent data.
- Service returns result to controller.
- Controller returns Thymeleaf view/redirect response.

### Architecture diagram

```mermaid
flowchart LR
    A[Browser Client] --> B[Controller Layer]
    B --> C[Service Layer]
    C --> D[Repository Layer]
    D --> E[(PostgreSQL)]
    C --> F[Security Checks + Role Rules]
    B --> G[Thymeleaf Templates]
```

---

## 5. Database Design

Schema is generated from JPA entities (`ddl-auto=update`) plus seed SQL.

### Main tables and columns

#### organizations

- `id` (PK)
- `name`
- `created_at`

#### shops

- `id` (PK)
- `name`
- `organization_id` (FK -> organizations.id)
- `manager_id` (FK -> users.id)
- `created_at`

#### users

- `id` (PK)
- `username`
- `email` (unique)
- `password` (BCrypt hash)
- `is_manager`
- `active`
- `created_at`
- `organization_id` (FK -> organizations.id)
- `shop_id` (FK -> shops.id)

#### roles

- `id` (PK)
- `name` (unique)

#### user_roles (join table)

- `user_id` (FK -> users.id)
- `role_id` (FK -> roles.id)

#### categories

- `id` (PK)
- `name` (unique)
- `description`

#### suppliers

- `id` (PK)
- `name`
- `phone`
- `email`
- `address`

#### products

- `id` (PK)
- `name`
- `description`
- `price`
- `stock_quantity`
- `low_stock_threshold`
- `active`
- `created_at`
- `category_id` (FK -> categories.id)
- `supplier_id` (FK -> suppliers.id)
- `seller_id` (FK -> users.id)
- `shop_id` (FK -> shops.id)

#### sales

- `id` (PK)
- `seller_id` (FK -> users.id)
- `customer_id` (FK -> customers.id)
- `shop_id` (FK -> shops.id)
- `total_amount`
- `created_at`

#### sale_items

- `id` (PK)
- `sale_id` (FK -> sales.id)
- `product_id` (FK -> products.id)
- `quantity`
- `price`
- `subtotal`

#### stock_transactions

- `id` (PK)
- `product_id` (FK -> products.id)
- `quantity` (can be positive/negative)
- `type` (SALE/RESTOCK/INCREASE/DECREASE)
- `reason`
- `shop_id` (FK -> shops.id)
- `created_at`

#### customers

- `id` (PK)
- `name`
- `phone`
- `email`
- `address`
- `created_at`

#### audit_logs

- `id` (PK)
- `user_email`
- `action`
- `entity_type`
- `entity_id`
- `organization_id`
- `shop_id`
- `details`
- `created_at`

#### shop_employees

- `id` (PK)
- `user_id` (FK -> users.id)
- `shop_id` (FK -> shops.id)
- `assigned_at`
- unique (`user_id`, `shop_id`)

#### shop_managers

- `id` (PK)
- `user_id` (FK -> users.id)
- `shop_id` (FK -> shops.id)
- `assigned_at`
- unique (`user_id`, `shop_id`)

### Relationship types used

- `Organization 1:N Shop`
- `Organization 1:N User`
- `User N:M Role` via `user_roles`
- `Shop 1:N Product`
- `Shop 1:N Sale`
- `Sale 1:N SaleItem`
- `Product N:1 Category`
- `Product N:1 Supplier`
- `Product N:1 User (seller)`
- `Sale N:1 User (seller)`
- `Sale N:1 Customer`
- `StockTransaction N:1 Product`
- `StockTransaction N:1 Shop`

### ER diagram (logical)

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ SHOPS : has
    ORGANIZATIONS ||--o{ USERS : has
    USERS ||--o{ USER_ROLES : mapped
    ROLES ||--o{ USER_ROLES : mapped
    SHOPS ||--o{ PRODUCTS : contains
    SHOPS ||--o{ SALES : records
    SALES ||--|{ SALE_ITEMS : includes
    PRODUCTS ||--o{ SALE_ITEMS : sold_as
    CATEGORIES ||--o{ PRODUCTS : classifies
    SUPPLIERS ||--o{ PRODUCTS : supplies
    USERS ||--o{ SALES : creates
    CUSTOMERS ||--o{ SALES : buys
    PRODUCTS ||--o{ STOCK_TRANSACTIONS : tracks
    SHOPS ||--o{ STOCK_TRANSACTIONS : at
```

---

## 6. Authentication System

### Authentication type detected

- **Session-based authentication** with Spring Security form login.
- **No JWT token generation** in this codebase.

### Login flow (actual)

1. User opens `/auth/login`.
2. User submits email + password to `/auth/login`.
3. Spring Security uses `DaoAuthenticationProvider`.
4. `CustomUserDetailsService.loadUserByUsername(email)` fetches user by email.
5. Password is verified using `BCryptPasswordEncoder`.
6. On success, Spring creates authenticated session (`JSESSIONID`) and redirects to `/dashboard`.
7. On failure, redirects to `/auth/login?error=true`.

### Registration flow

1. User opens `/auth/register`.
2. `RegisterRequest` is validated.
3. `UserService.register` checks duplicate email.
4. Password is encoded with BCrypt.
5. User is assigned role `ROLE_ORGANIZATION_ADMIN` and a default organization is created.
6. Redirect to login page.

### Auth flow diagram

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant C as Spring Security
    participant S as CustomUserDetailsService
    participant DB as Database

    U->>B: Submit login form (email, password)
    B->>C: POST /auth/login
    C->>S: loadUserByUsername(email)
    S->>DB: find user + roles
    DB-->>S: user record
    S-->>C: UserDetails
    C->>C: BCrypt password check
    C-->>B: Set JSESSIONID + redirect /dashboard
```

---

## 7. Authorization System

### Roles

- `ROLE_ORGANIZATION_ADMIN`
- `ROLE_SHOP_MANAGER`
- `ROLE_EMPLOYEE`
- `ROLE_CUSTOMER`

### Where configured

- URL authorization rules in `SecurityConfig.securityFilterChain(...)`.
- Method-level checks with `@PreAuthorize` in controllers.

### Endpoint protection examples

- `/admin/logs` -> organization admin only.
- `/admin/**` -> shop manager or organization admin.
- `/organizations/**` -> organization admin only.
- `/shops/**`, `/reports/**` -> shop manager or organization admin.
- `/sales/**` -> employee/manager/org-admin.
- `/catalog/**` -> employee/manager/org-admin/customer.

### Important note

`CustomerController` uses `@PreAuthorize("hasAnyRole('SELLER','ADMIN')")`, while `SecurityConfig` expects shop/org roles for `/customers/**`. This is inconsistent and worth refactoring.

---

## 8. API Endpoints

This project is mainly MVC (HTML views + redirects), not JSON REST.

### Authentication

- `GET /auth/login`
  - Description: login page
  - Request body: none
  - Response: `auth/login` HTML view
- `GET /auth/register`
  - Description: registration page
  - Request body: none
  - Response: `auth/register` HTML view
- `POST /auth/register`
  - Description: register organization admin account
  - Request body (form): `username`, `email`, `password`, `confirmPassword`
  - Response: redirect to `/auth/login` or return register view with errors
- `POST /auth/login` (Spring Security)
  - Description: authenticate user
  - Request body (form): `email`, `password`, `_csrf`
  - Response: redirect `/dashboard` or `/auth/login?error=true`
- `POST /auth/logout` (Spring Security)
  - Description: logout and clear session
  - Response: redirect `/auth/login?logout=true`

### Dashboard

- `GET /`
- `GET /dashboard`
  - Description: role-aware dashboard
  - Response: dashboard view or redirect to `/catalog` for catalog-only roles

### Admin

- `GET /admin/users`
- `GET /admin/users/new`
- `POST /admin/users/new`
- `GET /admin/users/{id}/edit`
- `POST /admin/users/{id}/edit`
- `POST /admin/users/{id}/toggle`
- `POST /admin/users/{id}/reset-password`
- `GET /admin/logs`

### Organizations

- `GET /organizations`
- `GET /organizations/new`
- `POST /organizations`
- `GET /organizations/{id}/edit`
- `POST /organizations/{id}/edit`
- `POST /organizations/{id}/delete`

### Shops

- `GET /shops`
- `GET /shops/new`
- `POST /shops`
- `GET /shops/{id}/edit`
- `POST /shops/{id}/edit`
- `POST /shops/{id}/delete`
- `POST /shops/{shopId}/assign-manager/{userId}`
- `POST /shops/{shopId}/assign-employee/{userId}`
- `GET /shops/{id}/employees`

### Products

- `GET /products`
- `GET /products/new`
- `POST /products`
- `GET /products/{id}/edit`
- `PUT /products/{id}`
- `DELETE /products/{id}`
- `GET /products/{id}/stock`
- `PATCH /products/{id}/stock`

### Sales

- `GET /sales`
- `GET /sales/new`
- `POST /sales`
- `GET /sales/{id}`
- `GET /sales/{id}/invoice`

### Categories

- `GET /categories`
- `GET /categories/new`
- `POST /categories`
- `GET /categories/{id}/edit`
- `PUT /categories/{id}`
- `DELETE /categories/{id}`

### Suppliers

- `GET /suppliers`
- `GET /suppliers/new`
- `POST /suppliers`
- `GET /suppliers/{id}/edit`
- `PUT /suppliers/{id}`
- `DELETE /suppliers/{id}`

### Customers

- `GET /customers`
- `GET /customers/new`
- `POST /customers`
- `GET /customers/{id}/edit`
- `PUT /customers/{id}`
- `DELETE /customers/{id}`

### Catalog + Buyer

- `GET /catalog`
- `GET /buyer/catalog` (redirects to `/catalog`)
- `GET /buyer/purchase/new` (redirects to `/catalog`)
- `POST /buyer/purchase` (demo-disabled)
- `GET /buyer/orders` (redirects to `/catalog`)
- `GET /buyer/orders/{id}` (redirects to `/catalog`)

### Reports

- `GET /reports/sales`
- `GET /reports/inventory`
- `GET /reports/seller-activity`

---

## 9. Environment Configuration

### `application.properties`

- `server.port=8080`
- PostgreSQL datasource defaults:
  - `spring.datasource.url=jdbc:postgresql://localhost:5432/inventory_db`
  - `spring.datasource.username=${DB_USERNAME:postgres}`
  - `spring.datasource.password=${DB_PASSWORD:password}`
- Hibernate:
  - `spring.jpa.hibernate.ddl-auto=update`
  - SQL show/format enabled
- Seed data:
  - `spring.sql.init.mode=always`
  - `spring.jpa.defer-datasource-initialization=true`
- Security logging level
- Hidden HTTP method filter enabled (`PUT`, `DELETE`, `PATCH` from forms)

### `application-test.properties`

- Uses in-memory H2 for tests
- `ddl-auto=create-drop`
- SQL init disabled (`spring.sql.init.mode=never`)

### `.env.example`

Defines Docker/compose environment variables:

- `DB_NAME`
- `DB_USERNAME`
- `DB_PASSWORD`

### Spring profiles

- No explicit custom profile files for dev/prod.
- Test profile used in tests via `@ActiveProfiles("test")`.

---

## 10. Docker Setup

### Dockerfile (multi-stage)

1. **Builder stage** (`maven:3.9-eclipse-temurin-17`)
   - Downloads dependencies
   - Builds jar with `mvn clean package -DskipTests`
2. **Runtime stage** (`eclipse-temurin:17-jre`)
   - Copies built jar
   - Runs as non-root user (`appuser`)
   - Exposes port `8080`

### docker-compose.yml

- `db` service
  - image: `postgres:16`
  - host port `5490` -> container `5432`
  - named volume `pgdata` for persistence
  - healthcheck with `pg_isready`
- `app` service
  - builds current project
  - host port `8095` -> container `8080`
  - datasource points to compose service name `db`
  - starts after DB is healthy

### Commands

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f app
docker compose down
```

Open app at `http://localhost:8095`.

---

## 11. Running the Project Locally

### Prerequisites

- JDK 17+ (project built for Java 17)
- Maven installed (`mvn` available)
- PostgreSQL running on localhost:5432

### Steps

1. Clone repository

```bash
git clone <your-repo-url>
cd Inventory_Themed_Software_Project
```

2. Configure DB credentials

- Update environment variables or `application.properties` values.

3. Build and test

```bash
mvn clean install
```

4. Run application

```bash
mvn spring-boot:run
```

5. Open in browser

- `http://localhost:8080`

### If you do not have Maven

Use Docker path instead (recommended for beginners):

```bash
docker compose up -d --build
```

---

## 12. Git and Branch Workflow

### Detected branches

- Local: `main`, `arpita`
- Remote: `origin/main`, `origin/arpita`

### Suggested workflow for you

1. Keep `main` stable.
2. Create feature branch for each change.
3. Commit small, focused changes.
4. Push branch and open PR.

### Common commands

```bash
git clone <repo-url>
git checkout -b feature/readme-improvements
git pull origin main
git add .
git commit -m "docs: improve architecture guide"
git push -u origin feature/readme-improvements
```

---

## 13. Dependency Explanation (`pom.xml`)

- `spring-boot-starter-web`
  - MVC controllers and web stack.
- `spring-boot-starter-data-jpa`
  - JPA repositories and Hibernate integration.
- `spring-boot-starter-security`
  - Authentication and authorization.
- `spring-boot-starter-thymeleaf`
  - Server-side HTML rendering.
- `thymeleaf-extras-springsecurity6`
  - Security-aware template tags.
- `spring-boot-starter-validation`
  - Bean validation for DTO/entity inputs.
- `org.postgresql:postgresql` (runtime)
  - PostgreSQL JDBC driver.
- `org.projectlombok:lombok`
  - Boilerplate reduction.
- `spring-boot-devtools` (runtime, optional)
  - Developer productivity.
- `com.h2database:h2` (test)
  - In-memory DB for tests.
- `spring-boot-starter-test` (test)
  - Test framework bundle.
- `spring-security-test` (test)
  - Security test helpers.

---

## 14. Request Lifecycle

Typical lifecycle for this app:

1. Browser sends HTTP request.
2. Spring Security filters run first.
3. If authenticated/authorized, request reaches controller.
4. Controller validates input (`@Valid` + `BindingResult`).
5. Controller calls service method.
6. Service enforces domain rules.
7. Repository executes DB query/update.
8. Service returns result.
9. Controller returns view name or redirect.
10. Thymeleaf renders HTML response.

---

## 15. Error Handling

### Global exception handling

`GlobalExceptionHandler` handles:

- `ResourceNotFoundException` -> error view with 404 code
- `InsufficientStockException` -> error view with 400 code
- `DuplicateEmailException` -> error view with 400 code
- generic `Exception` -> error view with 500 code

### Custom exceptions

- `ResourceNotFoundException`
- `DuplicateEmailException`
- `InsufficientStockException`

### Validation errors

- DTO/entity validation annotations enforce input constraints.
- Controllers check `BindingResult` and return form view with errors.

---

## 16. Security Best Practices Used

Implemented:

- Password hashing via **BCrypt**
- Role-based access control at URL and method levels
- CSRF protection enabled by default for form submissions
- Session invalidation + cookie cleanup on logout
- Non-root Docker runtime user (`appuser`)

Not implemented (important for production planning):

- JWT token auth
- refresh token flow
- rate limiting / brute force protection
- advanced security headers customization

---

## 17. Full System Flow (Real Example)

### Example: Registration -> Login -> Create Sale

1. User submits registration form at `/auth/register`.
2. `UserService.register` creates organization + user with `ROLE_ORGANIZATION_ADMIN`.
3. User logs in via `/auth/login`.
4. Security authenticates with email/password and creates session.
5. User opens `/sales/new`.
6. Controller fetches role-filtered sellable products.
7. User submits sale.
8. `SaleService.createSale` validates role, shop scope, and stock.
9. `SaleRepository.save` persists sale + items.
10. `ProductService.adjustStock` decreases stock and records stock transaction.
11. Audit log is written asynchronously.
12. User is redirected to `/sales/{id}/invoice`.

---

## 18. Important Commands Cheat Sheet

### Maven

```bash
mvn clean
mvn test
mvn clean verify
mvn spring-boot:run
mvn clean package
```

### Docker

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f app
docker compose down
```

### Git

```bash
git status
git branch --all
git checkout <branch>
git pull origin main
git add .
git commit -m "message"
git push
```

### Database reset (careful)

- Run `scripts/reset_db.sql` against your PostgreSQL database.
- Restart app to let Hibernate recreate schema and rerun `data.sql`.

---

## 19. Learning Notes (Key Spring Concepts in This Project)

- `@Controller` for MVC page endpoints.
- `@Service` for business logic.
- `JpaRepository` for data access without boilerplate SQL.
- Entity mapping with JPA annotations (`@ManyToOne`, `@OneToMany`, `@ManyToMany`).
- Spring Security filter chain for auth rules.
- Method-level security with `@PreAuthorize`.
- Form binding with `@ModelAttribute`.
- Validation with `@Valid` and constraint annotations.
- Global exception handling with `@ControllerAdvice`.
- Async execution (`@EnableAsync`, `@Async`) for audit logging.

---

## 20. Summary

This project is a **Spring Boot monolithic inventory and sales management web app** with:

- MVC server-rendered UI (Thymeleaf)
- Role-based access control
- Session-based authentication
- JPA/Hibernate persistence with PostgreSQL
- Dockerized deployment
