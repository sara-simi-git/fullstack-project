# Chinese Auction – Full-Stack Web Application

A full-stack e-commerce platform for running a **"Chinese Auction"** (a charity-style raffle where users buy tickets for specific gifts and a winner is drawn for each gift). Built with an **ASP.NET Core 9 REST API**, **SQL Server**, and an **Angular 20** single-page application.

![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-20-DD0031?logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-EF%20Core%209-CC2927)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)

---

## Overview

Users browse gifts donated by donors, add tickets to a basket, and check out. An administrator manages gifts, categories, and donors, runs the raffle for each gift, and views sales analytics. The project emphasizes clean layered architecture, role-based security, and a clear separation between client and server.

## Key Features

**For customers**
- Registration and login with JWT authentication
- Browse gifts; filter by category; search by gift name or donor; sort by price
- Shopping basket: add or remove gifts, choose the number of tickets, check out
- View gifts together with their winners

**For administrators (role-based access)**
- Full CRUD for gifts, categories, and donors
- Random winner selection for a gift (`randomWinner`)
- Sales reports: tickets per gift, list of purchasers, most purchased gift, income statement

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Backend** | C#, ASP.NET Core 9 Web API, Entity Framework Core 9 (Code First + Migrations), SQL Server |
| **Security** | JWT Bearer authentication, role + ownership-based authorization, PBKDF2-HMAC-SHA512 password hashing, rate limiting, strict CORS |
| **Observability** | Serilog (console + rolling file logs), custom request-logging middleware |
| **API docs** | Swagger / OpenAPI with JWT support |
| **Frontend** | Angular 20 (standalone components, signals, built-in control flow), TypeScript, RxJS, Reactive Forms, Angular Router |
| **Client security** | `authGuard` / `adminGuard` with return-URL support, JWT interceptor (own API only), global error interceptor (401 → sign-out, 403, 429, 5xx), automatic sign-out at token expiry |
| **Testing** | Karma + Jasmine (spec scaffolding for components) |

## Architecture

```
┌────────────────────┐   REST / JSON + JWT   ┌─────────────────────────────┐      ┌──────────────┐
│  Angular 20 SPA    │ ────────────────────► │  ASP.NET Core 9 Web API     │ ───► │  SQL Server  │
│  (client/)         │ ◄──────────────────── │  (server/)                  │ ◄─── │  (EF Core)   │
└────────────────────┘                       └─────────────────────────────┘      └──────────────┘
```

**Server – layered design with dependency injection**

```
Controllers  →  Services  →  Repositories  →  DbContext (EF Core)
   (HTTP)     (business)     (data access)       (SQL Server)
        DTOs for API contracts  ·  Interfaces for every service/repository
        Middleware: request logging, rate limiting
```

**Client – feature-based structure**

```
src/app/
├── components/   # login, register, gifts-list, gift-form, single-gift,
│                 # basket, checkOut, donors-list, donor-form, ...
├── services/     # auth (session state via signals), gift, donor, category, purchases
├── core/         # authGuard, adminGuard, jwt + error interceptors,
│                 # notification service, JWT/validation helpers
├── shared/       # toast container
├── models/       # TypeScript models and API contracts
└── environments/ # API base URL per build configuration
```

## API Overview

| Resource | Examples | Access |
|----------|----------|--------|
| **Auth** | `POST /api/Auth/login`, `POST /api/Auth/register` | Public |
| **Gift** | `GET /api/Gift/giftsList`, `GET /api/Gift/GiftsByCategory/{id}`, `GET /api/Gift/SearchGiftByName`, `GET /api/Gift/GiftsOrderByPrice`, `GET /api/Gift/GetGiftsWithWinners` | Public |
| | `POST`, `PUT /{id}`, `DELETE /{id}`, `POST /randomWinner` | Admin |
| **User** | `GET /GetUserById/{id}`, `PUT /{id}` | Own profile, or Admin |
| | `GET /usersList`, `GET /GetUserByEmail/{email}`, `POST`, `DELETE /{id}` | Admin |
| **Category** | `GET /api/Category/categoriesList` | Public |
| | `POST`, `PUT /{id}`, `DELETE /{id}` | Admin |
| **Donor** | all endpoints (`donorsList`, `{id}`, `SearchDonorsByName`, `POST`, `PUT`, `DELETE`) | Admin |
| **Purchases** | `POST /AddGiftToBasket`, `PUT /DeleteGiftFromBasket`, `PUT /CheckOut/{userId}` | Authenticated, **own basket only** |
| | `GET /GetBasket/{userId}` | Own basket, or Admin |
| | `GET /GiftsWithSumTickets`, `/GetAllPurchasers`, `/TheMostPurchasedGift`, `/IncomeStatement` | Admin |

