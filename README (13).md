# Banking Management System — Clean Architecture, C# Rich Domain Model, EF Core, JWT API

> Four-project .NET banking backend — a rich C# domain model, 15 application services, 83 REST endpoints, EF Core on SQL Server, and JWT bearer authentication.

![C#](https://img.shields.io/badge/C%23-12-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8.0-512BD4)
![SQL Server](https://img.shields.io/badge/SQL%20Server-SSMS%2020-CC2927?logo=microsoftsqlserver&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8.0-512BD4)
![JWT](https://img.shields.io/badge/JWT-Bearer-000000?logo=jsonwebtokens&logoColor=white)





![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8.0-512BD4?style=flat)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8.0-512BD4?style=flat)
![JWT](https://img.shields.io/badge/JWT-Bearer-000000?style=flat&logo=jsonwebtokens&logoColor=white)
---

## Table of Contents

- [Overview](#overview)
- [Core Business Workflows](#Core-Business-Workflows)
- [Architecture Overview](#architecture-overview)
  - [Layer Responsibilities](#layer-responsibilities)
- [Key Engineering Highlights](#key-engineering-highlights)
- [Tech Stack](#tech-stack)
- [Solution Structure](#solution-structure)
- [Security Implementation](#security-implementation)
  - [Implemented Mechanisms](#implemented-mechanisms)
  - [Known Security Limitations (Disclosed)](#known-security-limitations-disclosed)
- [Database & Persistence Highlights](#database--persistence-highlights)
  - [EF Core Configuration (`Bank_Infrastructure`)](#ef-core-configuration-bank_infrastructure)
  - [Repository Pattern (`Bank_Application` contracts + `Bank_Infrastructure` implementations)](#repository-pattern-bank_application-contracts--bank_infrastructure-implementations)
  - [Unit of Work (`Bank_Infrastructure`)](#unit-of-work-bank_infrastructure)
  - [Query Extensions](#query-extensions)
  - [Not Evidenced (Disclosed)](#not-evidenced-disclosed)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Configuration](#configuration)
  - [Migrations & Seed](#migrations--seed)
- [API Documentation](#api-documentation)
  - [Framework and Tooling](#framework-and-tooling)
  - [Endpoint Summary](#endpoint-summary)
  - [Endpoint Groups](#endpoint-groups)
- [Design Decisions & Trade-offs](#design-decisions--trade-offs)
- [Honesty Note — What Is Not Claimed](#honesty-note--what-is-not-claimed)
- [Roadmap / Future Improvements](#roadmap--future-improvements)
  - [Short-Term](#short-term)
  - [Medium-Term](#medium-term)
  - [Long-Term](#long-term)
- [Author / Contact](#author--contact)
- [License](#license)

---

## Overview

**Banking Management System** is a four-project .NET banking platform covering customer and employee identity management, account lifecycle, and financial operations (deposits, withdrawals, account openings, and transfers). Dependencies point inward through the layers: `Bank_Domain` holds the business model with zero outbound dependencies; `Bank_Application` orchestrates use cases and declares repository contracts; `Bank_Infrastructure` implements those contracts with EF Core and SQL Server; and `Bank_API` exposes the HTTP surface.

The domain layer follows a rich domain model — encapsulated entities with guarded state transitions and factory-based construction. The API is protected by JWT bearer authentication and a two-tier authorization system (role-based and resource-ownership policies). Twenty-four database-level unique indexes reinforce business-key uniqueness.

---

## Core Business Workflows

**Account opening** — A `Person` is registered → a `User` is created in `Pending` status → the activation code is verified (`UserService.ActivateAsync`) → an `Account` is opened with a linked `AccountType` and `Currency` via an `OPEN_ACC` operation → the operation is recorded in the `Operation` table and linked 1:1 to the account (`Account.CreatedByOperationId`).

**Atomic financial operations** — Deposit, withdraw, and transfer are orchestrated by `OperationProcessor.ProcessOperation` inside a single `UnitOfWork` transaction: an `Operation` row is created, `Transaction` rows are linked to it, the account balance is debited/credited via domain methods (`_DeductFromBalance`, `_CreditToBalance`), fees and taxes are computed, currency conversion uses `RateInDollar` (`decimal(18, 6)`), and a `TransferOperation` pairs the sender and receiver transactions — all committed or rolled back as one unit.

**Employee & authorization model** — Employees have a self-referencing manager hierarchy (`Employee.ManagerId`). Authorization is two-tier: 4 role-based policies (`AdminOnly`, `EmployeeOrAdmin`, `ClientOrAdmin`, `ClientOnly`) and 5 resource-owner policies (`ClientOwner`, `ClientOwnerOrAdmin`, `ClientOwnerOrEmployeeOrAdmin`, `EmployeeOwnerOrAdmin`, `UserOwnerOrAdmin`) enforced via `AuthorizationHandler<TRequirement, int>` — a client cannot read or modify another client's accounts, transactions, or profile.

---

## Architecture Overview

```mermaid
flowchart LR
    API["Bank_API<br/>ASP.NET Core"]
    APP["Bank_Application<br/>Services · DTOs"]
    INFRA["Bank_Infrastructure<br/>EF Core · SQL Server"]
    DOM["Bank_Domain<br/>Entities · Guards"]
    DB[("SQL Server")]

    API --> APP
    API --> INFRA
    APP --> DOM
    INFRA --> APP
    INFRA --> DOM
    INFRA --> DB
```

**Dependency direction:** dependencies flow inward toward `Bank_Domain`; `Bank_Domain` itself has zero outbound dependencies (0 interfaces declared, 0 repository abstractions, 0 EF configuration files, 0 API endpoints).

### Layer Responsibilities

| Component / Layer | Responsibility |
|---|---|
| `Bank_Domain` | 14 entities · 7 enums · 3 guarded state machines · 14 validated factory methods · 8 `Guard` helpers · 53 public domain behavior methods |
| `Bank_Application` | 15 service / processor classes · 81 public service methods · 57 DTO classes · 14 repository interfaces (104 declared methods) · 2 hasher interfaces · `IUnitOfWork` contract · `OperationProcessor` |
| `Bank_Infrastructure` | 14 `DbSet<T>` · 14 EF entity configurations · 104 repository method implementations across 14 repositories · 2 hasher implementations (BCrypt, SHA-256) · 1 `UnitOfWork` over `IDbContextTransaction` · 17 scoped DI registrations |
| `Bank_API` | 15 `[ApiController]` classes · 83 REST endpoints · JWT bearer authentication · 9 authorization policies (4 role-based, 5 resource-owner-based) · 7 rate-limiting policies (6 used) · 1 `GlobalExceptionMiddleware` · Swagger/OpenAPI |

---

## Key Engineering Highlights

| Area | Verified Implementation |
|---|---|
| Domain model | 14 entities · 7 enums · 3 guarded state machines (Account, Employee, User) · 14 validated factory methods |
| Application layer | 15 service / processor classes · ~18 distinct use-case workflows (approximate grouping) · 57 DTOs |
| Repository layer | 14 contracts · 104 methods · 14 EF Core implementations (exact match) · projection-based reads · `AsNoTracking()` on pagination queries |
| Persistence | 14 `DbSet<T>` · 14 entity configurations · 20 FK relationships · 24 unique indexes · 13 decimal precision configurations |
| Transaction management | 1 `UnitOfWork` (4 methods) wrapping `IDbContextTransaction` · 1 transaction boundary at `OperationProcessor.ProcessOperation` |
| Security hashing | BCrypt for passwords · SHA-256 with `CryptographicOperations.FixedTimeEquals` for refresh-token lookup |
| HTTP surface | 15 controllers · 83 endpoints · 65 authenticated · 18 anonymous · 9 authorization policies (4 role, 5 owner) · 7 rate-limiting policies (6 used) · every endpoint annotated with `[EnableRateLimiting]` and `[ProducesResponseType]` |
| Exception handling | 1 custom `GlobalExceptionMiddleware` — see Security Implementation |
| Pagination | 1 `KeysetPagination<T>` extension using `LastSeenID` + `OrderByDescending` + `Take(N+1)` |

---

## Tech Stack

**Backend**
- C#
- ASP.NET Core (.NET 8.0)
- `Task` / `async` (`System.Threading.Tasks`)

**Persistence**
- Entity Framework Core
- `Microsoft.EntityFrameworkCore.SqlServer`
- SQL Server (managed via SQL Server Management Studio 20)

**Security**
- JWT Bearer (`Microsoft.AspNetCore.Authentication.JwtBearer`)
- BCrypt (`BCrypt.Net.BCrypt`)
- `System.Security.Cryptography.SHA256` + `CryptographicOperations.FixedTimeEquals`

**API & Documentation**
- Swashbuckle (Swagger / OpenAPI)
- `Microsoft.AspNetCore.RateLimiting` (fixed-window, per-user and per-IP partitioning)
- DataAnnotations (`[Required]`, `[Range]`)

**Dependency Injection**
- `Microsoft.Extensions.DependencyInjection`
- `Microsoft.Extensions.Configuration`

---

## Solution Structure

```text
[REPO_NAME]/
├── Bank_Domain/
│   ├── Common/
│   │   └── Guard.cs
│   └── Entities/
│       ├── Account.cs
│       ├── AccountType.cs
│       ├── Client.cs
│       ├── Country.cs
│       ├── Currency.cs
│       ├── Employee.cs
│       ├── Operation.cs
│       ├── OperationType.cs
│       ├── PaymentHistory.cs
│       ├── Person.cs
│       ├── RefreshToken.cs
│       ├── Transaction.cs
│       ├── TransferOperation.cs
│       └── User.cs
├── Bank_Application/
│   ├── Constants/
│   │   └── OperationCodes.cs
│   ├── DTOs/
│   │   └── <57 DTO classes>
│   ├── Interfaces/
│   │   └── <14 repository + 2 hasher + 1 UoW interfaces>
│   └── UseCases/
│       ├── <15 service classes>
│       └── Util/
│           ├── FileHandler.cs
│           └── RandomValue.cs
├── Bank_Infrastructure/
│   ├── DependencyInjection.cs
│   ├── QueryableExtensions.cs
│   ├── Persistence/
│   │   ├── BankDbContext.cs
│   │   └── UnitOfWork.cs
│   ├── Repositories/
│   │   └── <14 repository implementations>
│   └── Security/
│       ├── BCryptHasher.cs
│       └── SHAHasher.cs
└── Bank_API/
    ├── Program.cs
    ├── Controllers/
    │   └── <15 controllers>
    ├── DTOs/
    │   ├── Jwt.cs
    │   └── TokenResponseDTO.cs
    ├── Extensions/
    │   └── <4 extension classes>
    ├── Middlewares/
    │   └── GlobalExceptionMiddleware.cs
    ├── Policies/
    │   ├── Owner/
    │   │   └── <5 requirement + 5 handler pairs>
    │   └── RoleAuthorization/
    │       └── Policies.cs
    └── Services/
        └── JwtService.cs
```

---

## Security Implementation

### Implemented Mechanisms

**JWT bearer authentication** (`Bank_API`)
- `TokenValidationParameters` configured with `ValidateIssuer`, `ValidateAudience`, `ValidateLifetime`, `ValidateIssuerSigningKey`
- `ClockSkew = TimeSpan.Zero`
- Access token lifetime: 10 minutes (`Jwt.ExpiryMinutes` default)
- Refresh token: 7-day lifetime, SHA-256 hashed on storage
- Claims carried: `NameIdentifier` (user ID), custom `OwnerId`, `Email` (carries username), `Role`

**Password storage** (`Bank_Infrastructure`)
- BCrypt via `BCrypt.Net.BCrypt.HashPassword` / `BCrypt.Net.BCrypt.Verify`

**Refresh-token storage** (`Bank_Infrastructure`)
- SHA-256 hash stored; lookup comparison via `CryptographicOperations.FixedTimeEquals`

**Authorization** (`Bank_API`)
- 9 policies:
  - 4 role-based — `AdminOnly`, `EmployeeOrAdmin`, `ClientOrAdmin`, `ClientOnly`
  - 5 resource-owner-based — `ClientOwnerOrEmployeeOrAdmin`, `ClientOwnerOrAdmin`, `ClientOwner`, `EmployeeOwnerOrAdmin`, `UserOwnerOrAdmin`
- Resource-based checks via `AuthorizationHandler<TRequirement, int>` + `[FromServices] IAuthorizationService`
- 65 of 83 endpoints require authentication; 18 are anonymous (login, refresh, logout, account activation, and public reference-data endpoints)

**Rate limiting** (`Bank_API`)
- 7 policies defined, 6 used
- 3 user-partitioned (Light 20/min, Medium 15/min, Heavy 10/min) + 4 IP-partitioned (Auth 5/min, PublicLight 20/min, PublicMedium 15/min, PublicHeavy 10/min)
- Fixed-window limiter with `QueueLimit = 0`
- `OnRejected` returns HTTP 429 with a JSON body

**Error handling** (`Bank_API`)
- `GlobalExceptionMiddleware` maps 5 exception categories to 4 HTTP status codes:
  - `ArgumentException` / `InvalidOperationException` → 400
  - `UnauthorizedAccessException` → 401
  - `KeyNotFoundException` → 404
  - `Exception` → 500

### Known Security Limitations (Disclosed)

- `GlobalExceptionMiddleware` returns `ex.Message` on 500 responses
- No `ILogger` anywhere in the pipeline — exceptions are not logged
- `UseRateLimiter()` is registered after `UseAuthentication()` and `UseAuthorization()`, leaving `[Authorize]` endpoints open to unauthenticated floods before rate limiting applies
- No `UseForwardedHeaders()` middleware — IP-based rate-limit partitions collapse behind reverse proxies
- No `UseHsts()` middleware
- No `X-Content-Type-Options: nosniff` response header
- No account lockout after failed login attempts (rate limiting is per-IP only)
- `ClockSkew = TimeSpan.Zero` — susceptible to clock drift between servers
- `TokenValidationParameters` does not set `ValidAlgorithms`
- File download endpoint passes route parameter to `Path.Combine("C:\Bank\", fileName)` without path sanitization
- Two auth ordering issues in `Bank_Application`:
  - `AuthService.RefreshAsync` saves the new token before validating user status
  - `UserService.ActivateAsync` activates the user before verifying the activation code
- CORS origins hardcoded to `http://localhost:5087` and `https://localhost:7056`

---

## Database & Persistence Highlights

### EF Core Configuration (`Bank_Infrastructure`)

- 14 `DbSet<T>` properties on `BankDbContext`
- 14 entity configurations inside `OnModelCreating` (plus an `OnModelCreatingPartial` hook)
- 20 foreign-key relationships (`HasOne` / `WithMany` or `WithOne` / `HasForeignKey`)
- 24 unique indexes on business keys — including `AccountNumber`, `ClientNumber`, `EmployeeNumber`, `NationalNo`, `Email`, `Phone`, `UserName`, `CurrencyCode`, `CurrencyName`, `CountryName`, `Currency.CountryId`, `OperationCode`, `OperationType.Name`, `PaymentHistory.OperationId`, `RefreshTokenHash`, `TransferOperation.SenderTransactionId`, `TransferOperation.ReceiverTransactionId`, `AccountType.Code`, `AccountType.Name`, `Account.CreatedByOperationId`, `Client.PersonId`, `Client.UserId`, `Employee.PersonId`, `Employee.UserId`
- 27 non-unique indexes across the entity graph
- 13 decimal precision configurations — e.g. `decimal(18, 2)` for monetary values, `decimal(18, 6)` for `RateInDollar`, `decimal(5, 2)` for operation fee/tax/internal-cost fields
- 23 `HasMaxLength` configurations
- 10 `HasDefaultValueSql` defaults (8 × `(sysdatetime())` + 2 × `(NULL)`)

### Repository Pattern (`Bank_Application` contracts + `Bank_Infrastructure` implementations)

- 14 repository contracts · 104 declared methods · 104 implemented methods (exact match)
- Projection-based reads (`Select(...)` to DTOs) with `AsNoTracking()` on pagination queries

### Unit of Work (`Bank_Infrastructure`)

- 1 `UnitOfWork` class implementing `IUnitOfWork` (4 methods: `SaveChangesAsync`, `BeginTransactionAsync`, `CommitTransactionAsync`, `RollbackTransactionAsync`)
- Wraps `IDbContextTransaction`
- Single transaction boundary: `OperationProcessor.ProcessOperation`

### Query Extensions

- 1 `KeysetPagination<T>` extension using `LastSeenID` + `OrderByDescending` + `Take(N+1)`

### Not Evidenced (Disclosed)

- No EF Core migrations (migration file count = 0)
- No `HasData` seed data (seed declaration count = 0)
- No `IDesignTimeDbContextFactory`
- No optimistic concurrency tokens (`[Timestamp]` / `IsRowVersion`) on any entity
- No `CHECK` constraints for value-range validation

---

## Getting Started

### Prerequisites

- .NET SDK **8.0** (ASP.NET Core 8.0)
- SQL Server (managed with **SQL Server Management Studio 20**)

### Configuration

Configuration keys referenced by `Program.cs`:

- `ConnectionStrings:DefaultConnection`
- `Jwt:Issuer`
- `Jwt:Audience`
- `Jwt:Key`
- `Jwt:ExpiryMinutes`
- CORS policy name `BankCors` (origin list is currently hardcoded to `http://localhost:5087` / `https://localhost:7056` in `ServiceCollectionExtensions.AddBankCors`)

Example `appsettings.json` structure:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=BankDb;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Issuer": "BankingManagementSystem",
    "Audience": "BankingClients",
    "Key": "<YOUR_SECRET_KEY_AT_LEAST_32_CHARS>",
    "ExpiryMinutes": 10
  }
}
```

### Migrations & Seed

No `Migrations/` folder and no `HasData` seed are included in the reviewed code. `OperationType` rows with codes `OPEN_ACC`, `DEPOSIT`, `WITHDRAW`, and `TRANSFER` must be seeded externally — these codes are referenced in `Bank_Application.Constants.OperationCodes` and financial operations fail at runtime without them.

---

## API Documentation

### Framework and Tooling

- ASP.NET Core `[ApiController]` controllers
- Swagger / OpenAPI via Swashbuckle (`AddSwaggerGen`, `AddSwaggerUI`)
- JWT Bearer security definition registered in Swagger
- Swagger UI gated by `IsDevelopment()`

### Endpoint Summary

- 15 controllers · 83 REST endpoints
- 65 endpoints require authentication · 18 are anonymous (login, refresh, logout, account activation, and public reference-data endpoints)
- Every endpoint annotated with `[EnableRateLimiting(...)]` and `[ProducesResponseType(...)]`

### Endpoint Groups

| Controller | Base Route | Main Responsibilities |
|---|---|---|
| `AccountsController` | `api/Accounts` | Account retrieval (by id / account number), details, pagination, account lifecycle (activate / freeze / close), deposits, withdrawals |
| `AccountTypesController` | `api/AccountTypes` | Account-type retrieval, pagination, update, creation |
| `AuthController` | `api/Auth` | Login, refresh, logout |
| `ClientsController` | `api/Clients` | Client retrieval, pagination, add client |
| `CountriesController` | `api/Countries` | Country retrieval, pagination, update name, add |
| `CurrenciesController` | `api/Currencies` | Currency retrieval, pagination, update, add |
| `EmployeesController` | `api/Employees` | Employee retrieval, details, pagination, add, status (activate / resign / terminate), manager assignment, salary update |
| `OperationsController` | `api/Operations` | Operation retrieval, details, pagination |
| `OperationTypesController` | `api/OperationTypes` | Operation-type retrieval, pagination, update |
| `PaymentHistoriesController` | `api/PaymentHistories` | Payment-history retrieval, pagination |
| `PeopleController` | `api/People` | Person retrieval, "me" lookup, pagination, add, update |
| `TransactionsController` | `api/Transactions` | Transaction retrieval, pagination (global, by account, by client) |
| `TransferOperationsController` | `api/TransferOperations` | Transfer retrieval, pagination, transfer execution |
| `UploadsController` | `api/Uploads` | Image upload, image retrieval |
| `UsersController` | `api/Users` | User retrieval, "me" lookup, pagination, activation, close, pending, password change |

---

## Design Decisions & Trade-offs

- **Decision:** EF Core Fluent API configuration inside `OnModelCreating` — **Trade-off:** keeps domain entities attribute-free, but concentrates configuration in a single method (mitigated by an `OnModelCreatingPartial` hook)
- **Decision:** private constructors + static `Create` factories across 14 entities — **Trade-off:** enforces invariants at construction, but requires EF Core reflection-based materialization (works by convention; not explicitly configured)
- **Decision:** rich domain model over anemic model — **Trade-off:** better invariant enforcement, but aggregate roots, value objects, and domain events are not modeled
- **Decision:** `decimal` for all monetary fields — **Trade-off:** correct financial precision, but requires explicit precision configuration on 13+ fields
- **Decision:** `UnitOfWork` wrapping `IDbContextTransaction` — **Trade-off:** explicit transaction control, but only `OperationProcessor` uses it; other services rely on repository-level `SaveChangesAsync`
- **Decision:** `OperationData` via `Action<Operation>` delegates — **Trade-off:** decouples the service flow from the `Operation` schema, but obscures the linkage at the call site
- **Decision:** BCrypt for passwords and SHA-256 for refresh tokens — **Trade-off:** correct threat-model separation; SHA-256 with `FixedTimeEquals` provides constant-time comparison without salt (safe for high-entropy inputs)
- **Decision:** key-set pagination (`LastSeenID` + `Take(N+1)`) — **Trade-off:** stable iteration under concurrent inserts, but requires caller to carry `LastSeenID`; the current `KeysetPagination` extension applies `OrderByDescending`, which overrides the caller's ascending `OrderBy`
- **Decision:** resource-based authorization via `AuthorizationHandler<TRequirement, int>` + `[FromServices] IAuthorizationService` — **Trade-off:** no base controller or filter needed, but each protected endpoint must call `AuthorizeAsync` explicitly
- **Decision:** two-tier rate limiting (per user + per IP) — **Trade-off:** appropriate for mixed authenticated/anonymous traffic; the pipeline registers `UseRateLimiter` after `UseAuthentication` / `UseAuthorization`
- **Decision:** custom `GlobalExceptionMiddleware` — **Trade-off:** works across .NET versions, but lacks `ILogger` integration and returns `ex.Message` on 500
- **Decision:** `ClockSkew = TimeSpan.Zero` in JWT validation — **Trade-off:** strict validation, susceptible to clock drift between servers
- **Decision:** `IsDevelopment` boolean parameter to `AddInfrastructureServices` — **Trade-off:** cleaner DI contract, but caller-dependent (currently correctly passed via `builder.Environment.IsDevelopment()`)
- **Decision:** 1:1 FK `Account.CreatedByOperationId` with a unique index — **Trade-off:** semantically correct (one operation creates one account), but population relies on EF relationship fixup

---

## Honesty Note — What Is Not Claimed

**This repository does not claim:** unit or integration tests, EF Core migrations, seed data, optimistic concurrency tokens, `ILogger` observability, idempotency handling, account lockout, containerization, CI/CD, health checks, deployment configuration, or any "production-ready" / "secure" / "tested" label.

**Known gaps (documented in the audit trail):** 57 API-layer findings and 48 cross-project open issues remain open — some are confirmed bugs, others are improvement recommendations. Critical security gaps include: rate limiter runs after authentication, `ex.Message` returned on 500 responses, path traversal in the file-download endpoint, no account lockout, and two auth ordering bugs (`RefreshAsync`, `ActivateAsync`). These are known and remediable — the architecture is correct, but the operational surface is not production-hardened. Unverified items include `Jwt.Key` length, `Jwt:Issuer` / `Jwt:Audience` values, production CORS origins, migration strategy, seed script existence, and the existence of any test project. Only capabilities supported by the reviewed source code are described.

---

## Roadmap / Future Improvements

The items below are drawn from verified defects and pending cross-project dependencies in the reviewed evidence. They represent work that has **not** been implemented.

### Short-Term
- Move `UseRateLimiter()` before `UseAuthentication()` / `UseAuthorization()` to close the unauthenticated DoS window on `[Authorize]` endpoints
- Sanitize `fileName` in the image-download path (use `Path.GetFileName` or a `Path.GetFullPath` containment check)
- Return a generic message on 500 responses; inject `ILogger<GlobalExceptionMiddleware>` and log every exception with a correlation ID
- Add `[Required]` / `[Range]` annotations to the 15+ DTOs that currently lack them (e.g., `CreateAccountDTO`, `CreateTransactionDTO`, `CreateTransferDTO`, `LoginDTO`, `UpdatePasswordDTO`)
- Fix the ordering bugs in `AuthService.RefreshAsync` (validate the user before committing the new token) and `UserService.ActivateAsync` (verify the activation code before transitioning to `Active`)
- Add optimistic concurrency tokens (`RowVersion`) to `Account`, `Employee`, and `User`; handle `DbUpdateConcurrencyException`
- Add `HasData` seed for `OperationTypes` with codes `OPEN_ACC`, `DEPOSIT`, `WITHDRAW`, `TRANSFER`

### Medium-Term
- Add EF Core migrations and an `IDesignTimeDbContextFactory<BankDbContext>` so that `dotnet ef migrations add` runs without requiring the API to be started
- Bind CORS origins to `Cors:AllowedOrigins` in `appsettings.json` (currently hardcoded to `localhost`)
- Add `UseForwardedHeaders()` early in the pipeline so IP-based rate limiting works behind reverse proxies
- Add `UseHsts()` outside development and a global `X-Content-Type-Options: nosniff` header
- Add account lockout after repeated failed login attempts (rate limiting is currently per-IP only)
- Add `Idempotency-Key` support in Deposit, Withdraw, and Transfer flows
- Fix the `KeysetPagination` direction issue (every repository applies `OrderBy(x => x.Id)` before the extension applies `OrderByDescending`)
- Remove the 15 duplicate index pairs (each non-unique index on a column that already has a unique index)
- Add indexes on `Operation.ClientId` and `Operation.PerformedByUserId`
- Add `.Include(a => a.Client)` to `AccountRepository.GetByAccountNumberAsync` (currently returns an `Account` with `Client == null!`)

### Long-Term
- Add a test project (unit + integration) covering domain invariants, state-machine transitions, repository contracts, and API endpoint contracts
- Add a `/health` endpoint (ASP.NET Core health checks)
- Introduce API versioning (`/api/v1/...`)
- Add structured logging with correlation IDs across the pipeline
- Add `ProblemDetails` integration to replace the custom `ErrorResponse` shape
- Consider `EnableRetryOnFailure` on the SQL Server provider for transient-failure resilience
- Consider `SYSUTCDATETIME()` in place of `sysdatetime()` to align the database clock with `DateTime.UtcNow` used for refresh-token expiry
- Register `BCryptHasher` and `SHAHasher` as `Singleton` (both are stateless)
- Wrap `UnitOfWork.RollbackTransactionAsync` in `try / finally` so `_transaction` is disposed even if `RollbackAsync` throws

---

## Author / Contact

- **GitHub:** [@[YOUR_USERNAME]](https://github.com/[YOUR_USERNAME])
- **LinkedIn:** [[YOUR_NAME]](https://linkedin.com/in/[YOUR_HANDLE])
- **Email:** [YOUR_EMAIL]

---

## License

This project is licensed under the **[LICENSE]** License — see the `LICENSE` file in the repository root for details.
