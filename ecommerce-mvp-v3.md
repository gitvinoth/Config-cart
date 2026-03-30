# ConfigCart — Config-Driven Open Source E-Commerce Platform
### MVP Architecture & Project Blueprint — v3 (Angular + Java + Polyrepo)

---

## Table of Contents

1. [Project Vision & Goal](#1-project-vision--goal)
2. [Architecture Philosophy — Tool Agnostic by Design](#2-architecture-philosophy--tool-agnostic-by-design)
3. [MVP Scope & Boundaries](#3-mvp-scope--boundaries)
4. [System Architecture Overview](#4-system-architecture-overview)
5. [Layer 1 — Backend (Java / Spring Boot)](#5-layer-1--backend-java--spring-boot)
6. [Layer 2 — Database Layer (Agnostic)](#6-layer-2--database-layer-agnostic)
7. [Layer 3 — Config-Driven Engine](#7-layer-3--config-driven-engine)
8. [Layer 4 — Web Frontend (Angular)](#8-layer-4--web-frontend-angular)
9. [Layer 5 — Mobile App (Flutter)](#9-layer-5--mobile-app-flutter)
10. [Layer 6 — Polyrepo Structure (4 Repos)](#10-layer-6--polyrepo-structure-4-repos)
11. [Layer 7 — DevOps & Deployment](#11-layer-7--devops--deployment)
12. [Swap Guide — Replacing Any Layer](#12-swap-guide--replacing-any-layer)
13. [MVP Feature Checklist](#13-mvp-feature-checklist)
14. [Tech Stack Summary](#14-tech-stack-summary)
15. [MVP Milestones & Timeline](#15-mvp-milestones--timeline)

---

## 1. Project Vision & Goal

### The Problem

Most e-commerce platforms today are either:
- **Too rigid** — tightly coupled to a single business model, branding, or workflow.
- **Too expensive** — proprietary SaaS platforms that lock you in (Shopify, BigCommerce).
- **Too complex to customize** — open-source platforms (Magento, WooCommerce) that require heavy engineering per client.

### The Vision

**ConfigCart** is a fully open-source, cloud-native e-commerce platform built from the ground up with a single guiding principle:

> *"Write once. Configure for anyone. Swap anything."*

The platform is engineered so that:
1. Its **core business logic** remains unchanged across all clients — only configuration changes.
2. Its **infrastructure components** (database, cache, message broker, storage) are swappable via dependency injection and interface contracts — no application code changes needed.

This means:
- A **grocery store** gets bulk-quantity ordering, weight-based pricing, delivery slots — via config.
- A **fashion brand** gets size/color variants, lookbooks, and style filters — via config.
- A team running **PostgreSQL today** can switch to **MySQL tomorrow** by changing one property — no application code changes.
- A team running **Redis** can switch to **Hazelcast** or **Caffeine** — same story.

No forking. No re-engineering. Just configuration and wiring.

### What We Are Building

| Surface | Technology | Purpose |
|---|---|---|
| Web Application | Angular 17+ | SPA storefront + admin dashboard |
| Mobile App | Flutter 3.x | Android + iOS native experience |
| Backend API | Java 21 + Spring Boot 3.x | REST API, business logic, config engine |
| Database | Pluggable via Spring Data | PostgreSQL / MySQL / any JDBC-compatible |
| Cache | Pluggable via Spring Cache | Redis / Caffeine / Hazelcast |
| Storage | Pluggable via abstraction | Cloudinary / S3 / local filesystem |

---

## 2. Architecture Philosophy — Tool Agnostic by Design

This is the most important section of this document. Every design decision flows from these principles.

### 2.1 The Ports & Adapters Pattern (Hexagonal Architecture)

The backend is built on **Hexagonal Architecture** (also called Ports & Adapters). The idea is simple:

```
┌─────────────────────────────────────────────────────┐
│                 APPLICATION CORE                    │
│                                                     │
│   Domain Models  ←→  Use Cases / Services          │
│                                                     │
│   "The business logic that never changes"           │
└────────────┬────────────────────────┬───────────────┘
             │ Port (interface)       │ Port (interface)
             ▼                       ▼
    ┌─────────────────┐     ┌─────────────────┐
    │ Driving Adapter │     │ Driven Adapter  │
    │  (REST, GraphQL │     │  (PostgreSQL,   │
    │   gRPC, CLI)    │     │  MySQL, Redis,  │
    │                 │     │  S3, Kafka...)  │
    └─────────────────┘     └─────────────────┘
```

**What this means in practice:**
- The `ProductService` (core) calls `ProductRepository` (a Java interface — the port).
- The actual implementation — `JpaProductRepository` or `MongoProductRepository` — is the **adapter**, wired in at startup via Spring's dependency injection.
- To swap databases: implement a new adapter. The service code is untouched.

### 2.2 Three Non-Negotiable Abstraction Layers

Every infrastructure concern has exactly one interface that the application core talks to:

| Concern | Interface (Port) | Default Adapter | Swap With |
|---|---|---|---|
| Data persistence | `ProductRepository`, `OrderRepository`, etc. | Spring Data JPA (PostgreSQL) | Spring Data JPA (MySQL), MongoDB, etc. |
| Caching | `CacheService` | Redis via Spring Cache | Caffeine (in-memory), Hazelcast |
| File/image storage | `StorageService` | Cloudinary HTTP client | AWS S3, GCS, local disk |
| Email | `NotificationService` | SMTP (JavaMail) | SendGrid, AWS SES |
| Payment | `PaymentGateway` | Mock implementation | Stripe, Razorpay, PayU |
| Config store | `TenantConfigRepository` | DB-backed JSON | File-based YAML, Consul, AWS AppConfig |

### 2.3 Configuration Over Code

Every swappable adapter is activated by **Spring profiles or application properties** — no code change required:

```yaml
# application.yml
configcart:
  database:
    provider: postgresql          # switch to: mysql, h2
  cache:
    provider: redis               # switch to: caffeine, none
  storage:
    provider: cloudinary          # switch to: s3, local
  payment:
    provider: mock                # switch to: stripe, razorpay
```

Spring reads the profile at startup and wires the correct adapter. The rest of the application is unaware of the switch.

### 2.4 API Contract Stability

The Angular web app and Flutter mobile app are pure **consumers of the REST API contract**. The API contract (URL structure, request/response shapes) is stable and versioned. This means:
- The backend can be entirely rewritten — the frontends don't change.
- Angular can be replaced with Vue or React — the backend doesn't change.
- Flutter can be replaced with React Native — same story.

---

## 3. MVP Scope & Boundaries

### ✅ In Scope for MVP

| Domain | Features |
|---|---|
| Auth | Register, Login, JWT sessions, Password reset |
| Product Catalog | CRUD, categories, images, variants, stock |
| Search & Filter | Full-text search, filter by category/price/attribute |
| Cart | Add/remove/update, persistent (guest + user), merge on login |
| Checkout | Address, delivery method, order summary |
| Payment | Mock gateway (plug-in interface ready for real gateways) |
| Orders | Place, history, basic status tracking |
| Admin | Manage products, orders, users via Angular admin panel |
| Config Engine | Tenant config schema, feature toggles, theme tokens |
| Web App | Fully functional Angular SPA storefront |
| Mobile App | Core Flutter screens — browse, cart, checkout |
| DevOps | Docker + GitHub Actions + Render/Fly.io/Vercel |

### ❌ Out of Scope for MVP

- Real payment gateway integration
- Multi-tenant DB isolation (schema-per-tenant)
- Reviews & Ratings module
- Coupon / Loyalty engine
- Event-driven messaging (Kafka / RabbitMQ)
- Push notifications (mobile)
- Analytics dashboard
- Marketplace / multi-vendor mode

---

## 4. System Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                          CLIENT SURFACES                             │
│                                                                      │
│   ┌──────────────────────────┐    ┌────────────────────────────┐    │
│   │   Angular Web App (SPA)  │    │   Flutter Mobile App       │    │
│   │   Vercel / Netlify       │    │   Android APK / iOS IPA    │    │
│   └────────────┬─────────────┘    └──────────────┬─────────────┘    │
└────────────────┼──────────────────────────────────┼─────────────────┘
                 │   HTTPS REST API v1               │
                 ▼                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│             BACKEND API — Java 21 / Spring Boot 3.x                 │
│                    (Render / Fly.io / Railway)                       │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    REST Controllers (Driving Adapters)        │   │
│  │   /auth   /products   /cart   /orders   /config   /admin     │   │
│  └───────────────────────────┬──────────────────────────────────┘   │
│                               │                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │               Application Core (Domain + Use Cases)          │   │
│  │   AuthService  ProductService  CartService  OrderService     │   │
│  │   ConfigService  InventoryService  AdminService              │   │
│  └──────┬───────────────────────────────────────────────────────┘   │
│         │ Ports (Java Interfaces)                                    │
│         ▼                                                            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              Driven Adapters (Pluggable)                     │   │
│  │                                                              │   │
│  │  ┌──────────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │   │
│  │  │  JPA / JDBC  │  │  Cache   │  │ Storage  │  │Payment │  │   │
│  │  │  (DB Adapter)│  │ Adapter  │  │ Adapter  │  │Adapter │  │   │
│  │  └──────┬───────┘  └────┬─────┘  └────┬─────┘  └────────┘  │   │
│  └─────────┼───────────────┼─────────────┼────────────────────┘    │
└────────────┼───────────────┼─────────────┼─────────────────────────┘
             ▼               ▼             ▼
   ┌──────────────┐  ┌─────────────┐  ┌──────────────────┐
   │  PostgreSQL  │  │ Redis /     │  │ Cloudinary /     │
   │  MySQL / H2  │  │ Caffeine    │  │ S3 / Local disk  │
   └──────────────┘  └─────────────┘  └──────────────────┘
```

### Key Decisions

| Decision | Choice | Reason |
|---|---|---|
| API style | REST JSON | Widely understood, mobile-friendly, simple versioning |
| Auth | JWT (Access + Refresh token) | Stateless, works for both web SPA and mobile |
| Architecture | Hexagonal (Ports & Adapters) | Database and infrastructure swappable |
| DB access | Spring Data JPA + Flyway | ORM with versioned migrations |
| Caching | Spring Cache abstraction | Provider-agnostic caching annotations |
| Monorepo | GitHub monorepo (no build tool monorepo) | Simpler for multi-language (Java + Dart + TypeScript) |
| Config | YAML + DB hybrid | Dev/CI via YAML, prod tenant config in DB |

---

## 5. Layer 1 — Backend (Java / Spring Boot)

### Technology Stack

| Component | Choice | Version |
|---|---|---|
| Language | Java | 21 LTS |
| Framework | Spring Boot | 3.3.x |
| Build Tool | Gradle (Kotlin DSL) | 8.x |
| ORM | Spring Data JPA + Hibernate | 6.x |
| DB Migration | Flyway | 10.x |
| Validation | Jakarta Bean Validation | 3.x |
| Auth | Spring Security + JJWT | Latest |
| Testing | JUnit 5 + Mockito + Testcontainers | Latest |
| API Docs | SpringDoc OpenAPI (Swagger UI) | 2.x |
| Logging | SLF4J + Logback | Built-in |

> **Why Gradle over Maven?** Gradle's Kotlin DSL is more expressive, faster (incremental builds), and easier to manage multi-module projects. Either works — the architecture is not tied to the build tool.

### 5.1 Module / Package Structure

```
com.configcart/
  ├── domain/                      ← Pure domain models (no Spring deps)
  │   ├── model/
  │   │   ├── Product.java
  │   │   ├── Order.java
  │   │   ├── User.java
  │   │   └── TenantConfig.java
  │   └── exception/
  │       ├── ProductNotFoundException.java
  │       └── InsufficientStockException.java
  │
  ├── port/                        ← Java interfaces (the Ports)
  │   ├── in/                      ← Driving ports (use case interfaces)
  │   │   ├── ProductUseCase.java
  │   │   ├── CartUseCase.java
  │   │   └── OrderUseCase.java
  │   └── out/                     ← Driven ports (repository/service interfaces)
  │       ├── ProductRepository.java
  │       ├── OrderRepository.java
  │       ├── CacheService.java
  │       ├── StorageService.java
  │       ├── PaymentGateway.java
  │       └── NotificationService.java
  │
  ├── application/                 ← Use case implementations (core business logic)
  │   ├── ProductService.java
  │   ├── CartService.java
  │   ├── OrderService.java
  │   ├── AuthService.java
  │   └── ConfigService.java
  │
  └── adapter/                     ← All adapters (pluggable infrastructure)
      ├── in/
      │   └── web/                 ← REST Controllers
      │       ├── ProductController.java
      │       ├── CartController.java
      │       ├── OrderController.java
      │       ├── AuthController.java
      │       └── ConfigController.java
      └── out/
          ├── persistence/         ← JPA adapter (default DB adapter)
          │   ├── JpaProductRepository.java
          │   ├── JpaOrderRepository.java
          │   └── entity/          ← JPA @Entity classes (separate from domain)
          ├── cache/
          │   ├── RedisCacheAdapter.java
          │   └── CaffeineCacheAdapter.java
          ├── storage/
          │   ├── CloudinaryStorageAdapter.java
          │   └── LocalStorageAdapter.java
          ├── payment/
          │   ├── MockPaymentAdapter.java
          │   └── StripePaymentAdapter.java  ← plug in later
          └── notification/
              └── SmtpNotificationAdapter.java
```

> **Note:** Domain models in `domain/model/` are **plain Java classes** — no `@Entity`, no Spring annotations. JPA entity classes live separately in `adapter/out/persistence/entity/`. A mapper converts between them. This means the domain is completely independent of the ORM.

### 5.2 API Endpoints

All endpoints are prefixed with `/api/v1`.

#### Auth (`/api/v1/auth`)

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/register` | Create new user | Public |
| POST | `/login` | Authenticate, return tokens | Public |
| POST | `/refresh` | Refresh access token | Public |
| POST | `/logout` | Invalidate refresh token | User |
| GET | `/me` | Get current user | User |
| POST | `/forgot-password` | Send reset email | Public |
| POST | `/reset-password` | Reset via token | Public |

#### Products (`/api/v1/products`)

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/` | List (paginated, filterable, sortable) | Public |
| GET | `/{id}` | Product detail | Public |
| GET | `/slug/{slug}` | Product by URL slug | Public |
| GET | `/search` | Full-text search + filters | Public |
| GET | `/categories` | All categories (tree) | Public |
| POST | `/` | Create product | Admin |
| PUT | `/{id}` | Update product | Admin |
| DELETE | `/{id}` | Soft delete | Admin |
| POST | `/{id}/images` | Upload images | Admin |

#### Cart (`/api/v1/cart`)

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/` | Get cart | Public (guest/user) |
| POST | `/items` | Add item | Public |
| PUT | `/items/{itemId}` | Update quantity | Public |
| DELETE | `/items/{itemId}` | Remove item | Public |
| DELETE | `/` | Clear cart | Public |
| POST | `/merge` | Merge guest cart on login | User |

#### Orders (`/api/v1/orders`)

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/` | Place order | User |
| GET | `/` | List user orders | User |
| GET | `/{id}` | Order detail | User |
| POST | `/{id}/cancel` | Cancel order | User |
| PUT | `/{id}/status` | Update status | Admin |

#### Config (`/api/v1/config`)

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/tenant` | Public tenant config | Public |
| PUT | `/tenant` | Update tenant config | Superadmin |
| GET | `/features` | Feature flag map | Public |

### 5.3 Standard API Response Envelope

All responses follow the same shape — no exceptions:

```json
// Success (single object)
{
  "success": true,
  "data": { ... },
  "timestamp": "2024-11-01T10:00:00Z"
}

// Success (paginated list)
{
  "success": true,
  "data": [ ... ],
  "meta": {
    "page": 1,
    "size": 20,
    "totalElements": 154,
    "totalPages": 8
  },
  "timestamp": "2024-11-01T10:00:00Z"
}

// Error
{
  "success": false,
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "Product with id 'abc123' does not exist.",
    "field": null
  },
  "timestamp": "2024-11-01T10:00:00Z"
}

// Validation error
{
  "success": false,
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Request validation failed.",
    "violations": [
      { "field": "email", "message": "must be a valid email address" },
      { "field": "password", "message": "must be at least 8 characters" }
    ]
  }
}
```

### 5.4 Security Architecture

```
JWT Access Token
  - Expiry: 15 minutes
  - Signed with RS256 (asymmetric) or HS256 (symmetric)
  - Claims: userId, email, role, tenantId

JWT Refresh Token
  - Expiry: 7 days
  - Stored server-side in cache (Redis/Caffeine)
  - Single-use rotation: each refresh issues a new pair
  - Invalidated on logout

Spring Security Filter Chain:
  Request → JwtAuthenticationFilter (extracts + validates token)
           → SecurityContextHolder (sets authenticated user)
           → @PreAuthorize on controller methods for RBAC
```

Roles: `CUSTOMER`, `ADMIN`, `SUPERADMIN`

### 5.5 Configuration Properties (application.yml)

```yaml
server:
  port: 8080

spring:
  application:
    name: configcart-api
  datasource:
    url: ${DATABASE_URL:jdbc:postgresql://localhost:5432/configcart}
    username: ${DATABASE_USER:admin}
    password: ${DATABASE_PASSWORD:secret}
    driver-class-name: org.postgresql.Driver   # swap for MySQL: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: validate   # Flyway manages schema — never let Hibernate auto-create
    show-sql: false
    open-in-view: false    # Always false — prevents lazy loading issues
  flyway:
    enabled: true
    locations: classpath:db/migration
  cache:
    type: ${CACHE_TYPE:redis}                  # redis | caffeine | none

configcart:
  jwt:
    access-secret: ${JWT_ACCESS_SECRET}
    refresh-secret: ${JWT_REFRESH_SECRET}
    access-expiry: 900      # 15 minutes in seconds
    refresh-expiry: 604800  # 7 days in seconds
  storage:
    provider: ${STORAGE_PROVIDER:cloudinary}   # cloudinary | s3 | local
  payment:
    provider: ${PAYMENT_PROVIDER:mock}          # mock | stripe | razorpay
  cors:
    allowed-origins: ${CORS_ORIGINS:http://localhost:4200}
```

### 5.6 Adapter Wiring (How Swapping Works)

```java
// The port (interface) — lives in core, knows nothing about implementations
public interface StorageService {
    String upload(byte[] fileBytes, String filename, String contentType);
    void delete(String fileUrl);
}

// Adapter 1: Cloudinary
@Component
@ConditionalOnProperty(name = "configcart.storage.provider", havingValue = "cloudinary")
public class CloudinaryStorageAdapter implements StorageService {
    // Cloudinary-specific implementation
}

// Adapter 2: AWS S3
@Component
@ConditionalOnProperty(name = "configcart.storage.provider", havingValue = "s3")
public class S3StorageAdapter implements StorageService {
    // S3-specific implementation
}

// Adapter 3: Local disk (for dev/testing)
@Component
@ConditionalOnProperty(name = "configcart.storage.provider", havingValue = "local", matchIfMissing = true)
public class LocalStorageAdapter implements StorageService {
    // Local filesystem implementation
}
```

Spring wires exactly one implementation based on the property. The `ProductService` just calls `storageService.upload(...)` — it never knows which adapter is active.

---

## 6. Layer 2 — Database Layer (Agnostic)

### Design Goal

The application should run against **any JDBC-compatible relational database** by changing one property and one Gradle dependency. The schema itself is identical across all supported databases.

### 6.1 Supported Databases

| Database | Use Case | Driver Dependency |
|---|---|---|
| PostgreSQL (default) | Production recommended | `postgresql` |
| MySQL 8 | Alternative production | `mysql-connector-j` |
| H2 (in-memory) | Unit tests, CI, local demo | `h2` (test scope) |
| MariaDB | Alternative if MySQL needed | `mariadb-java-client` |

Switching is a one-line change in `application.yml` (the URL + driver) and adding the JDBC driver dependency to `build.gradle.kts`.

### 6.2 Schema Design Principles

- **No DB-specific features** are used — no PostgreSQL-only types (JSONB is stored as TEXT with a converter), no MySQL-specific functions. SQL stays ANSI-compatible.
- **Exception:** Full-text search uses a `@Query` with native SQL that varies by DB. Two implementations exist behind a `SearchRepository` interface.
- **JSONB vs TEXT for config:** TenantConfig is stored as a `TEXT` column with a JPA `AttributeConverter` that serializes/deserializes to `TenantConfigDto`. Works on all databases. PostgreSQL users can manually alter the column to `jsonb` for query performance if desired.

### 6.3 Core Domain Schema

```sql
-- ─── Tenants ──────────────────────────────────────────────────────────
CREATE TABLE tenants (
    id          VARCHAR(36)   PRIMARY KEY,
    slug        VARCHAR(100)  UNIQUE NOT NULL,
    name        VARCHAR(255)  NOT NULL,
    domain      VARCHAR(255),
    config_json TEXT          NOT NULL,   -- stored as JSON string, all DBs
    is_active   BOOLEAN       DEFAULT TRUE,
    created_at  TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- ─── Users & Auth ─────────────────────────────────────────────────────
CREATE TABLE users (
    id           VARCHAR(36)  PRIMARY KEY,
    tenant_id    VARCHAR(36)  REFERENCES tenants(id),
    email        VARCHAR(255) UNIQUE NOT NULL,
    password     VARCHAR(255) NOT NULL,
    first_name   VARCHAR(100),
    last_name    VARCHAR(100),
    phone        VARCHAR(20),
    role         VARCHAR(20)  NOT NULL DEFAULT 'CUSTOMER',
    is_active    BOOLEAN      DEFAULT TRUE,
    created_at   TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at   TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE addresses (
    id          VARCHAR(36)  PRIMARY KEY,
    user_id     VARCHAR(36)  REFERENCES users(id) ON DELETE CASCADE,
    label       VARCHAR(50),
    line1       VARCHAR(255) NOT NULL,
    line2       VARCHAR(255),
    city        VARCHAR(100) NOT NULL,
    state       VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20)  NOT NULL,
    country     VARCHAR(10)  NOT NULL DEFAULT 'IN',
    is_default  BOOLEAN      DEFAULT FALSE
);

-- ─── Catalog ──────────────────────────────────────────────────────────
CREATE TABLE categories (
    id          VARCHAR(36)  PRIMARY KEY,
    tenant_id   VARCHAR(36)  REFERENCES tenants(id),
    parent_id   VARCHAR(36)  REFERENCES categories(id),
    name        VARCHAR(255) NOT NULL,
    slug        VARCHAR(255) UNIQUE NOT NULL,
    image_url   VARCHAR(500),
    sort_order  INT          DEFAULT 0,
    is_active   BOOLEAN      DEFAULT TRUE
);

CREATE TABLE products (
    id           VARCHAR(36)    PRIMARY KEY,
    tenant_id    VARCHAR(36)    REFERENCES tenants(id),
    category_id  VARCHAR(36)    REFERENCES categories(id),
    sku          VARCHAR(100)   UNIQUE NOT NULL,
    name         VARCHAR(500)   NOT NULL,
    slug         VARCHAR(500)   UNIQUE NOT NULL,
    description  TEXT,
    base_price   DECIMAL(12,2)  NOT NULL,
    sale_price   DECIMAL(12,2),
    currency     VARCHAR(5)     NOT NULL DEFAULT 'INR',
    is_featured  BOOLEAN        DEFAULT FALSE,
    is_active    BOOLEAN        DEFAULT TRUE,
    search_text  TEXT,          -- denormalized for full-text search (all DBs)
    created_at   TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at   TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE product_images (
    id          VARCHAR(36)  PRIMARY KEY,
    product_id  VARCHAR(36)  REFERENCES products(id) ON DELETE CASCADE,
    url         VARCHAR(500) NOT NULL,
    alt_text    VARCHAR(255),
    sort_order  INT          DEFAULT 0,
    is_primary  BOOLEAN      DEFAULT FALSE
);

CREATE TABLE product_variants (
    id           VARCHAR(36)   PRIMARY KEY,
    product_id   VARCHAR(36)   REFERENCES products(id) ON DELETE CASCADE,
    sku          VARCHAR(100)  UNIQUE,
    attributes   TEXT          NOT NULL,  -- JSON string: {"size":"M","color":"Red"}
    price        DECIMAL(12,2),
    stock        INT           NOT NULL DEFAULT 0,
    is_active    BOOLEAN       DEFAULT TRUE
);

-- ─── Orders ───────────────────────────────────────────────────────────
CREATE TABLE orders (
    id               VARCHAR(36)   PRIMARY KEY,
    tenant_id        VARCHAR(36)   REFERENCES tenants(id),
    user_id          VARCHAR(36)   REFERENCES users(id),
    order_number     VARCHAR(50)   UNIQUE NOT NULL,
    status           VARCHAR(30)   NOT NULL DEFAULT 'PENDING',
    subtotal         DECIMAL(12,2) NOT NULL,
    discount         DECIMAL(12,2) DEFAULT 0,
    shipping_cost    DECIMAL(12,2) DEFAULT 0,
    tax              DECIMAL(12,2) DEFAULT 0,
    total            DECIMAL(12,2) NOT NULL,
    shipping_address TEXT          NOT NULL,  -- JSON snapshot
    payment_method   VARCHAR(50),
    payment_status   VARCHAR(30)   NOT NULL DEFAULT 'PENDING',
    notes            TEXT,
    created_at       TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at       TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
    id          VARCHAR(36)   PRIMARY KEY,
    order_id    VARCHAR(36)   REFERENCES orders(id) ON DELETE CASCADE,
    product_id  VARCHAR(36)   NOT NULL,
    variant_id  VARCHAR(36),
    name        VARCHAR(500)  NOT NULL,   -- snapshot at time of order
    sku         VARCHAR(100)  NOT NULL,   -- snapshot
    price       DECIMAL(12,2) NOT NULL,  -- price at time of order
    quantity    INT           NOT NULL,
    subtotal    DECIMAL(12,2) NOT NULL
);

-- ─── Indexes ──────────────────────────────────────────────────────────
CREATE INDEX idx_products_tenant    ON products(tenant_id, is_active);
CREATE INDEX idx_products_category  ON products(category_id);
CREATE INDEX idx_products_search    ON products(search_text);  -- basic; DB-specific indexes in adapters
CREATE INDEX idx_orders_user        ON orders(user_id, created_at);
CREATE INDEX idx_orders_tenant      ON orders(tenant_id, status);
```

### 6.4 Flyway Migration Strategy

```
apps/api/src/main/resources/
  db/migration/
    V1__create_tenants.sql
    V2__create_users_and_addresses.sql
    V3__create_catalog.sql
    V4__create_orders.sql
    V5__seed_default_tenant.sql
    V6__add_search_indexes.sql
```

Flyway runs automatically on startup. Schema is always in sync with the codebase. Works identically on PostgreSQL, MySQL, H2.

### 6.5 Cache Layer (Provider-Agnostic)

Spring Cache abstraction means `@Cacheable`, `@CacheEvict`, `@CachePut` annotations in service classes — no cache-provider code in business logic:

```java
@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id")
    public ProductDto getById(String id) { ... }

    @CacheEvict(value = "products", key = "#id")
    public void update(String id, UpdateProductRequest req) { ... }
}
```

Cache providers activated by property:

```yaml
spring:
  cache:
    type: redis       # Uses Redis — needs Redis running
    # type: caffeine  # Uses in-memory — zero infrastructure
    # type: none      # Disables caching entirely
```

For local development or CI, use `caffeine` or `none` — no Redis needed. Switch to `redis` for production.

---

## 7. Layer 3 — Config-Driven Engine

### 7.1 Tenant Config Schema (JSON)

The entire behaviour of a storefront is described by one config object stored in the `tenants.config_json` column:

```json
{
  "tenant": {
    "id": "uuid",
    "slug": "fashion-hub",
    "name": "Fashion Hub",
    "locale": "en-IN",
    "currency": "INR",
    "timezone": "Asia/Kolkata"
  },

  "branding": {
    "logo": "https://cdn.example.com/logo.png",
    "primaryColor": "#E63946",
    "secondaryColor": "#1D3557",
    "fontFamily": "Inter",
    "tagline": "Wear the Change"
  },

  "features": {
    "search": true,
    "wishlist": false,
    "reviews": false,
    "coupons": false,
    "guestCheckout": true,
    "productComparison": false,
    "stockBadge": true,
    "saleTag": true,
    "multiLanguage": false
  },

  "catalog": {
    "variantTypes": ["size", "color"],
    "filterableAttributes": ["brand", "size", "color", "priceRange"],
    "sortOptions": ["newest", "price_asc", "price_desc", "popularity"],
    "productsPerPage": 24
  },

  "checkout": {
    "requirePhone": true,
    "requireGST": false,
    "deliveryMethods": [
      { "id": "standard", "label": "Standard Delivery", "days": "5-7", "price": 49 },
      { "id": "express",  "label": "Express Delivery",  "days": "1-2", "price": 149 },
      { "id": "free",     "label": "Free Delivery",     "days": "7-10","price": 0, "minOrder": 999 }
    ],
    "paymentMethods": ["mock", "cod"]
  },

  "homepage": {
    "heroBanners": [
      { "imageUrl": "...", "title": "New Arrivals", "ctaLabel": "Shop Now", "ctaLink": "/new" }
    ],
    "showFeaturedProducts": true,
    "showCategoryGrid": true,
    "showNewsletterBanner": false
  },

  "seo": {
    "metaTitle": "Fashion Hub — Wear the Change",
    "metaDescription": "Shop the latest fashion trends..."
  }
}
```

### 7.2 Config Resolution in Spring Boot

```java
@Service
public class ConfigService {

    private final TenantConfigRepository repository;
    private final CacheService cache;
    private final ObjectMapper objectMapper;

    // Called once per request via interceptor — result is cached
    public TenantConfig resolve(String tenantSlug) {
        return cache.get("config:" + tenantSlug, () -> {
            String json = repository.findBySlug(tenantSlug)
                .orElseThrow(() -> new TenantNotFoundException(tenantSlug))
                .getConfigJson();
            TenantConfig tenant = objectMapper.readValue(json, TenantConfig.class);
            return TenantConfig.merge(TenantConfig.defaults(), tenant);  // deep merge
        });
    }
}
```

### 7.3 Feature Guard in Services

```java
@Service
public class CouponService {

    private final ConfigService configService;

    public void applyCoupon(String tenantSlug, String code) {
        TenantConfig config = configService.resolve(tenantSlug);
        if (!config.getFeatures().isCoupons()) {
            throw new FeatureDisabledException("coupons");
        }
        // ... apply coupon logic
    }
}
```

---

## 8. Layer 4 — Web Frontend (Angular)

### Technology Stack

| Component | Choice | Version |
|---|---|---|
| Framework | Angular | 17+ (standalone components) |
| Language | TypeScript | 5.x |
| Styling | Angular Material + SCSS | 17.x |
| State Management | NgRx (Signals store) | 17.x |
| HTTP Client | Angular `HttpClient` | Built-in |
| Routing | Angular Router | Built-in |
| Forms | Angular Reactive Forms | Built-in |
| Testing | Jasmine + Karma / Jest | Standard |
| Build | Angular CLI (Vite-based) | 17+ |

> **Why Angular Material?** It provides a comprehensive, accessible component library that maps directly to Angular — no third-party UI lib needed. Theme tokens (colors, typography) are injected at build time from tenant config.

### 8.1 Application Structure

```
apps/web/
  src/
    app/
      core/                        ← Singleton services (loaded once)
        services/
          auth.service.ts
          config.service.ts        ← Loads + holds tenant config
          api.service.ts           ← Base HTTP client wrapper
          cart.service.ts
        interceptors/
          auth.interceptor.ts      ← Attaches JWT to every request
          error.interceptor.ts     ← Global error handling
        guards/
          auth.guard.ts
          admin.guard.ts
        models/
          tenant-config.model.ts
          product.model.ts
          order.model.ts

      features/                    ← Lazy-loaded feature modules
        home/
          home.component.ts
          home.component.html
        products/
          product-list/
          product-detail/
          product-search/
        cart/
          cart.component.ts
        checkout/
          checkout.component.ts
          checkout-address.component.ts
          checkout-delivery.component.ts
          checkout-payment.component.ts
          order-confirmation.component.ts
        account/
          profile.component.ts
          order-history.component.ts
          order-detail.component.ts
        auth/
          login.component.ts
          register.component.ts
        admin/
          dashboard.component.ts
          products-admin.component.ts
          orders-admin.component.ts

      shared/                      ← Reusable components
        components/
          product-card/
          price-display/
          image-gallery/
          variant-selector/        ← Renders from config.catalog.variantTypes
          delivery-options/        ← Renders from config.checkout.deliveryMethods
          feature-flag/            ← *ngIf equivalent: shows only if feature enabled
        pipes/
          currency-format.pipe.ts
        directives/
          feature-flag.directive.ts

    environments/
      environment.ts
      environment.prod.ts
```

### 8.2 Config Integration in Angular

```typescript
// core/services/config.service.ts
@Injectable({ providedIn: 'root' })
export class ConfigService {
  private config = signal<TenantConfig | null>(null);

  // Called once in APP_INITIALIZER before app boots
  async load(): Promise<void> {
    const data = await firstValueFrom(this.http.get<ApiResponse<TenantConfig>>('/api/v1/config/tenant'));
    this.config.set(data.data);
    this.applyTheme(data.data.branding);  // inject CSS variables
  }

  getFeatures(): Features {
    return this.config()!.features;
  }

  private applyTheme(branding: Branding): void {
    const root = document.documentElement;
    root.style.setProperty('--primary-color', branding.primaryColor);
    root.style.setProperty('--secondary-color', branding.secondaryColor);
    root.style.setProperty('--font-family', branding.fontFamily);
  }
}
```

```typescript
// app.config.ts — bootstrap config loading before app renders
export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: APP_INITIALIZER,
      useFactory: (configService: ConfigService) => () => configService.load(),
      deps: [ConfigService],
      multi: true
    },
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor, errorInterceptor])),
  ]
};
```

### 8.3 Feature Flag Directive

```typescript
// shared/directives/feature-flag.directive.ts
@Directive({ selector: '[ccFeature]', standalone: true })
export class FeatureFlagDirective {
  @Input() set ccFeature(featureName: keyof Features) {
    const enabled = this.configService.getFeatures()[featureName];
    if (!enabled) {
      this.viewContainer.clear();
    } else {
      this.viewContainer.createEmbeddedView(this.templateRef);
    }
  }
}

// Usage in any template — identical API as *ngIf
<app-wishlist-button *ccFeature="'wishlist'" />
<app-review-section *ccFeature="'reviews'" [productId]="product.id" />
```

### 8.4 Routing & Lazy Loading

```typescript
// app.routes.ts
export const routes: Routes = [
  { path: '', loadComponent: () => import('./features/home/home.component') },
  { path: 'products', loadChildren: () => import('./features/products/products.routes') },
  { path: 'cart', loadComponent: () => import('./features/cart/cart.component') },
  { path: 'checkout', loadChildren: () => import('./features/checkout/checkout.routes') },
  { path: 'account', loadChildren: () => import('./features/account/account.routes'),
    canActivate: [authGuard] },
  { path: 'admin', loadChildren: () => import('./features/admin/admin.routes'),
    canActivate: [adminGuard] },
  { path: 'auth', loadChildren: () => import('./features/auth/auth.routes') },
];
```

### 8.5 State Management (NgRx Signals)

```typescript
// Cart store using NgRx Signals (Angular 17+ idiomatic)
export const CartStore = signalStore(
  { providedIn: 'root' },
  withState<CartState>({ items: [], loading: false }),
  withComputed(({ items }) => ({
    itemCount: computed(() => items().reduce((sum, i) => sum + i.quantity, 0)),
    total: computed(() => items().reduce((sum, i) => sum + i.price * i.quantity, 0)),
  })),
  withMethods((store, cartService = inject(CartService)) => ({
    async addItem(productId: string, variantId: string, qty: number) {
      patchState(store, { loading: true });
      const cart = await firstValueFrom(cartService.addItem(productId, variantId, qty));
      patchState(store, { items: cart.items, loading: false });
    },
  }))
);
```

---

## 9. Layer 5 — Mobile App (Flutter)

### Technology Stack

| Component | Choice |
|---|---|
| Framework | Flutter 3.x |
| Language | Dart 3.x |
| State Management | Riverpod 2.x |
| HTTP | Dio |
| Local Storage | Flutter Secure Storage (tokens) + Hive (cart) |
| Navigation | Go Router |

### Key Points

- Consumes the exact same REST API as the Angular app — no mobile-specific endpoints.
- Tenant config is fetched on launch, theme applied dynamically.
- Same feature flag pattern as web — config object controls what renders.

```dart
// lib/providers/config_provider.dart
final configProvider = AsyncNotifierProvider<ConfigNotifier, TenantConfig>(
  ConfigNotifier.new,
);

// lib/main.dart
void main() async {
  runApp(ProviderScope(child: ConfigCartApp()));
}

class ConfigCartApp extends ConsumerWidget {
  Widget build(BuildContext context, WidgetRef ref) {
    final config = ref.watch(configProvider);
    return config.when(
      data: (cfg) => MaterialApp.router(
        theme: AppTheme.fromConfig(cfg.branding),
        routerConfig: AppRouter.config,
      ),
      loading: () => SplashScreen(),
      error: (e, _) => ErrorScreen(error: e),
    );
  }
}
```

---

## 10. Layer 6 — Polyrepo Structure (4 Repos)

### Why 4 Repos

Java, Angular, and Flutter are three completely different toolchains — Gradle, npm, and Dart's `pub` have no interoperability. A monorepo here would just be a folder with three independent projects sitting next to each other. You'd gain the complexity of one repo with almost none of the benefits.

The solution is four dedicated GitHub repositories connected by a **contracts repo** — the single source of truth for the API shape that all three application repos reference:

```
GitHub Organisation: github.com/your-org/

  configcart-contracts    ← OpenAPI spec + config schema (the glue)
  configcart-api          ← Spring Boot backend
  configcart-web          ← Angular frontend
  configcart-mobile       ← Flutter mobile app
```

### Repo 1 — `configcart-contracts`

This is the most important repo. It owns the API contract and the config schema. Nothing else lives here.

```
configcart-contracts/
  openapi/
    openapi.yaml            ← Full OpenAPI 3.1 spec (source of truth)
    paths/                  ← Split by resource for readability
      auth.yaml
      products.yaml
      cart.yaml
      orders.yaml
      config.yaml
  config-schema/
    tenant-config.schema.json   ← JSON Schema for the tenant config object
    defaults.json               ← Default values for all config keys
  CHANGELOG.md                  ← Every breaking change documented
  README.md
```

**Versioning strategy:** Semantic versioning via Git tags (`v1.0.0`, `v1.1.0`, `v2.0.0`).

- `patch` — fix a description, add an optional response field, correct an example
- `minor` — add a new endpoint or new optional request field (backwards-compatible)
- `major` — rename a field, change a type, remove an endpoint (breaking)

The API repo generates and pushes spec updates here. The web and mobile repos pin to a specific tag.

### Repo 2 — `configcart-api`

```
configcart-api/
  src/
    main/
      java/com/configcart/
        domain/             ← Pure Java domain models
        port/               ← Java interfaces (in + out)
        application/        ← Business logic / use cases
        adapter/
          in/web/           ← REST controllers + DTOs
          out/              ← JPA, Redis, Cloudinary, payment adapters
      resources/
        application.yml
        db/migration/       ← Flyway SQL scripts
    test/
      java/com/configcart/  ← JUnit 5 + Testcontainers
  infra/
    docker/
      Dockerfile            ← Multi-stage Gradle + JRE alpine
    docker-compose.yml      ← Local dev: Postgres + Redis + API
    docker-compose.test.yml ← CI: H2 + no Redis
  .github/
    workflows/
      ci.yml                ← Test + build
      publish-spec.yml      ← Push OpenAPI spec to contracts repo on release
      deploy.yml            ← Deploy to Render on main merge
  build.gradle.kts
  settings.gradle.kts
  README.md
```

### Repo 3 — `configcart-web`

```
configcart-web/
  src/
    app/
      core/                 ← Auth, config, API services + interceptors
      features/             ← Lazy-loaded route modules
      shared/               ← Components, directives, pipes
  scripts/
    generate-api-client.sh  ← Runs openapi-generator-cli
  .openapi-generator-config.json  ← Generator config (Angular HttpClient output)
  contracts-version.txt     ← Pinned contracts tag, e.g. "v1.3.0"
  .github/
    workflows/
      ci.yml                ← Lint + test + build
      update-contracts.yml  ← PR auto-opened when contracts tag bumped
      deploy.yml            ← Deploy to Vercel on main merge
  angular.json
  package.json
  README.md
```

### Repo 4 — `configcart-mobile`

```
configcart-mobile/
  lib/
    domain/                 ← Dart domain models
    providers/              ← Riverpod providers
    screens/                ← App screens
    widgets/                ← Reusable widgets
    api/                    ← Generated Dart API client (do not hand-edit)
    main.dart
  scripts/
    generate-api-client.sh  ← Runs openapi-generator-cli (dart-dio output)
  contracts-version.txt     ← Pinned contracts tag, e.g. "v1.3.0"
  .github/
    workflows/
      ci.yml                ← flutter test
      update-contracts.yml  ← PR auto-opened when contracts tag bumped
      build-release.yml     ← flutter build apk + GitHub Release
  pubspec.yaml
  README.md
```

---

### Contracts Versioning Workflow

This is how a backend API change safely propagates to web and mobile without drift.

#### Step 1 — Backend adds/changes an endpoint

Developer changes a Spring Boot controller and its OpenAPI annotations, then opens a PR into `configcart-api`.

#### Step 2 — Spec is published on release

When the PR merges to `main` and a Git tag is pushed (e.g. `v1.4.0`), the `publish-spec.yml` workflow runs:

```yaml
# configcart-api/.github/workflows/publish-spec.yml
name: Publish OpenAPI spec to contracts repo

on:
  push:
    tags: ['v*']

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: '21', distribution: 'temurin', cache: 'gradle' }

      - name: Generate OpenAPI spec via SpringDoc
        run: ./gradlew generateOpenApiDocs --no-daemon
        # Outputs: build/docs/openapi.yaml

      - name: Push spec to contracts repo
        uses: dmnemec/copy_file_to_another_repo_action@main
        env:
          API_TOKEN_GITHUB: ${{ secrets.CONTRACTS_REPO_TOKEN }}
        with:
          source_file: build/docs/openapi.yaml
          destination_repo: your-org/configcart-contracts
          destination_folder: openapi
          user_email: ci@configcart.dev
          user_name: configcart-ci
          commit_message: "chore: update spec from api ${{ github.ref_name }}"

      - name: Tag contracts repo with same version
        run: |
          git clone https://x-access-token:${{ secrets.CONTRACTS_REPO_TOKEN }}@github.com/your-org/configcart-contracts.git
          cd configcart-contracts
          git tag ${{ github.ref_name }}
          git push origin ${{ github.ref_name }}
```

#### Step 3 — Web and Mobile are notified

A GitHub Actions workflow in the contracts repo fires on new tags and opens a PR in each consumer repo:

```yaml
# configcart-contracts/.github/workflows/notify-consumers.yml
name: Notify consumer repos of new spec version

on:
  push:
    tags: ['v*']

jobs:
  notify-web:
    runs-on: ubuntu-latest
    steps:
      - name: Open PR in configcart-web
        uses: peter-evans/repository-dispatch@v3
        with:
          token: ${{ secrets.CONSUMER_REPO_TOKEN }}
          repository: your-org/configcart-web
          event-type: contracts-updated
          client-payload: '{"version": "${{ github.ref_name }}"}'

  notify-mobile:
    runs-on: ubuntu-latest
    steps:
      - name: Open PR in configcart-mobile
        uses: peter-evans/repository-dispatch@v3
        with:
          token: ${{ secrets.CONSUMER_REPO_TOKEN }}
          repository: your-org/configcart-mobile
          event-type: contracts-updated
          client-payload: '{"version": "${{ github.ref_name }}"}'
```

#### Step 4 — Web repo regenerates its API client

```yaml
# configcart-web/.github/workflows/update-contracts.yml
name: Update API contracts

on:
  repository_dispatch:
    types: [contracts-updated]

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }

      - name: Update contracts version pin
        run: echo "${{ github.event.client_payload.version }}" > contracts-version.txt

      - name: Download new OpenAPI spec
        run: |
          VERSION=${{ github.event.client_payload.version }}
          curl -L https://raw.githubusercontent.com/your-org/configcart-contracts/${VERSION}/openapi/openapi.yaml \
            -o openapi.yaml

      - name: Regenerate Angular API client
        run: |
          npx @openapitools/openapi-generator-cli generate \
            -i openapi.yaml \
            -g typescript-angular \
            -o src/app/core/api \
            --additional-properties=ngVersion=17,supportsES6=true

      - name: Open Pull Request
        uses: peter-evans/create-pull-request@v6
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          branch: chore/contracts-${{ github.event.client_payload.version }}
          title: "chore: update API contracts to ${{ github.event.client_payload.version }}"
          body: |
            Automated PR — new API spec version ${{ github.event.client_payload.version }} available.

            **Review the diff in `src/app/core/api/`** before merging.
            If any breaking changes exist they will appear as TypeScript compile errors.
          commit-message: "chore: regenerate API client from contracts ${{ github.event.client_payload.version }}"
```

#### Step 5 — Breaking changes surface as compile errors

Because the Angular HTTP client is fully typed (generated from the OpenAPI spec), any breaking change in the API — a renamed field, a changed type, a removed endpoint — immediately causes a TypeScript compile error in the PR. The developer must fix the consuming code before the PR can merge.

The mobile repo follows the exact same pattern but generates a Dart/Dio client instead:

```bash
# configcart-mobile/scripts/generate-api-client.sh
openapi-generator-cli generate \
  -i openapi.yaml \
  -g dart-dio \
  -o lib/api \
  --additional-properties=pubName=configcart_api,pubVersion=1.0.0
```

#### Full Flow Summary

```
Developer changes API in configcart-api
  → PR merged + git tag pushed (e.g. v1.4.0)
  → publish-spec.yml runs: generates + pushes spec to configcart-contracts
  → contracts repo gets tagged v1.4.0
  → notify-consumers.yml fires: repository_dispatch to web + mobile
  → update-contracts.yml in each: regenerates typed client + opens PR
  → TypeScript / Dart compile errors reveal any breaking changes
  → Developer fixes consuming code and merges PR
  → Web + mobile deploy with updated, type-safe client
```

No manual copy-paste. No silent drift. Every API change leaves a paper trail across all four repos.

---

## 11. Layer 7 — DevOps & Deployment

### Local Development Setup (macOS)

Each repo is developed independently. The API repo contains the `docker-compose.yml` that spins up the local infrastructure — web developers point their Angular dev server at it.

**One-time host setup:**
```bash
# 1. Java — via SDKMAN (no system Java pollution)
curl -s "https://get.sdkman.io" | bash
sdk install java 21-tem

# 2. Node.js — via nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20 && nvm use 20

# 3. Container runtime — OrbStack (macOS, replaces Docker Desktop)
brew install orbstack

# 4. Flutter SDK (mobile only)
brew install --cask flutter

# That's it. No Postgres, no Redis, no global tools installed.
```

**Starting the backend (from `configcart-api/`):**
```bash
# Lightweight — Postgres only, API uses Caffeine cache (no Redis needed)
docker compose up postgres api

# Full stack — Postgres + Redis + API
docker compose --profile full up

# API + docs available at:
# http://localhost:8080/api/v1/...
# http://localhost:8080/swagger-ui.html
```

**Starting the web app (from `configcart-web/`):**
```bash
npm install
ng serve
# http://localhost:4200 (proxied to API on :8080)
```

**Starting mobile (from `configcart-mobile/`):**
```bash
flutter pub get
flutter run   # connects to API on localhost:8080
```

### `docker-compose.yml` (in `configcart-api/infra/`)

```yaml
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: configcart
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    ports: ["5432:5432"]
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "admin"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    profiles: ["full"]        # Only starts when: docker compose --profile full up

  api:
    build:
      context: ..
      dockerfile: infra/docker/Dockerfile
    environment:
      DATABASE_URL: jdbc:postgresql://postgres:5432/configcart
      DATABASE_USER: admin
      DATABASE_PASSWORD: secret
      JWT_ACCESS_SECRET: dev-access-secret-change-in-prod
      JWT_REFRESH_SECRET: dev-refresh-secret-change-in-prod
      CACHE_TYPE: ${CACHE_TYPE:-caffeine}     # caffeine by default, redis with full profile
      STORAGE_PROVIDER: local
      PAYMENT_PROVIDER: mock
      SPRING_PROFILES_ACTIVE: dev
      CORS_ORIGINS: http://localhost:4200
    ports: ["8080:8080"]
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres-data:
```

### Dockerfiles

**API (`configcart-api/infra/docker/Dockerfile`):**
```dockerfile
# Stage 1: Build
FROM gradle:8-jdk21 AS builder
WORKDIR /app
COPY . .
RUN gradle bootJar --no-daemon -x test

# Stage 2: Minimal runtime
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S app && adduser -S app -G app
COPY --from=builder /app/build/libs/*.jar app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-jar", \
  "-Dspring.profiles.active=${SPRING_PROFILES_ACTIVE:-prod}", \
  "-XX:+UseContainerSupport", \
  "-XX:MaxRAMPercentage=75.0", \
  "app.jar"]
```

**Web (`configcart-web/Dockerfile`):**
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --prefer-offline
COPY . .
RUN npm run build -- --configuration=production

# Stage 2: Serve via Nginx
FROM nginx:alpine
COPY --from=builder /app/dist/configcart-web/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

### CI/CD Pipelines — Per Repo

#### `configcart-api` CI/CD

```yaml
# .github/workflows/ci.yml
name: API CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: 'gradle'

      - name: Run tests (H2 in-memory — no Docker needed in CI)
        run: ./gradlew test --no-daemon
        env:
          SPRING_PROFILES_ACTIVE: test   # activates H2 + Caffeine

      - name: Build JAR
        run: ./gradlew bootJar --no-daemon -x test

      - name: Upload test report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/

---
# .github/workflows/deploy.yml
name: API Deploy

on:
  push:
    tags: ['v*']

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Render deploy
        run: curl -X POST "${{ secrets.RENDER_DEPLOY_HOOK }}"
```

#### `configcart-web` CI/CD

```yaml
# .github/workflows/ci.yml
name: Web CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci
      - run: npm run lint
      - run: npm run test -- --watch=false --browsers=ChromeHeadless
      - run: npm run build -- --configuration=production

---
# .github/workflows/deploy.yml
name: Web Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run build -- --configuration=production
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

#### `configcart-mobile` CI/CD

```yaml
# .github/workflows/ci.yml
name: Mobile CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
          cache: true
      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test

---
# .github/workflows/build-release.yml
name: Build Android Release

on:
  push:
    tags: ['v*']

jobs:
  build-apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: '17', distribution: 'temurin' }
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.x', cache: true }
      - run: flutter pub get
      - run: flutter build apk --release
      - name: Upload APK to GitHub Release
        uses: softprops/action-gh-release@v1
        with:
          files: build/app/outputs/flutter-apk/app-release.apk
```

#### `configcart-contracts` CI/CD

```yaml
# .github/workflows/validate.yml
name: Validate OpenAPI spec

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate OpenAPI spec
        uses: char0n/swagger-editor-validate@v1
        with:
          definition-file: openapi/openapi.yaml
      - name: Check JSON Schema
        run: |
          npm install -g ajv-cli
          ajv validate -s config-schema/tenant-config.schema.json \
            -d config-schema/defaults.json
```

### Free-Tier Deployment Targets

| Repo | Service | Platform | Free Tier |
|---|---|---|---|
| `configcart-api` | Backend JAR | Render.com | 512 MB RAM, auto-sleep 15 min |
| `configcart-web` | Web SPA | Vercel | Unlimited hobby deployments |
| `configcart-api` | PostgreSQL | Supabase | 500 MB, pauses after 1 week idle |
| `configcart-api` | Redis (optional) | Upstash | 10k req/day, 256 MB |
| `configcart-api` | Image storage | Cloudinary | 25 GB storage + bandwidth |
| `configcart-mobile` | Android APK | GitHub Releases | Attached to release tag via Actions |
| All repos | CI/CD | GitHub Actions | 2000 min/month free on public repos |

---

## 12. Swap Guide — Replacing Any Layer

This is the practical "day two" reference. Every swap is a property change or an adapter addition — no core business logic changes.

### Swap the Database

| From | To | Changes Required |
|---|---|---|
| PostgreSQL | MySQL 8 | 1. Change `spring.datasource.url` + driver in properties 2. Add `mysql-connector-j` to `build.gradle.kts` 3. Test Flyway migrations (SQL is ANSI-compatible) |
| PostgreSQL | H2 (dev/test) | 1. Set `spring.datasource.url=jdbc:h2:mem:configcart` 2. Add `h2` test dependency — zero other changes |

### Swap the Cache

| From | To | Changes Required |
|---|---|---|
| Redis | Caffeine (in-memory) | 1. Set `spring.cache.type=caffeine` 2. Add `caffeine` dependency 3. Remove Redis from `docker-compose.yml` |
| Redis | None (no caching) | 1. Set `spring.cache.type=none` — done |
| Redis | Hazelcast | 1. Set `spring.cache.type=hazelcast` 2. Add `hazelcast-spring` dependency |

### Swap Storage

| From | To | Changes Required |
|---|---|---|
| Cloudinary | AWS S3 | 1. Set `configcart.storage.provider=s3` 2. Add `spring-cloud-aws-s3` dependency 3. Add AWS credentials to environment |
| Cloudinary | Local disk | 1. Set `configcart.storage.provider=local` — works out of the box for dev |

### Swap the Payment Gateway

| From | To | Changes Required |
|---|---|---|
| Mock | Stripe | 1. Set `configcart.payment.provider=stripe` 2. Add `stripe-java` dependency 3. Implement `StripePaymentAdapter implements PaymentGateway` 4. Add `STRIPE_SECRET_KEY` to environment |
| Mock | Razorpay | Same pattern — implement `RazorpayPaymentAdapter` |

### Swap the Backend Framework

The domain layer (`domain/` package) and the port interfaces (`port/`) are **pure Java with zero framework dependencies**. If you ever need to migrate from Spring Boot to Quarkus or Micronaut:
- Keep `domain/` and `port/` exactly as-is.
- Re-implement `adapter/in/web/` controllers using the new framework's annotations.
- Re-implement `adapter/out/persistence/` using the new framework's ORM.
- Business logic in `application/` services only needs minor DI annotation changes.

### Swap the Web Framework

Angular → React / Vue / Svelte:
- Zero backend changes required.
- The REST API contract (`/api/v1/...`) stays identical.
- The `configcart-contracts` OpenAPI spec is your starting point — run `openapi-generator-cli` with the generator for your new framework (`typescript-fetch`, `typescript-axios`, etc.) to produce a typed client.
- The config-driven theming approach (CSS variables from tenant config) is framework-agnostic.

---

## 13. MVP Feature Checklist

### Contracts Repo (`configcart-contracts`)
- [ ] Repo created on GitHub (public)
- [ ] `openapi/openapi.yaml` — initial spec with all MVP endpoints
- [ ] `config-schema/tenant-config.schema.json` — JSON Schema for config object
- [ ] `config-schema/defaults.json` — default values for all config keys
- [ ] `CHANGELOG.md` — versioning log
- [ ] GitHub Actions: `validate.yml` — OpenAPI + JSON Schema validation on every PR
- [ ] GitHub Actions: `notify-consumers.yml` — fires on new version tags
- [ ] Initial tag `v1.0.0` published

### Backend (`configcart-api`)
- [ ] Gradle project scaffold (Java 21 + Spring Boot 3)
- [ ] Domain models (Product, Order, User, TenantConfig) — plain Java
- [ ] Port interfaces defined (ProductRepository, OrderRepository, etc.)
- [ ] Flyway migration scripts (V1–V5)
- [ ] JPA adapter (entities + Spring Data repositories)
- [ ] Auth module (register, login, JWT access + refresh tokens)
- [ ] Product CRUD + variants + image upload
- [ ] Full-text product search (adapter pattern for DB-specific impl)
- [ ] Cart service (cache-backed, guest + user, merge on login)
- [ ] Checkout + Order placement
- [ ] Mock payment adapter
- [ ] Tenant config API (fetch + update)
- [ ] Feature guard in services
- [ ] Admin endpoints
- [ ] Global exception handler + `@ControllerAdvice`
- [ ] Bean validation on all request DTOs
- [ ] SpringDoc OpenAPI (Swagger UI at `/swagger-ui.html`)
- [ ] `docker-compose.yml` (full + lightweight variant)
- [ ] `Dockerfile` (multi-stage Gradle + JRE alpine)
- [ ] Testcontainers integration tests
- [ ] GitHub Actions: `ci.yml` (test + build with H2)
- [ ] GitHub Actions: `publish-spec.yml` (push spec to contracts repo on tag)
- [ ] GitHub Actions: `deploy.yml` (deploy to Render on tag)
- [ ] Seed script (default tenant + demo products)

### Web App (`configcart-web`)
- [ ] Angular 17+ scaffold with standalone components
- [ ] `contracts-version.txt` — pinned contracts version
- [ ] `generate-api-client.sh` — openapi-generator-cli script
- [ ] Generated Angular HttpClient API (from contracts spec) in `src/app/core/api/`
- [ ] `APP_INITIALIZER` — config loaded before app renders
- [ ] CSS variable injection from tenant branding config
- [ ] `*ccFeature` directive for feature flags
- [ ] `AuthInterceptor` — JWT attached to all API requests
- [ ] `ErrorInterceptor` — global API error handling
- [ ] Auth guard + admin guard
- [ ] Homepage (hero banners, categories, featured products)
- [ ] Product listing (grid, filters, pagination)
- [ ] Product detail (images, variants, add to cart)
- [ ] Search results
- [ ] Cart (NgRx Signals store)
- [ ] Checkout flow (multi-step: address → delivery → payment)
- [ ] Order confirmation
- [ ] Auth pages (login, register)
- [ ] Account pages (profile, order history, detail)
- [ ] Admin dashboard (product/order management)
- [ ] Mobile responsive layout (Angular Material breakpoints)
- [ ] `Dockerfile` (multi-stage Node + Nginx)
- [ ] GitHub Actions: `ci.yml` (lint + test + build)
- [ ] GitHub Actions: `update-contracts.yml` (PR on contracts update)
- [ ] GitHub Actions: `deploy.yml` (deploy to Vercel on main merge)

### Mobile App (`configcart-mobile`)
- [ ] Flutter project scaffold (Android + iOS targets)
- [ ] `contracts-version.txt` — pinned contracts version
- [ ] `generate-api-client.sh` — openapi-generator-cli Dart script
- [ ] Generated Dart/Dio API client in `lib/api/`
- [ ] Riverpod config provider + dynamic theming
- [ ] Home screen
- [ ] Product listing + detail
- [ ] Cart (Hive-backed)
- [ ] Checkout flow
- [ ] Auth screens
- [ ] Order history
- [ ] Profile screen
- [ ] GitHub Actions: `ci.yml` (flutter analyze + flutter test)
- [ ] GitHub Actions: `update-contracts.yml` (PR on contracts update)
- [ ] GitHub Actions: `build-release.yml` (APK + GitHub Release on tag)

---

## 14. Tech Stack Summary

| Layer | Technology | Version | License |
|---|---|---|---|
| Backend Language | Java | 21 LTS | GPL (OpenJDK) |
| Backend Framework | Spring Boot | 3.3.x | Apache 2.0 |
| Build Tool | Gradle (Kotlin DSL) | 8.x | Apache 2.0 |
| ORM | Spring Data JPA + Hibernate | 6.x | LGPL |
| DB Migration | Flyway | 10.x | Apache 2.0 |
| Auth | Spring Security + JJWT | Latest | Apache 2.0 |
| API Docs / Spec | SpringDoc OpenAPI | 2.x | Apache 2.0 |
| Testing | JUnit 5 + Testcontainers | Latest | EPL / MIT |
| Primary DB (default) | PostgreSQL | 15 | PostgreSQL |
| DB (alt, no code change) | MySQL 8 | — | GPL |
| DB (tests/dev) | H2 (in-memory) | — | MPL 2.0 |
| Cache (default) | Redis | 7 | BSD |
| Cache (alt, no code change) | Caffeine | — | Apache 2.0 |
| Web Framework | Angular | 17+ | MIT |
| Web Language | TypeScript | 5.x | Apache 2.0 |
| Web UI Library | Angular Material | 17.x | MIT |
| Web State | NgRx Signals | 17.x | MIT |
| API Client Generator | openapi-generator-cli | Latest | Apache 2.0 |
| Mobile Framework | Flutter | 3.x | BSD |
| Mobile Language | Dart | 3.x | BSD |
| Mobile State | Riverpod | 2.x | MIT |
| Containerization | Docker | Latest | Apache 2.0 |
| CI/CD | GitHub Actions | — | Free |
| Contracts validation | swagger-editor-validate | Latest | Apache 2.0 |

---

## 15. MVP Milestones & Timeline

| Week | Milestone | Repo(s) | Deliverables |
|---|---|---|---|
| **Week 1** | Foundation | `contracts`, `api` | Contracts repo + initial OpenAPI spec v1.0.0, Gradle scaffold, Flyway schema, domain models, port interfaces, Docker setup, JWT auth module |
| **Week 2** | Core API | `api` | Product, Cart, Order services + adapters, Config engine, Mock payment, SpringDoc spec auto-generation |
| **Week 3** | API release + Web shell | `api`, `contracts`, `web` | Tag v1.0.0 → publish spec → web repo scaffold, generated API client, config init + theming, auth interceptor |
| **Week 4** | Angular storefront | `web` | Homepage, product listing/detail, cart (NgRx Signals), checkout flow |
| **Week 5** | Angular auth + admin | `web` | Auth pages, account pages, admin dashboard, deploy to Vercel |
| **Week 6** | Flutter scaffold | `mobile`, `contracts` | Flutter project, generated Dart client, config + theme, home/listing/detail/cart screens |
| **Week 7** | Flutter checkout + CI | `mobile`, `api` | Checkout + auth screens, all 4 CI/CD pipelines wired, contracts update workflow tested end-to-end |
| **Week 8** | Polish & docs | all 4 | Testcontainers tests, seed script, per-repo READMEs, CHANGELOG in contracts, demo tenant live |

---

*Document Version: 3.0 — Angular + Java + Polyrepo Blueprint*
*Platform: ConfigCart — Open Source Config-Driven E-Commerce*
*Status: Pre-Development Planning*
