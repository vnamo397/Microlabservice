# Microservices Lab — E-Commerce Backend (Node.js + MySQL)

[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-v2-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Auth](https://img.shields.io/badge/Auth-JWT%20%2B%20RBAC-FB015B?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

A containerized e-commerce microservices architecture built with **Node.js 20**, **Express 4**, **MySQL 8.4**, and **Docker Compose**. The system demonstrates core distributed-systems engineering patterns, including an **API Gateway**, **Database-per-Service** isolation, **JWT authentication & RBAC**, **rate limiting**, **circuit breakers & retries**, **graceful degradation**, **orchestrated Saga with compensation**, and **idempotent order creation**.

---

## Table of Contents

- [Overview & Key Features](#overview--key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Database Initialization](#1-database-initialization)
  - [2. Run with Docker Compose (Recommended)](#2-run-with-docker-compose-recommended)
  - [3. Run Locally (Development Mode)](#3-run-locally-development-mode)
- [Environment Variables](#environment-variables)
- [Authentication & Demo Accounts](#authentication--demo-accounts)
- [API Reference](#api-reference)
  - [Gateway Route & Access Policy](#gateway-route--access-policy)
  - [Gateway Endpoints (Auth & Health)](#gateway-endpoints-auth--health)
  - [Product Service Endpoints](#product-service-endpoints)
  - [Cart Service Endpoints](#cart-service-endpoints)
  - [Order Service Endpoints](#order-service-endpoints)
  - [Internal Stock API (Internal Network Only)](#internal-stock-api-internal-network-only)
  - [Quick API Walkthrough (`curl`)](#quick-api-walkthrough-curl)
  - [Standard Error Format & Status Codes](#standard-error-format--status-codes)
- [Architecture Patterns & Resilience](#architecture-patterns--resilience)
  - [API Gateway Security & Observability](#api-gateway-security--observability)
  - [Database-per-Service & Atomic Stock Control](#database-per-service--atomic-stock-control)
  - [Fault Tolerance: Timeout, Retry & Circuit Breaker](#fault-tolerance-timeout-retry--circuit-breaker)
  - [Order Saga Orchestration & Idempotency](#order-saga-orchestration--idempotency)
- [Automated End-to-End Tests](#automated-end-to-end-tests)
- [Resilience Verification (Chaos Experiments)](#resilience-verification-chaos-experiments)
- [Troubleshooting](#troubleshooting)
- [Security & Production Considerations](#security--production-considerations)

---

## Overview & Key Features

- **Single Public Entry Point (API Gateway):** All external traffic enters through port `8080`. Downstream microservices run on an isolated Docker `backend` network with no published host ports.
- **Authentication, Authorization & Hardening:** JWT Bearer authentication (`POST /auth/login`), route-level role-based access control (`public`, `user`, `admin`), header allow-listing (preventing `X-User-Id` spoofing), path-traversal protection (`BAD_PATH`), `helmet` security headers, CORS, and dual-tier rate limiting (global + stricter login brute-force protection).
- **Database-per-Service:** Each microservice owns its dedicated MySQL database and least-privilege database user (`product_db`, `cart_db`, `order_db`). Services communicate exclusively over HTTP—never via cross-database queries or foreign keys.
- **Resilient Service-to-Service HTTP Client:** Built on native Node.js 20 `fetch` with per-request timeouts (`2000 ms`), exponential backoff retries (`100 ms`, `200 ms`) for idempotent calls, and a 3-state **Circuit Breaker** (`CLOSED` → `OPEN` → `HALF_OPEN`).
- **Graceful Degradation:** When `product-service` is unavailable, `GET /api/cart` still returns the user's cart items with `"degraded": true` instead of failing completely.
- **Distributed Consistency (Orchestrated Saga):** `POST /api/orders` coordinates cart lookup, order creation, atomic stock reservation, simulated payment, and cart clearing—automatically running idempotent stock-release compensation if a downstream step fails.
- **Idempotency Keys:** Supports `Idempotency-Key` on `POST /api/orders` backed by a composite `UNIQUE KEY (user_id, idempotency_key)` and concurrent duplicate handling, returning `200 OK` with `Idempotent-Replayed: true` on retries.
- **Observability & Health Checks:** Propagates `X-Request-Id` across services, emits structured single-line JSON access logs, and exposes both liveness (`/healthz`) and aggregated readiness (`/health`) probes.

---

## System Architecture

```mermaid
flowchart TB
    Client["Client (Web / Postman / curl)"]

    subgraph Public["Public Entry Point"]
        GW["API Gateway (:8080)<br/>Routing · JWT · RBAC · Rate Limit · X-Request-Id · Aggregated Health"]
    end

    subgraph Network["Docker Network: backend (internal only)"]
        PS["Product Service (:3001)"]
        CS["Cart Service (:3002)"]
        OS["Order Service (:3003)"]

        subgraph MySQL["MySQL 8.4 Instance (internal :3306 / host :3307)"]
            PDB[("product_db<br/>products, stock_reservations")]
            CDB[("cart_db<br/>cart_items")]
            ODB[("order_db<br/>orders, order_items")]
        end
    end

    Client -->|"HTTP :8080"| GW
    GW -->|"/api/products -> /products"| PS
    GW -->|"/api/cart -> /cart"| CS
    GW -->|"/api/orders -> /orders"| OS

    CS -->|"GET /products/:id (price & stock)"| PS
    OS -->|"GET /cart & DELETE /cart"| CS
    OS -->|"POST /internal/stock/reserve & release"| PS

    PS --- PDB
    CS --- CDB
    OS --- ODB
```

### Service Responsibility Matrix

| Service | Internal Port | Host Port | Database | Tables | Owned Responsibilities |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **API Gateway** (`gateway`) | `8080` | `8080` | — | — | Declarative route table, JWT issuance & verification, RBAC, rate limiting, header filtering, request tracing, aggregated health |
| **Product Service** (`product-service`) | `3001` | — *(internal)* | `product_db` | `products`, `stock_reservations` | Product catalog CRUD, search/pagination, atomic stock reservation & idempotent release |
| **Cart Service** (`cart-service`) | `3002` | — *(internal)* | `cart_db` | `cart_items` | Per-user shopping cart items (`product_id`, `qty`), live product enrichment & graceful degradation |
| **Order Service** (`order-service`) | `3003` | — *(internal)* | `order_db` | `orders`, `order_items` | Order creation Saga orchestrator, order item price snapshots, idempotency, order cancellation |
| **MySQL** (`mysql`) | `3306` | `3307` *(optional DB client)* | `product_db`, `cart_db`, `order_db` | All service schemas | Persistent storage with per-service database & user isolation |

---

## Tech Stack

| Layer | Technology | Version |
| :--- | :--- | :--- |
| **Runtime** | Node.js (native `fetch` & `AbortSignal.timeout`) | `>= 20` (`node:20-alpine` in Docker) |
| **Web Framework** | Express | `^4.22.3` |
| **Database** | MySQL | `8.4` |
| **Database Driver** | `mysql2` (`mysql2/promise` connection pools) | `^3.26.1` |
| **Authentication** | `jsonwebtoken` (HS256 Bearer JWT) | `^9.0.3` |
| **Gateway Security** | `helmet`, `cors`, `express-rate-limit` | `^8.3.0`, `^2.8.6`, `^7.5.1` |
| **Containerization** | Docker & Docker Compose | Compose v2 |

---

## Project Structure

```text
Microservices-Lab/
├── docker-compose.yml              # Multi-container orchestration & backend network
├── .env.example                    # Template for shared environment variables
├── .gitignore                      # Git ignore rules (.env, node_modules, logs)
├── db/
│   └── init/
│       └── 01-init.sql             # MySQL bootstrap script (3 databases + 3 isolated users)
├── gateway/                        # API Gateway (:8080)
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── config.js               # Declarative route table, service URLs, demo users
│       ├── index.js                # Express app, auth routes, rate limiters, health checks
│       ├── middleware.js           # X-Request-Id, JSON access logger, JWT/RBAC authorize()
│       └── proxy.js                # Custom fetch reverse proxy with header allow-list & traversal guard
├── product-service/                # Product Catalog & Stock API (:3001)
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── db.js                   # MySQL pool, waitForDb(), schema migration & 5 seed products
│       └── index.js                # Product CRUD + /internal/stock/reserve & /release
├── cart-service/                   # Shopping Cart API (:3002)
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── db.js                   # MySQL pool, waitForDb(), cart_items schema migration
│       ├── index.js                # Cart CRUD, Product enrichment, graceful degradation
│       └── lib/
│           └── http.js             # Resilient HTTP client (timeout, retry, CircuitBreaker)
├── order-service/                  # Order Saga Orchestrator (:3003)
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── db.js                   # MySQL pool, waitForDb(), orders & order_items migration
│       ├── index.js                # Saga checkout, order queries, Idempotency-Key, cancellation
│       └── lib/
│           └── http.js             # Resilient HTTP client (timeout, retry, CircuitBreaker)
└── tests/
    └── e2e.mjs                     # 26 automated end-to-end checks through the API Gateway
```

---

## Prerequisites

Make sure the following tools are installed on your machine:

- **Node.js** `20.19+` / `22.9+` / `24 LTS` (`node -v`) — required for built-in `fetch`, `node --watch`, and `--env-file-if-exists`
- **npm** (`npm -v`)
- **Docker Desktop** (or Docker Engine) with **Docker Compose v2** (`docker compose version`)
- **MySQL 8.x** *(optional — only needed if running MySQL natively instead of via Docker)*
- **HTTP Client**: `curl` (Git Bash / WSL / macOS / Linux), Postman, or Thunder Client

---

## Getting Started

### 1. Database Initialization

The repository includes [`db/init/01-init.sql`](./db/init/01-init.sql), which MySQL automatically executes on first container startup (mounted at `/docker-entrypoint-initdb.d:ro`). It creates three isolated databases (`product_db`, `cart_db`, `order_db`) and one least-privilege MySQL user per service (`product_user`, `cart_user`, `order_user`) to enforce **Database-per-Service** at the database permission level.

> **Note:** On startup, each microservice automatically runs `waitForDb()` and `migrate()` to create its tables. `product-service` also seeds 5 sample products automatically when the `products` table is empty.

---

### 2. Run with Docker Compose (Recommended)

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Yanimaya/Microservices-Lab.git
   cd Microservices-Lab
   ```

2. **(Optional) Configure environment variables** by copying [`.env.example`](./.env.example):

   ```bash
   cp .env.example .env
   ```

   Edit `.env` if you want to customize `MYSQL_ROOT_PASSWORD`, `JWT_SECRET`, or `RATE_LIMIT_MAX`.

3. **Build and start the entire stack:**

   ```bash
   docker compose up -d --build
   ```

4. **Wait until all 5 containers report `healthy`:**

   ```bash
   docker compose ps
   ```

5. **Verify the aggregated readiness endpoint:**

   ```bash
   curl -s http://localhost:8080/health
   ```

   Expected response (`200 OK`):

   ```json
   {
     "gateway": "UP",
     "status": "UP",
     "services": {
       "product": { "status": "UP", "latencyMs": 4 },
       "cart": { "status": "UP", "latencyMs": 3 },
       "order": { "status": "UP", "latencyMs": 5 }
     }
   }
   ```

6. **Run the automated end-to-end test suite (26 checks):**

   ```bash
   node tests/e2e.mjs
   ```

7. **Stream structured JSON gateway access logs:**

   ```bash
   docker compose logs -f gateway
   ```

8. **Stop or reset the stack:**

   ```bash
   # Stop containers (preserves MySQL data volume)
   docker compose down

   # Stop containers and wipe the MySQL volume (re-runs db/init/01-init.sql on next start)
   docker compose down -v
   ```

---

### 3. Run Locally (Development Mode)

You can run MySQL in Docker while developing the Node.js services locally with hot-reload (`node --watch`). Each service's `npm run dev` script automatically loads the root `.env` file using Node.js's built-in `--env-file-if-exists=../.env` flag (no `dotenv` package required):

1. **Create `.env` from the template** (defaults to `DB_PORT=3307` for Dockerized MySQL):

   ```bash
   cp .env.example .env
   ```

2. **Start MySQL:**

   - **Option A — MySQL via Docker (exposed on host port `3307`):**
     ```bash
     docker compose up -d mysql
     ```

   - **Option B — Local MySQL installation (port `3306`):**
     Update `DB_PORT=3306` in `.env`, then initialize the databases:
     ```bash
     mysql -uroot -p < db/init/01-init.sql
     ```

3. **Install dependencies and start each service in separate terminals:**

   ```bash
   # Terminal 1 — Product Service (:3001)
   cd product-service && npm install && npm run dev

   # Terminal 2 — Cart Service (:3002)
   cd cart-service && npm install && npm run dev

   # Terminal 3 — Order Service (:3003)
   cd order-service && npm install && npm run dev

   # Terminal 4 — API Gateway (:8080)
   cd gateway && npm install && npm run dev
   ```

---

## Environment Variables

| Variable | Service(s) | Default | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | All services | `8080` / `3001` / `3002` / `3003` | HTTP listening port for each service |
| `MYSQL_ROOT_PASSWORD` | `mysql` | `rootpass` | MySQL root password used by Docker Compose |
| `DB_HOST` | `product`, `cart`, `order` | `localhost` (`mysql` in Compose) | MySQL hostname |
| `DB_PORT` | `product`, `cart`, `order` | `3306` | MySQL TCP port (set `3307` when running locally against Dockerized MySQL) |
| `DB_USER` | `product`, `cart`, `order` | `product_user` / `cart_user` / `order_user` | Per-service MySQL username |
| `DB_PASSWORD` | `product`, `cart`, `order` | `product_pass` / `cart_pass` / `order_pass` | Per-service MySQL password |
| `DB_NAME` | `product`, `cart`, `order` | `product_db` / `cart_db` / `order_db` | Per-service MySQL database name |
| `PRODUCT_SERVICE_URL` | `gateway`, `cart`, `order` | `http://localhost:3001` | Base URL for Product Service (`http://product-service:3001` in Compose) |
| `CART_SERVICE_URL` | `gateway`, `order` | `http://localhost:3002` | Base URL for Cart Service (`http://cart-service:3002` in Compose) |
| `ORDER_SERVICE_URL` | `gateway` | `http://localhost:3003` | Base URL for Order Service (`http://order-service:3003` in Compose) |
| `JWT_SECRET` | `gateway` | `change-me-in-production` | Secret key used to sign and verify JWT access tokens |
| `JWT_EXPIRES_IN` | `gateway` | `1h` | JWT expiration duration (e.g., `10s`, `15m`, `1h`) |
| `UPSTREAM_TIMEOUT_MS` | `gateway` | `5000` | Reverse proxy upstream request timeout in milliseconds |
| `RATE_LIMIT_MAX` | `gateway` | `100` | Maximum requests per IP per minute across the gateway |
| `LOGIN_RATE_LIMIT_MAX` | `gateway` | `10` | Maximum login attempts per IP per minute on `POST /auth/login` |

---

## Authentication & Demo Accounts

Protected routes require an `Authorization: Bearer <accessToken>` header obtained from `POST /auth/login`. The gateway verifies the token, rejects unauthorized requests before proxying, strips any client-supplied identity headers, and injects trusted `X-User-Id` and `X-User-Role` headers for downstream services.

### Seeded Demo Users (`gateway/src/config.js`)

| User ID (`sub`) | Username | Password | Role | Access Scope |
| :--- | :--- | :--- | :--- | :--- |
| `u1` | `alice` | `alice123` | `user` | Browse products, manage own cart, create/cancel own orders |
| `u2` | `bob` | `bob123` | `user` | Browse products, manage own cart, create/cancel own orders |
| `u99` | `admin` | `admin123` | `admin` | Full user access plus Product catalog management (`POST`, `PUT`, `DELETE /api/products`) |

> **Warning:** Plaintext demo accounts in `gateway/src/config.js` exist strictly for local lab demonstrations. See [Security & Production Considerations](#security--production-considerations).

---

## API Reference

All client requests should target the API Gateway at `http://localhost:8080`.

### Gateway Route & Access Policy

| Public Path | Method(s) | Upstream Target | Internal Path | Access Level |
| :--- | :--- | :--- | :--- | :--- |
| `/auth/login` | `POST` | Gateway | — | Public *(10 req/min limit)* |
| `/auth/me` | `GET` | Gateway | — | Authenticated (`user`) |
| `/healthz` | `GET` | Gateway | — | Public *(liveness)* |
| `/health` | `GET` | Gateway → All services | `/health` | Public *(readiness)* |
| `/api/products/**` | `GET` | `product-service` | `/products/**` | Public |
| `/api/products/**` | `POST`, `PUT`, `DELETE` | `product-service` | `/products/**` | Admin (`admin`) |
| `/api/cart/**` | All | `cart-service` | `/cart/**` | Authenticated (`user`) |
| `/api/orders/**` | All | `order-service` | `/orders/**` | Authenticated (`user`) |
| `/internal/**` | Any | Blocked (`404` / `400 BAD_PATH`) | — | Never reachable externally |

---

### Gateway Endpoints (Auth & Health)

| Method | Path | Auth | Request Body | Success Response | Error Codes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/auth/login` | Public | `{ "username", "password" }` | `200` `{ accessToken, tokenType, expiresIn }` | `401 INVALID_CREDENTIALS`, `429 TOO_MANY_REQUESTS` |
| `GET` | `/auth/me` | Bearer (`user`) | — | `200` Decoded JWT claims (`sub`, `username`, `role`, `iat`, `exp`) | `401 UNAUTHORIZED` |
| `GET` | `/healthz` | Public | — | `200` `{ "status": "UP" }` | — |
| `GET` | `/health` | Public | — | `200` `{ gateway, status: "UP", services }` | `503` (`status: "DEGRADED"`) |

---

### Product Service Endpoints

*Initial seed data includes 5 products: Mechanical Keyboard, Wireless Mouse, USB-C Hub 7-in-1, 27" Monitor, and Laptop Stand.*

| Method | Path | Auth | Body / Query | Success Response | Error Codes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/products` | Public | `?q=&limit=20&offset=0` (`limit` max `100`) | `200` `{ data[], limit, offset }` | — |
| `GET` | `/api/products/:id` | Public | — | `200` Product object | `404 PRODUCT_NOT_FOUND` |
| `POST` | `/api/products` | Bearer (`admin`) | `{ "name", "description"?, "price", "stock"? }` | `201` Created product | `400 VALIDATION_ERROR`, `401`, `403` |
| `PUT` | `/api/products/:id` | Bearer (`admin`) | Any subset of `name`, `description`, `price`, `stock` | `200` Updated product | `400 VALIDATION_ERROR` / `NO_FIELDS_TO_UPDATE`, `404` |
| `DELETE` | `/api/products/:id` | Bearer (`admin`) | — | `204 No Content` | `404 PRODUCT_NOT_FOUND`, `401`, `403` |

---

### Cart Service Endpoints

| Method | Path | Auth | Request Body | Success Response | Error Codes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/cart` | Bearer (`user`) | — | `200` `{ userId, items[], total, degraded }` | `401` |
| `POST` | `/api/cart/items` | Bearer (`user`) | `{ "productId": int, "qty": int }` *(default `qty: 1`)* | `201` `{ productId, qty }` | `400 VALIDATION_ERROR`, `404 PRODUCT_NOT_FOUND`, `409 INSUFFICIENT_STOCK`, `503` |
| `PATCH` | `/api/cart/items/:productId` | Bearer (`user`) | `{ "qty": int }` *(`0` removes item)* | `200` `{ productId, qty }` | `400 VALIDATION_ERROR`, `404 ITEM_NOT_IN_CART` |
| `DELETE` | `/api/cart/items/:productId` | Bearer (`user`) | — | `204 No Content` | `404 ITEM_NOT_IN_CART` |
| `DELETE` | `/api/cart` | Bearer (`user`) | — | `204 No Content` *(empties cart)* | `401` |

---

### Order Service Endpoints

| Method | Path | Auth | Headers | Success Response | Error Codes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/orders` | Bearer (`user`) | Optional: `Idempotency-Key: <uuid>`, `X-Simulate-Payment: fail` | `201` Created order (`CONFIRMED`) with `items[]`<br/>`200` Replayed order (`Idempotent-Replayed: true`) | `400 CART_EMPTY`, `402 PAYMENT_DECLINED`, `409 INSUFFICIENT_STOCK`, `502 CART_READ_FAILED`, `503 PRICING_UNAVAILABLE` / `PRODUCT_SERVICE_UNAVAILABLE` |
| `GET` | `/api/orders` | Bearer (`user`) | — | `200` `{ data[] }` (authenticated user's orders, newest first) | `401` |
| `GET` | `/api/orders/:id` | Bearer (`user`) | — | `200` Order object with `items[]` | `401`, `404 ORDER_NOT_FOUND` *(also returned if owned by another user)* |
| `POST` | `/api/orders/:id/cancel` | Bearer (`user`) | — | `200` Order with status `CANCELLED` (stock released) | `404 ORDER_NOT_FOUND`, `409 ORDER_NOT_CANCELLABLE`, `502 STOCK_RELEASE_FAILED` |

---

### Internal Stock API (Internal Network Only)

These endpoints live on `product-service:3001` and are strictly unreachable from outside the Docker `backend` network:

| Method | Path | Request Body | Response | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/internal/stock/reserve` | `{ "orderRef": "order-1", "items": [{ "productId": 2, "qty": 2 }] }` | `201 RESERVED` / `200` (`replayed: true`) / `409 INSUFFICIENT_STOCK` | Atomic transaction (`WHERE stock >= ?`), idempotent by `orderRef` |
| `POST` | `/internal/stock/release` | `{ "orderRef": "order-1" }` | `200 RELEASED` / `200` (`replayed: true`) / `404 RESERVATION_NOT_FOUND` | Saga compensation, idempotent by `orderRef` |

---

### Quick API Walkthrough (`curl`)

> **Windows Tip:** Run these commands in **Git Bash** or **WSL** (PowerShell quotes JSON differently), or import the requests into Postman / Thunder Client.

```bash
GW=http://localhost:8080

# 1. Authenticate as a regular user (alice) and admin
TOKEN=$(curl -s -X POST "$GW/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"alice123"}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0,"utf8")).accessToken')

ADMIN=$(curl -s -X POST "$GW/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0,"utf8")).accessToken')

# 2. Browse public product catalog & search
curl -s "$GW/api/products"
curl -s "$GW/api/products?q=Mouse"

# 3. Create a product (403 for alice, 201 for admin)
curl -s -o /dev/null -w "alice -> %{http_code}\n" -X POST "$GW/api/products" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Webcam 4K","price":1590,"stock":10}'

curl -s -X POST "$GW/api/products" \
  -H "Authorization: Bearer $ADMIN" -H "Content-Type: application/json" \
  -d '{"name":"Webcam 4K","price":1590,"stock":10}'

# 4. Add items to alice's cart and view enriched cart
curl -s -X POST "$GW/api/cart/items" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"productId":2,"qty":2}'

curl -s "$GW/api/cart" -H "Authorization: Bearer $TOKEN"

# 5. Place an order with an Idempotency-Key (re-sending returns 200 + Idempotent-Replayed: true)
IDEM_KEY="checkout-demo-001"
curl -s -i -X POST "$GW/api/orders" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Idempotency-Key: $IDEM_KEY"

# View authenticated user's orders
curl -s "$GW/api/orders" -H "Authorization: Bearer $TOKEN"

# 6. Test Saga payment-failure compensation (returns 402 and restores stock)
curl -s -X POST "$GW/api/cart/items" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"productId":1,"qty":1}'

curl -s -X POST "$GW/api/orders" \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Simulate-Payment: fail"

# 7. Verify path traversal protection (returns 400 BAD_PATH)
curl -s --path-as-is -X POST "$GW/api/products/../internal/stock/release" \
  -H "Authorization: Bearer $ADMIN"
```

---

### Standard Error Format & Status Codes

All services return structured JSON error responses:

```json
{
  "error": "VALIDATION_ERROR",
  "details": ["price must be a number >= 0"]
}
```

| HTTP Status | Meaning | Common Error Codes |
| :---: | :--- | :--- |
| `400` | Bad Request / Validation Failure | `VALIDATION_ERROR`, `NO_FIELDS_TO_UPDATE`, `CART_EMPTY`, `BAD_PATH`, `BAD_REQUEST` |
| `401` | Unauthorized | `UNAUTHORIZED`, `INVALID_CREDENTIALS`, `MISSING_USER_ID` |
| `402` | Payment Required | `PAYMENT_DECLINED` |
| `403` | Forbidden | `FORBIDDEN` |
| `404` | Not Found | `ROUTE_NOT_FOUND`, `NOT_FOUND`, `PRODUCT_NOT_FOUND`, `ITEM_NOT_IN_CART`, `ORDER_NOT_FOUND` |
| `409` | Conflict | `INSUFFICIENT_STOCK`, `ORDER_NOT_CANCELLABLE` |
| `429` | Too Many Requests | `TOO_MANY_REQUESTS` |
| `502` | Bad Gateway | `CART_READ_FAILED`, `STOCK_RELEASE_FAILED` |
| `503` | Service Unavailable | `SERVICE_UNAVAILABLE`, `UPSTREAM_UNAVAILABLE`, `CIRCUIT_OPEN`, `PRICING_UNAVAILABLE`, `PRODUCT_SERVICE_UNAVAILABLE` |
| `504` | Gateway Timeout | `GATEWAY_TIMEOUT` |

---

## Architecture Patterns & Resilience

### API Gateway Security & Observability

- **Header Allow-Listing:** The proxy forwards only `content-type`, `accept`, `idempotency-key`, and `x-simulate-payment`. Any client-forged `X-User-Id` or `X-User-Role` header is dropped and overwritten from verified JWT claims (`req.user.sub`, `req.user.role`).
- **Path Traversal Prevention:** Normalized target URLs are validated to start with `route.upstreamPrefix`; attempts like `/api/products/../internal/stock/release` are rejected with `400 BAD_PATH`.
- **Distributed Request Tracing:** Every incoming request retains or receives a UUID in `X-Request-Id`, returned to the client, propagated to downstream services, and recorded in single-line JSON access logs (`time`, `reqId`, `method`, `path`, `status`, `ms`, `user`, `upstream`).
- **Two-Level Health Probes:** `/healthz` reports gateway process liveness (used by Docker `HEALTHCHECK`), while `/health` polls every downstream service in parallel (1.5 s timeout) and returns `200 UP` or `503 DEGRADED` with per-service latency.

### Database-per-Service & Atomic Stock Control

- **Schema & Credential Isolation:** Each service connects with its own pool (`connectionLimit: 10`) and MySQL user restricted solely to its own schema.
- **Race-Free Stock Deduction:** Stock reservation uses a single conditional atomic update inside a MySQL transaction:
  ```sql
  UPDATE products SET stock = stock - ? WHERE id = ? AND stock >= ?
  ```
  If any item in an order lacks sufficient stock, the entire transaction rolls back and returns `409 INSUFFICIENT_STOCK`.
- **Price Snapshots:** `order_items` stores the product `name` and `unit_price` at checkout time so future catalog edits never alter historical order totals.

### Fault Tolerance: Timeout, Retry & Circuit Breaker

Implemented in `cart-service/src/lib/http.js` and `order-service/src/lib/http.js`:

- **Timeout:** Every inter-service HTTP call enforces a `2000 ms` `AbortSignal.timeout`.
- **Selective Retries:** Only idempotent calls (`GET` or requests explicitly marked `retry: true`, such as `orderRef`-keyed reserve/release) are retried up to `2` times with exponential backoff (`100 ms`, `200 ms`).
- **Circuit Breaker:**
  - Starts in `CLOSED`.
  - After **3 consecutive failures**, transitions to `OPEN` and fails fast with `503 CIRCUIT_OPEN` for **10 seconds**.
  - After `10 s`, transitions to `HALF_OPEN` and permits a single trial probe; success resets to `CLOSED`, while failure re-opens the circuit.
  - Current breaker states are exposed via each service's `/health` endpoint (`productCircuit` in Cart Service, `circuits: { cart, product }` in Order Service).

### Order Saga Orchestration & Idempotency

Because checkout spans three databases, `order-service` orchestrates a 5-step Saga with idempotent compensation:

```mermaid
flowchart LR
    S1["1. Read Cart<br/>GET /cart"] --> S2["2. Create Order<br/>status: PENDING"]
    S2 --> S3["3. Reserve Stock<br/>POST /internal/stock/reserve<br/>(retry-safe)"]
    S3 --> S4["4. Process Payment<br/>(simulated)"]
    S4 --> S5["5. Confirm Order<br/>CONFIRMED + Clear Cart<br/>(201)"]

    S3 -.->|"409 Out of stock"| F1["FAILED<br/>INSUFFICIENT_STOCK<br/>(no compensation needed)"]
    S3 -.->|"503 / Timeout"| F2["FAILED<br/>PRODUCT_SERVICE_UNAVAILABLE<br/>Compensate: release stock"]
    S4 -.->|"402 Payment failed"| F3["FAILED<br/>PAYMENT_DECLINED<br/>Compensate: release stock"]
```

| Failed Step | Final Order Status | Compensation Action | HTTP Status |
| :--- | :--- | :--- | :---: |
| Cart unreadable / degraded / empty | Not created | None | `502` / `503` / `400` |
| Stock reservation returns `409` | `FAILED` (`INSUFFICIENT_STOCK`) | None (transaction already rolled back in Product Service) | `409` |
| Product Service down or timed out | `FAILED` (`PRODUCT_SERVICE_UNAVAILABLE`) | Idempotent `POST /internal/stock/release` ("just in case") | `503` |
| Payment fails (`X-Simulate-Payment: fail`) | `FAILED` (`PAYMENT_DECLINED`) | Idempotent `POST /internal/stock/release` | `402` |
| Clearing cart fails after confirmation | `CONFIRMED` | None — logged and treated as best-effort | `201` |

**Idempotency Protection:** Sending `Idempotency-Key: <unique-key>` with `POST /api/orders` guarantees at-most-once order creation. Both sequential replays and simultaneous double-click race conditions (handled via `UNIQUE KEY uq_user_idem (user_id, idempotency_key)` and `ER_DUP_ENTRY` recovery) return `200 OK` with header `Idempotent-Replayed: true` and the original order payload.

---

## Automated End-to-End Tests

The repository includes an automated E2E test suite ([`tests/e2e.mjs`](./tests/e2e.mjs)) that runs **26 checks** exclusively through the API Gateway:

```bash
# Default target: http://localhost:8080
node tests/e2e.mjs

# Optional: override gateway URL
GATEWAY_URL=http://localhost:8081 node tests/e2e.mjs
```

The test suite verifies:
- **Gateway Routing & Security:** Aggregated `/health`, public product listing, `X-Request-Id` propagation, `404` unknown route handling, and blocking external access to `/internal/**`.
- **Auth & Access Control:** Rejecting unauthenticated requests (`401`), invalid credentials (`401`), RBAC enforcement (`403` for non-admin product creation, `201` for admin), payload validation (`400`), and preventing `X-User-Id` header spoofing.
- **Cart Operations:** Adding items, stock overflow protection (`409`), unknown product lookup (`404`), and live product price enrichment.
- **Saga, Compensation & Idempotency:** Payment failure rollback (`402` + stock restoration), successful checkout (`201 CONFIRMED`, stock deduction, cart cleared), idempotent replay (`200` with same order ID), cross-user order isolation (`404`), concurrent out-of-stock handling (`409`), and order cancellation (`CANCELLED` + stock release).

Expected output:

```text
Result: 26 passed, 0 failed
```

---

## Resilience Verification (Chaos Experiments)

Run these targeted experiments once the Docker Compose stack is healthy:

1. **Degraded Health & Graceful Cart Degradation:**
   ```bash
   docker compose stop product-service
   curl -s http://localhost:8080/health                      # 503 DEGRADED (product: DOWN)
   curl -s http://localhost:8080/api/cart -H "Authorization: Bearer $TOKEN"   # 200 with degraded: true
   curl -s -X POST http://localhost:8080/api/orders -H "Authorization: Bearer $TOKEN"  # 503 PRICING_UNAVAILABLE
   ```
2. **Trip the Circuit Breaker (`CLOSED` → `OPEN`):**
   - Call `GET /api/cart` 3 times while `product-service` is stopped, then inspect the circuit state:
     ```bash
     docker compose exec cart-service wget -qO- http://localhost:3002/health
     # Expect: "productCircuit": "OPEN"
     ```
3. **Automatic Recovery (`OPEN` → `HALF_OPEN` → `CLOSED`):**
   ```bash
   docker compose start product-service
   # Wait ~10 seconds (resetTimeoutMs), call GET /api/cart again, then verify productCircuit returns to "CLOSED"
   ```
4. **Saga Compensation on Payment Failure:**
   - Note current stock via `GET /api/products/1`, add item `1` to cart, checkout with `-H "X-Simulate-Payment: fail"`, confirm `402 PAYMENT_DECLINED`, and verify stock in `GET /api/products/1` is restored.
5. **Idempotent Order Replay:**
   - Send `POST /api/orders` twice with the same `Idempotency-Key` header; verify the first returns `201`, the second returns `200` with `Idempotent-Replayed: true`, and both share the exact same order `id`.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| `ER_ACCESS_DENIED_ERROR` | `db/init/01-init.sql` did not run (e.g., reused existing MySQL volume) or wrong credentials | Run `docker compose down -v && docker compose up -d --build` (init scripts only run on a fresh volume). |
| `ECONNREFUSED` inside containers | Service connecting to `localhost` or host port `3307` instead of `mysql:3306` | Ensure `DB_HOST=mysql` and `DB_PORT=3306` for containerized services. |
| Port `3307` or `8080` already in use | Another local app or MySQL instance is bound to the port | Change the left-hand host port in `docker-compose.yml` (e.g., `"8081:8080"`). |
| Gateway returns `503 SERVICE_UNAVAILABLE` | Target service container is down, unhealthy, or misconfigured | Inspect with `docker compose ps` and `docker compose logs <service>`. |
| `price` returned as string (`"690.00"`) | `mysql2` returns `DECIMAL` columns as strings by default | Keep `decimalNumbers: true` enabled in `mysql.createPool(...)`. |
| `401 Invalid token` / `Token expired` after restart | `JWT_SECRET` changed or token TTL elapsed | Set a persistent `JWT_SECRET` in `.env` and re-authenticate via `POST /auth/login`. |
| `curl` JSON examples fail on Windows | Windows PowerShell handles single quotes differently than POSIX shells | Run `curl` commands in Git Bash / WSL, or test using Postman / Thunder Client. |

---

## Security & Production Considerations

This project is designed as a structured DevOps & Microservices architecture lab. Before deploying a similar design to production, address the following:

- **Dedicated Identity Provider / Auth Service:** Replace in-memory plaintext `demoUsers` with a dedicated Auth Service using salted password hashing (`bcrypt` or `argon2id`), refresh token rotation, and revocation.
- **Secret Management:** Inject `JWT_SECRET` and database credentials via a secrets manager or Docker/Kubernetes secrets—never rely on fallback defaults.
- **Zero-Trust Internal Communication:** Currently downstream services trust `X-User-Id` based on internal Docker network isolation. In production, enforce defense-in-depth with **mTLS** (e.g., a service mesh), a shared signed internal header (`X-Internal-Token`), or end-to-end JWT validation.
- **Network Exposure:** Restrict the MySQL host port mapping to localhost (`127.0.0.1:3307:3306`) or remove it completely in production environments.
- **Observability & CI/CD:** Add Prometheus metrics (`/metrics`), OpenTelemetry tracing, OpenAPI/Swagger documentation, unit/integration test suites, and automated CI pipelines.