Full interactive documentation is available via Swagger when running in the Development environment.

## Data Model

`User` · `Gift` · `Category` · `Donor` · `Purchases`

- A **Donor** donates many **Gifts**; a **Category** groups many **Gifts**
- A **Purchase** links a **User** to a **Gift** with a ticket count and an open/closed (basket vs. completed) state
- A **Gift** can reference a winning **User**
- Schema is managed with EF Core migrations

## Security

Security was treated as a design requirement, not an afterthought:

| Area | Implementation |
|------|----------------|
| **Password storage** | `PasswordHasher<T>` (PBKDF2-HMAC-SHA512, per-password random salt, 210,000 iterations per OWASP guidance). Hashes are versioned, so parameters can be raised later and existing hashes are **re-hashed transparently on login**. |
| **Legacy migration** | Accounts created before hashing was introduced are verified with a constant-time comparison and upgraded on first successful login. |
| **Authorization** | Admin-only endpoints use role policies. User-scoped endpoints (basket, checkout, profile) compare the route `userId` with the **JWT subject**, which prevents IDOR / horizontal privilege escalation. |
| **Privilege safety** | `IsAdmin` is never accepted from client input; admins cannot delete their own account. |
| **Brute-force protection** | Per-IP fixed-window rate limit on `login` and `register`, plus a global request limiter. |
| **User enumeration** | Uniform login error message and equalized response time for unknown accounts. |
| **Secrets management** | No real secrets in source control. The app **fails fast** if the JWT key is missing or shorter than 32 bytes, and refuses to run the public development placeholder key outside the Development environment. |
| **Transport / browser** | HTTPS redirection and HSTS (non-dev), restrictive CORS (configured origins only), `nosniff` / `X-Frame-Options` / `Referrer-Policy` headers. |
| **Error handling** | No exception objects or stack traces in API responses; unhandled errors return RFC 7807 problem details and are logged with Serilog. |
| **Input validation** | DTO validation, bounded password length (prevents hashing-based DoS), unique e-mail enforcement. |

## Getting Started

### Prerequisites
- [.NET 9 SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) (LTS) and npm
- Angular CLI: `npm install -g @angular/cli`
- SQL Server (LocalDB, Express, or full)

### 1. Clone
```bash
git clone https://github.com/sara-simi-git/CSharp_API-Angular-Project.git
cd CSharp_API-Angular-Project
```

### 2. Run the server
```bash
cd server
dotnet restore
dotnet ef database update      # creates the database and applies the migrations
dotnet run                     # Development profile, API + Swagger on http://localhost:5080
```

No extra configuration is needed for local development: `appsettings.Development.json` contains a **public placeholder** JWT key and the default connection string targets SQL Server LocalDB. The application refuses to start with that placeholder in any other environment.

**Using your own SQL Server?** Override the connection string without touching tracked files:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your connection string>"
```

**Production / any non-Development environment** requires real secrets, supplied via environment variables or a secret store (never committed):

```bash
export JwtSettings__SecretKey="$(openssl rand -base64 48)"
export ConnectionStrings__DefaultConnection="<production connection string>"
export Cors__AllowedOrigins__0="https://your-frontend.example"
```

The allowed front-end origin(s) default to `http://localhost:4200` (`Cors:AllowedOrigins` in `appsettings.json`).

### 3. Run the client
```bash
cd client
npm install
ng serve                       # http://localhost:4200
```

> In development the client calls `http://localhost:5080/api`. The URL is configured per build in `client/src/environments/` (production defaults to a same-origin `/api`).

To access admin features, set `IsAdmin = true` for a user in the database.

## What This Project Demonstrates

- Designing a RESTful API with a clean **Controller → Service → Repository** structure and interface-based dependency injection
- **JWT authentication and role-based authorization** on both server and client (guards + interceptors)
- **EF Core Code First** with migrations and relational modeling
- Custom **ASP.NET Core middleware** (request logging, rate limiting) and structured logging with **Serilog**
- Building a multi-route **Angular SPA** with services, forms, and shared models
- Business logic beyond CRUD: basket and checkout flow, random winner selection, reporting
