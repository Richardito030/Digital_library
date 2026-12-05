# Digital Library

> A full-stack digital library system for managing a book catalog and student loans, built with **Flutter** (frontend) and **AdonisJS 6 + MySQL** (REST API backend), with external catalog search powered by the **Open Library** API.

---

## Table of Contents

1. [General Description](#1-general-description)
2. [Project Objectives](#2-project-objectives)
3. [Team Members](#3-team-members)
4. [Responsibilities and Contributions](#4-responsibilities-and-contributions)
5. [Technologies Used](#5-technologies-used)
6. [Software Architecture and Project Structure](#6-software-architecture-and-project-structure)
7. [Main System Functionalities](#7-main-system-functionalities)
8. [Installation and Configuration](#8-installation-and-configuration)
9. [Database Configuration](#9-database-configuration)
10. [REST API Endpoints](#10-rest-api-endpoints)
11. [Running the Backend and Frontend](#11-running-the-backend-and-frontend)
12. [Screenshots](#12-screenshots)
13. [Testing](#13-testing)
14. [Project Conclusions](#14-project-conclusions)

---

## 1. General Description

**Digital Library** is a client–server application that digitizes the basic workflow of a school library. Students can browse the catalog and request loans; administrators manage the book inventory, approve or reject loan requests, register returns, and monitor the system through a dashboard.

The system is split into two independent projects:

| Project | Role | Stack |
|---|---|---|
| `digital_library_api` | REST API, business rules, authentication, database access | AdonisJS 6, TypeScript, Lucid ORM, MySQL |
| `digital_library` | Cross-platform client application | Flutter (Dart), Material 3 |

Books can be added manually or imported from the public **Open Library** catalog, which keeps the library's collection easy to grow without typing every record by hand.

---

## 2. Project Objectives

**General objective**

Design and build a functional, secure, and maintainable digital library system that separates a mobile/web client from a REST API, applying the software architecture and coding standards studied in the course.

**Specific objectives**

- Implement token-based authentication with two roles: `student` and `admin`.
- Provide a catalog management module (create, list, view, update books).
- Implement a loan workflow with explicit states: `pending → approved → returned` (or `rejected`).
- Guarantee data consistency using database transactions and row locking, so that a book's available copies are never over-allocated.
- Integrate an external REST API (Open Library) to search and import books.
- Validate all incoming data on the server side.
- Build a responsive Flutter client that consumes the API.
- Document the system and its API for easy installation and maintenance.

---

## 3. Team Members

| # | Full name |
|---|---|
| 1 | Ricardo Rodriguez Alarcon |
| 2 | Bruno Sebastian Diaz Galvan |
| 3 | Jose Luis Guzman Perez |
| 4 | Alexander Tinoco Sanchez |

---

## 4. Responsibilities and Contributions

| Team member | Responsibilities and contributions |
|---|---|
| **Ricardo Rodriguez Alarcon** | Backend lead: AdonisJS project setup, database design and migrations, authentication (register/login/logout with access tokens), and role-based authorization. |
| **Bruno Sebastian Diaz Galvan** | Loan module: loan service with transactional state transitions (`pending`, `approved`, `rejected`, `returned`), copy-availability control, 14-day due dates, and the admin dashboard endpoint. |
| **Jose Luis Guzman Perez** | Frontend lead: Flutter application, login/registration screen, catalog, history, admin views (requests, users, dashboard), and API client (`Api` class). |
| **Alexander Tinoco Sanchez** | External integration and quality: Open Library service (search, caching, rate limiting, import), input validators, unit tests, and project documentation. |

> All members took part in design decisions, code reviews, integration testing, and the final documentation.

---

## 5. Technologies Used

### Backend (`digital_library_api`)

| Technology | Purpose |
|---|---|
| Node.js (v20+ recommended) | Runtime |
| TypeScript ~5.8 | Typed language |
| AdonisJS 6 (`@adonisjs/core`) | Web framework (MVC-style, routing, middleware) |
| Lucid ORM (`@adonisjs/lucid`) | Database access, migrations, seeders, query builder |
| `@adonisjs/auth` | Authentication with database-backed access tokens |
| `@adonisjs/cors` | Cross-origin resource sharing |
| VineJS (`@vinejs/vine`) | Request validation |
| MySQL + `mysql2` | Relational database and driver |
| Luxon | Date/time handling |
| Japa (`@japa/runner`, `@japa/api-client`, `@japa/assert`) | Testing |
| ESLint + Prettier | Linting and formatting |

### Frontend (`digital_library`)

| Technology | Purpose |
|---|---|
| Flutter / Dart (SDK ^3.14) | Cross-platform UI (web, Android, iOS, desktop) |
| Material 3 | Design system |
| `http` package | REST client |
| `flutter_test` | Unit testing |

### External services

- **Open Library Search API** (`openlibrary.org`) — book search and cover images.

---

## 6. Software Architecture and Project Structure

### Architecture

The system follows a **client–server, layered architecture**:

```
┌──────────────────────┐   HTTP / JSON    ┌────────────────────────────┐     SQL     ┌─────────┐
│  Flutter client      │ ───────────────► │  AdonisJS 6 REST API       │ ──────────► │  MySQL  │
│  (UI + Api class)    │ ◄─────────────── │  Routes → Middleware →     │ ◄────────── │         │
│  Bearer token auth   │                  │  Controller → Services /   │             └─────────┘
└──────────────────────┘                  │  Queries → Models / DB     │
                                          └─────────────┬──────────────┘
                                                        │ HTTPS
                                                        ▼
                                                ┌───────────────┐
                                                │  Open Library │
                                                └───────────────┘
```

Backend layers:

- **Routes** (`start/routes.ts`) — all endpoints are grouped under the `/api` prefix; every route except register/login is protected by the `auth` middleware.
- **Controller** (`LibraryController`) — handles HTTP concerns, role checks, and response codes.
- **Validators** (VineJS) — validate and normalize request bodies and query strings.
- **Services** — business logic: `LoanService` (loan state machine inside transactions) and `OpenLibraryService` (external API with cache and throttling).
- **Queries** (`LibraryQueries`) — reusable read queries (catalog and loan listings).
- **Models** — Lucid models: `User`, `Book`, `Loan`.

### Project structure

```
.
├── digital_library/                 # Flutter frontend
│   ├── lib/
│   │   ├── main.dart                # App entry point and Material 3 theme
│   │   ├── core/
│   │   │   └── api.dart             # HTTP client (base URL, Bearer token, error handling)
│   │   └── features/
│   │       └── library_page.dart    # Login, catalog, history, admin views
│   ├── test/
│   │   └── api_test.dart            # Client unit tests
│   ├── web/ android/ ios/ linux/ macos/ windows/   # Platform targets
│   └── pubspec.yaml
│
└── digital_library_api/             # AdonisJS backend
    ├── app/
    │   ├── controllers/
    │   │   └── library_controller.ts
    │   ├── middleware/              # auth, JSON enforcement, container bindings
    │   ├── models/                  # user.ts, book.ts, loan.ts
    │   ├── queries/
    │   │   └── library_queries.ts
    │   ├── services/
    │   │   ├── loan_service.ts
    │   │   └── open_library_service.ts
    │   ├── validators/
    │   │   └── library.ts
    │   └── exceptions/handler.ts
    ├── config/                      # app, auth, cors, database, hash, logger, bodyparser
    ├── database/
    │   ├── migrations/              # users, access tokens, books/loans
    │   └── seeders/demo_seeder.ts   # Demo users and sample book
    ├── start/                       # routes.ts, kernel.ts, env.ts
    ├── tests/unit/open_library.spec.ts
    ├── .env.example
    └── package.json
```

---

## 7. Main System Functionalities

### Authentication and roles
- Student self-registration (new accounts always receive the `student` role).
- Login with email and password; passwords are hashed with **scrypt**.
- Token-based sessions (`Authorization: Bearer <token>`) and logout that revokes the token.
- Role-based access control: `student` vs. `admin`.

### Student features
- Browse the library catalog.
- Search the Open Library catalog.
- Request a loan for a book (only one active — pending or approved — request per book per student).
- View personal loan history.

### Administrator features
- Create and edit books (title, author, number of copies).
- Import books from Open Library, including cover images.
- Review all loan requests: **approve**, **reject**, or **register the return**.
- List registered users.
- View a dashboard with total books, total users, and loan counts per status.

### Business rules and data integrity
- Loan states follow a strict flow: `pending → approved → returned`, or `pending → rejected`. Invalid transitions return `409 Conflict`.
- A loan cannot be approved if no copies are available.
- Approved loans receive a **14-day due date**; returns record the return timestamp.
- A book's copy count cannot be reduced below its number of active loans.
- Loan operations use **transactions with row locks (`FOR UPDATE`)** to prevent race conditions.
- External catalog queries are **cached (5 minutes)** and **rate-limited** (≈1 request per 1.1 s, 8-second timeout) to respect the Open Library service; the API returns `503` if the provider is unavailable.
- Administrators cannot request loans (students only).

---

## 8. Installation and Configuration

### Prerequisites

| Tool | Version |
|---|---|
| Node.js | 20 LTS or later |
| npm | 10 or later |
| MySQL | 8.x (MariaDB-compatible) |
| Flutter SDK | Stable channel with Dart ^3.14 |
| Git | Any recent version |

### 1. Get the code

```bash
git clone <repository-url>
cd <repository-folder>
```

### 2. Backend setup

```bash
cd digital_library_api
npm install
cp .env.example .env
node ace generate:key        # fills APP_KEY in .env
```

Edit `.env` with your own values:

```env
TZ=UTC
PORT=3333
HOST=localhost
LOG_LEVEL=info
APP_KEY=<generated-by-ace>
NODE_ENV=development
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=<your-mysql-password>
DB_DATABASE=app
```

### 3. Frontend setup

```bash
cd ../digital_library
flutter pub get
```

The frontend reads the API address from a compile-time variable named `API_URL`, which defaults to `http://localhost:3333/api`.

---

## 9. Database Configuration

The project uses **MySQL** through Lucid ORM (`mysql2` driver).

### 1. Create the database

```sql
CREATE DATABASE app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

> Use the same name you set in `DB_DATABASE`.

### 2. Run migrations

```bash
cd digital_library_api
node ace migration:run
```

### 3. (Optional) Load demo data

```bash
node ace db:seed
```

The seeder is disabled when `NODE_ENV=production`. It creates:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@library.test` | `DemoAdmin123!` |
| Student | `student@library.test` | `DemoStudent123!` |

It also adds a sample book (*The Hobbit*, 3 copies).

> ⚠️ These credentials are for local demos only. Never seed or reuse them in production.

### Database schema

**`users`**

| Column | Type | Notes |
|---|---|---|
| `id` | INT, PK, auto-increment | |
| `full_name` | VARCHAR(255), nullable | |
| `email` | VARCHAR(254), unique | |
| `password` | VARCHAR(255) | scrypt hash |
| `role` | VARCHAR(20) | `student` (default) or `admin` |
| `created_at`, `updated_at` | TIMESTAMP | |

**`auth_access_tokens`**

| Column | Type | Notes |
|---|---|---|
| `id` | INT, PK | |
| `tokenable_id` | INT, FK → `users.id` | `ON DELETE CASCADE` |
| `type`, `name`, `hash`, `abilities` | | Token metadata and hash |
| `created_at`, `updated_at`, `last_used_at`, `expires_at` | TIMESTAMP | |

**`books`**

| Column | Type | Notes |
|---|---|---|
| `id` | INT, PK | |
| `title` | VARCHAR(255) | |
| `author` | VARCHAR(255) | |
| `external_key` | VARCHAR(255), unique, nullable | Open Library work key (e.g. `/works/OL123W`) |
| `cover_url` | VARCHAR(500), nullable | |
| `copies` | INT UNSIGNED | Total copies owned |
| `created_at`, `updated_at` | TIMESTAMP | |

**`loans`**

| Column | Type | Notes |
|---|---|---|
| `id` | INT, PK | |
| `user_id` | INT, FK → `users.id` | |
| `book_id` | INT, FK → `books.id` | |
| `status` | ENUM | `pending` (default), `approved`, `rejected`, `returned` |
| `due_at` | TIMESTAMP, nullable | Set on approval (+14 days) |
| `returned_at` | TIMESTAMP, nullable | Set on return |
| `created_at` | TIMESTAMP | |

Indexes: `(book_id, status)` and `(user_id, status)`.

**Relationships:** a user has many loans; a book has many loans.

---

## 10. REST API Endpoints

**Base URL:** `http://localhost:3333/api`

All requests and responses use JSON. Protected endpoints require the header:

```
Authorization: Bearer <token>
```

### Authentication

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/auth/register` | Public | Register a new student account. Body: `fullName`, `email`, `password` (min. 8 chars). Returns `201` with the user `id`; `409` if the email already exists. |
| POST | `/auth/login` | Public | Authenticate. Body: `email`, `password`. Returns `{ "token": "..." }`. |
| POST | `/auth/logout` | Authenticated | Revoke the current token (`204`). |

### Users

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/users/me` | Authenticated | Current user profile (`id`, `full_name`, `email`, `role`). |
| GET | `/users` | Admin | List users (up to 200). |

### Books

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/books` | Authenticated | List catalog, ordered by title (up to 200). |
| GET | `/books/:id` | Authenticated | Get a single book (`404` if not found). |
| POST | `/books` | Admin | Create a book. Body: `title`, `author`, `copies` (1–1000). |
| PATCH | `/books/:id` | Admin | Update a book. `409` if `copies` is lower than the number of active loans. |
| GET | `/external-books/search?q=term` | Authenticated | Search Open Library (min. 2 characters). `503` if the provider is unavailable. |
| POST | `/books/import` | Admin | Import an Open Library book. Body: `key` (e.g. `/works/OL45804W`), `copies`. `409` if already imported. |

### Loans

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/loans` | Student | Request a loan. Body: `bookId`. Returns `201` with status `pending`; `409` if an active request already exists. |
| GET | `/loans/me` | Authenticated | Loan history of the current user. |
| GET | `/loans` | Admin | All loans with book titles. |
| PATCH | `/loans/:id/approve` | Admin | Approve a pending loan (sets 14-day due date; `409` if no copies available). |
| PATCH | `/loans/:id/reject` | Admin | Reject a pending loan. |
| POST | `/loans/:id/return` | Admin | Register the return of an approved loan. |

### Dashboard

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/dashboard` | Admin | Totals of books and users, and loan counts grouped by status. |

### Common status codes

| Code | Meaning |
|---|---|
| 200 / 201 / 204 | Success / created / no content |
| 401 | Missing or invalid token |
| 403 | Insufficient role (e.g. `Administrator required`) |
| 404 | Resource not found |
| 409 | Conflict (duplicate, invalid loan transition, no copies available) |
| 422 | Validation error |
| 503 | External book provider unavailable |

### Example requests

```bash
# Login
curl -X POST http://localhost:3333/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"student@library.test","password":"DemoStudent123!"}'

# List books
curl http://localhost:3333/api/books -H "Authorization: Bearer <token>"

# Request a loan
curl -X POST http://localhost:3333/api/loans \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"bookId":1}'
```

---

## 11. Running the Backend and Frontend

### Backend

```bash
cd digital_library_api

# Development (hot reload)
npm run dev

# Production
npm run build
cd build
npm ci --omit=dev
node bin/server.js
```

The API will be available at **http://localhost:3333**.

### Frontend

With the backend running:

```bash
cd digital_library

# Web (Chrome)
flutter run -d chrome

# Android emulator (the host machine is 10.0.2.2 from the emulator)
flutter run --dart-define=API_URL=http://10.0.2.2:3333/api

# Desktop (Windows example)
flutter run -d windows
```

To point the app at a different backend address:

```bash
flutter run -d chrome --dart-define=API_URL=http://<host>:3333/api
```

### Troubleshooting

- **`E_MISSING_APP_KEY` / app does not start** → run `node ace generate:key`.
- **`ER_ACCESS_DENIED_ERROR`** → check `DB_USER` and `DB_PASSWORD` in `.env`.
- **`Unknown database`** → create the database first (see [Database Configuration](#9-database-configuration)).
- **Flutter Web: approve/reject/edit requests fail with a CORS error** → these use `PATCH`; make sure `'PATCH'` is included in the `methods` list in `config/cors.ts`.
- **Android emulator cannot reach the API** → use `10.0.2.2` instead of `localhost`.

---

## 12. Screenshots

> Place the image files in `docs/screenshots/` and keep the file names below (or update the paths).

### Login and registration
![Login screen](docs/screenshots/screenshot1.jpeg)

### Student — Catalog
![Student catalog](docs/screenshots/screenshot2.jpeg)

### Student — Loan history
![Loan history](docs/screenshots/screenshot3.jpeg)

### Administrator — Add - Catalog
![Add or edit book](docs/screenshots/screenshot4.jpeg)


---

## 13. Testing

**Backend** (Japa):

```bash
cd digital_library_api
npm test
```

Includes a unit test that mocks `fetch` and verifies that `OpenLibraryService` correctly transforms an Open Library response (title, author, cover URL).

**Frontend** (`flutter_test`):

```bash
cd digital_library
flutter test
```

Verifies the default API base URL and that a new client starts unauthenticated.

**Quality tools:** `npm run lint`, `npm run typecheck`, `npm run format`, and `flutter analyze`.

---

## 14. Project Conclusions

The Digital Library project allowed the team to design and implement a complete full-stack system, from the database to a cross-platform user interface, applying the concepts of software architecture, REST API design, and secure development.

**Key achievements**

- A clear separation of concerns between client and server, and inside the backend (routes, controller, validators, services, queries, models).
- A secure authentication flow with hashed passwords, revocable access tokens, and role-based authorization.
- A reliable loan workflow whose consistency is guaranteed by transactions and row-level locking.
- Integration with a third-party API, including caching, throttling, timeouts, and graceful error handling.
- A single Flutter codebase able to target web, mobile, and desktop.

**Lessons learned**

- Defining the data model and business rules early (loan states, copy availability) made the rest of the development straightforward.
- Server-side validation and consistent HTTP status codes simplify frontend error handling.
- Working with external services requires defensive design: rate limits, caching, and fallbacks.
- Teamwork practices such as dividing work by module, code reviews, and shared documentation improve code quality and delivery.

**Possible future improvements**

- Role management and email verification for new users.
- Pagination and filters for the catalog and loan lists.
- Overdue-loan notifications and fines.
- Splitting the single controller into smaller, domain-specific controllers.
- A richer automated test suite (API integration tests and Flutter widget tests).
- Containerization with Docker and a CI/CD pipeline.

---

## License

Academic project — developed for educational purposes.
