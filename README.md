# Bank_Solution — Banking Management System | Clean Architecture .NET Backend

**Retail banking backend exposing 83 REST endpoints over a 14-entity domain, with JWT authentication, policy-based authorization, and EF Core persistence.**

![C#](https://img.shields.io/badge/C%23-.NET%208.0-512BD4?style=flat-square&logo=csharp&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Bearer-black?style=flat-square&logo=jsonwebtokens&logoColor=white)

A retail banking backend for accounts, deposits, withdrawals, transfers, and operations — built with ASP.NET Core and a 14-entity DDD domain.

- Models 14 entities with factory-only construction and private setters; 3 state machines and 8 guard validators enforce invariants at the boundary.
- Exposes 83 REST endpoints across 15 controllers for accounts, clients, employees, operations, and reference data.
- Runs financial workflows (account opening, deposit, withdraw, transfer) through an `OperationProcessor` and a `UnitOfWork` transaction.
- Persists with EF Core over SQL Server: 14 entity configurations, 20 foreign keys, 24 unique indexes, and SQL DTO projections.
- Secures the API with JWT Bearer (HS256), 8 authorization policies, 7 rate-limit policies, and refresh-token rotation.
- Uses BCrypt for passwords, SHA-256 with `FixedTimeEquals` for refresh tokens, and keyset pagination via expression trees.

**Tech:** C#, ASP.NET Core, EF Core, SQL Server, JWT

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture Overview](#architecture-overview)
3. [Key Engineering Highlights](#key-engineering-highlights)
4. [Tech Stack](#tech-stack)
5. [Repository Structure](#repository-structure)
6. [Design Decisions & Trade-offs](#design-decisions--trade-offs)
7. [Getting Started](#getting-started)
8. [API Reference](#api-reference)
9. [Security](#security)

---

## Overview

`Bank_Solution` is a retail banking backend built with ASP.NET Core 8.0 and a 4-project Clean Architecture (Domain, Application, Infrastructure, API). It models 14 domain entities using tactical DDD — factory-only construction, private setters, and state machines — to enforce financial invariants at the entity boundary. The Application layer orchestrates 15 use-case services over a Unit of Work, while the API exposes 83 REST endpoints with JWT authentication, role- and ownership-based authorization policies, and 7 rate-limit policies (18 endpoints are anonymous: auth flows and read-only reference data).

---

## Architecture Overview

### Dependency Direction

`Bank_Domain` has zero project references. `Bank_Application` depends on `Bank_Domain`. `Bank_Infrastructure` depends on both `Bank_Domain` and `Bank_Application` (implementing the repository and hasher interfaces defined in Application). `Bank_API` depends on `Bank_Application` and `Bank_Infrastructure`, and acts as the single composition root in `Program.cs`.

### Component Responsibilities

| Component / Layer | Responsibility |
|---|---|
| **Bank_Domain** | 14 entities, 7 enums, 3 state machines (`Account`, `Employee`, `User`), `RefreshToken` lifecycle (issued → revoked / expired), 8 guard validators (including a generic `INumber<T>` numeric guard), 5 operation codes (`OPEN_ACC`, `DEPOSIT`, `WITHDRAW`, `TRANSFER`, `ACC_PAY`). Factory-only construction + private setters enforce invariants. Pure synchronous domain logic. |
| **Bank_Application** | 15 use-case services, 18 repository/abstraction interfaces, 57 DTOs (+ 4 DTO extensions), 2 utilities (`FileHandler`, `RandomNumber`). Orchestrates the domain via repository interfaces. Implements auth flows (login / refresh / logout), 4 financial use cases (account opening, deposit, withdraw, transfer), keyset pagination, and an `OperationProcessor` pipeline with `IUnitOfWork` transaction wrapping. |
| **Bank_Infrastructure** | 14 EF Core repositories, `UnitOfWork` (ambient EF transaction), BCrypt + SHA-256 hashers, `BankDbContext` with 14 entity configurations, 20 foreign keys, 51 indexes (24 unique + 27 non-unique). Keyset pagination via expression trees. |
| **Bank_API** | 15 controllers, 83 endpoints, 8 authorization policies (4 role + 4 ownership), 7 rate-limit policies, JWT Bearer (HS256, `ClockSkew = TimeSpan.Zero`), Swagger/OpenAPI, CORS, global exception middleware. Single composition root in `Program.cs`. |

---

## Key Engineering Highlights

| Area | Verified Implementation |
|---|---|
| **Domain model** | 14 entities with factory-only construction (`Create`) and private setters; 7 enums; 3 state machines (`Account` Active/Frozen/Closed, `Employee` Active/Resigned/Terminated with `User.Close()` cascade, `User` Pending/Active/Closed); `RefreshToken` lifecycle (issued → revoked / expired); 8 guard validators including generic `Guard.AgainstNegative<T> where T : INumber<T>` |
| **Financial workflows** | 4 financial use cases (account opening, deposit, withdraw, transfer); 5 operation codes; atomic transfer via `TransferOperation` aggregate linking sender and receiver `Transaction` rows |
| **Application orchestration** | 15 use-case services; reusable `OperationProcessor` pipeline (`OperationInfo` + `List<IOperationData>` + `Action<Operation>` link lambdas); 18 repository/abstraction interfaces; `IUnitOfWork` wraps financial operations in ambient EF transactions |
| **Persistence** | EF Core over SQL Server with 14 entity configurations, 20 foreign keys, 51 indexes (24 unique + 27 non-unique); DTO projection in SQL via `.Select(...)`; `AsNoTracking` on read queries |
| **Pagination** | Keyset pagination via `System.Linq.Expressions` — `id < lastSeenId` predicate built at runtime; `Take(RowsPerPage + 1)` look-ahead; `RowsPerPage` capped at 1000 via `[Range(1, 1000)]` on `KeySetPageQueryDTO` |
| **Authentication** | BCrypt password hashing (`BCrypt.Net.BCrypt`); JWT Bearer (HS256, 4 claims: `userId`, custom `ownerId`, `role`, username-as-email); 10-min **default** access-token expiry; `ClockSkew = TimeSpan.Zero`; CSPRNG 64-byte refresh tokens; SHA-256 token storage with `CryptographicOperations.FixedTimeEquals` constant-time verify; 7-day **default** refresh-token expiry; revoke-and-rotate on refresh |
| **Authorization** | 8 policies: 4 role-based (`AdminOnly`, `EmployeeOrAdmin`, `ClientOrAdmin`, `ClientOnly`) + 4 ownership-based (`IAuthorizationHandler<Requirement, int>` comparing JWT `ownerId` claim to route resource ID); 6 of 8 actively used in controllers |
| **Authorization helpers** | `ClaimsPrincipalExtensions` exposes `GetUserId()`, `GetOwnerId()`, `GetRole()` so controllers never read claim strings directly |
| **Rate limiting** | 7 fixed-window per-minute policies: `AuthPolicy` (5/min per IP), per-user `Light` / `Medium` / `Heavy` (20 / 15 / 10 per min), per-IP `PublicLight` / `PublicMedium` / `PublicHeavy` (20 / 15 / 10 per min) with JSON rejection body |
| **Error handling** | `GlobalExceptionMiddleware` mapping `ArgumentException` / `InvalidOperationException` → 400, `KeyNotFoundException` → 404, generic → 500 with `{ ErrorCode, Message }` contract |
| **API surface** | 15 controllers, 83 endpoints, ~80/83 with `ProducesResponseType`, ~10 with `CreatedAtRoute` 201 responses; Swagger UI with Bearer security definition |
| **Uploads** | Image save with 5 MB cap, extension allow-list (`.jpg`, `.jpeg`, `.png`, `.gif`), GUID filenames; bytes / stream / delete helpers in `FileHandler` |

---

## Tech Stack

**Languages**
- C#

**Backend / Server**
- ASP.NET Core Web API (.NET 8.0)

**Data & Persistence**
- EF Core 8.0 (`UseSqlServer`)
- SQL Server

**Security**
- JWT Bearer (`Microsoft.AspNetCore.Authentication.JwtBearer`, `System.IdentityModel.Tokens.Jwt`, `Microsoft.IdentityModel.Tokens`)
- BCrypt (`BCrypt.Net.BCrypt`)
- SHA-256 (`System.Security.Cryptography.SHA256`)
- CSPRNG (`System.Security.Cryptography.RandomNumberGenerator`)

**Interface & Documentation**
- Swagger / OpenAPI (`AddSwaggerGen` with Bearer security scheme)
- ASP.NET Core Rate Limiter (`Microsoft.AspNetCore.RateLimiting`)
- CORS

**Architecture & Patterns**
- Clean Architecture (4-project: Domain, Application, Infrastructure, API)
- Domain-Driven Design (tactical)
- Repository Pattern (14 per-aggregate repositories)
- Unit of Work (`IUnitOfWork` wrapping `Database.BeginTransactionAsync`)
- Factory Method (private constructor + static `Create`)
- Policy-Based Authorization (`IAuthorizationHandler<Requirement, int>`)
- Service-Object / Pipeline (`OperationProcessor` + `IOperationData` link lambdas)
- Keyset Pagination (expression-tree predicate builder)

---

## Repository Structure

```text
Bank_Solution/
├── Bank_Domain/
│   ├── Common/
│   │   └── Guard.cs
│   ├── Constants/
│   │   └── OperationCodes.cs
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
│   ├── DTOs/
│   │   ├── Account/
│   │   ├── AccountType/
│   │   ├── Auth/
│   │   ├── Client/
│   │   ├── Country/
│   │   ├── Currency/
│   │   ├── Employee/
│   │   ├── Operation/
│   │   ├── OperationType/
│   │   ├── Page/KeySetPage/
│   │   ├── PaymentHistory/
│   │   ├── Person/
│   │   ├── Transaction/
│   │   ├── Transfer/
│   │   └── User/
│   ├── Interfaces/
│   │   ├── IAccountRepository.cs
│   │   ├── IAccountTypeRepository.cs
│   │   ├── IClientRepository.cs
│   │   ├── ICountryRepository.cs
│   │   ├── ICurrencyRepository.cs
│   │   ├── IEmployeeRepository.cs
│   │   ├── IHasher.cs                    (contains IBCryptHasher + ISHAHasher)
│   │   ├── IOperationRepository.cs
│   │   ├── IOperationTypeRepository.cs
│   │   ├── IPaymentHistoryRepository.cs
│   │   ├── IPersonRepository.cs
│   │   ├── IRefreshTokenRepository.cs
│   │   ├── ITransactionRepository.cs
│   │   ├── ITransferOperationRepository.cs
│   │   ├── IUnitOfWork.cs
│   │   └── IUserRepository.cs
│   └── UseCases/
│       ├── AccountService.cs
│       ├── AccountTypeService.cs
│       ├── AuthService.cs
│       ├── ClientService.cs
│       ├── CountryService.cs
│       ├── CurrencyService.cs
│       ├── EmployeeService.cs
│       ├── OperationProcessor.cs
│       ├── OperationService.cs
│       ├── OperationTypeService.cs
│       ├── PaymentHistoryService.cs
│       ├── PersonService.cs
│       ├── TransactionService.cs
│       ├── TransferOperationService.cs
│       ├── UserService.cs
│       └── Util/
│           ├── FileHandler.cs
│           └── RandomNumber.cs
├── Bank_Infrastructure/
│   ├── DependencyInjection.cs
│   ├── QueryableExtensions.cs
│   ├── Persistence/
│   │   ├── BankDbContext.cs
│   │   └── UnitOfWork.cs
│   ├── Repositories/
│   │   ├── AccountRepository.cs
│   │   ├── AccountTypeRepository.cs
│   │   ├── ClientRepository.cs
│   │   ├── Common.cs
│   │   ├── CountryRepository.cs
│   │   ├── CurrencyRepository.cs
│   │   ├── EmployeeRepository.cs
│   │   ├── OperationRepository.cs
│   │   ├── OperationTypeRepository.cs
│   │   ├── PaymentHistoryRepository.cs
│   │   ├── PersonRepository.cs
│   │   ├── RefreshTokenRepository.cs
│   │   ├── TransactionRepository.cs
│   │   ├── TransferOperationRepository.cs
│   │   └── UserRepository.cs
│   └── Security/
│       ├── BCryptHasher.cs
│       └── SHAHasher.cs
└── Bank_API/
    ├── Program.cs
    ├── Controllers/
    │   ├── AccountsController.cs
    │   ├── AccountTypesController.cs
    │   ├── AuthController.cs
    │   ├── ClientsController.cs
    │   ├── CountriesController.cs
    │   ├── CurrenciesController.cs
    │   ├── EmployeesController.cs
    │   ├── OperationsController.cs
    │   ├── OperationTypesController.cs
    │   ├── PaymentHistoriesController.cs
    │   ├── PeopleController.cs
    │   ├── TransactionsController.cs
    │   ├── TransferOperationsController.cs
    │   ├── UploadsController.cs
    │   └── UsersController.cs
    ├── DTOs/
    │   ├── JwtOptions.cs
    │   └── TokenResponseDTO.cs
    ├── Extensions/
    │   ├── ApplicationBuilderExtensions.cs
    │   ├── RateLimitingExtensions.cs
    │   └── ServiceCollectionExtensions.cs
    ├── Middlewares/
    │   └── GlobalExceptionMiddleware.cs
    ├── Policies/
    │   ├── Policies.cs
    │   ├── Owner/
    │   │   ├── Client/
    │   │   │   ├── ClientOwner/
    │   │   │   ├── ClientOwnerOrAdmin/
    │   │   │   └── ClientOwnerOrEmployeeOrAdmin/
    │   │   ├── Employee/
    │   │   └── User/
    │   └── RoleAuthorization/
    │       └── Policies.cs
    ├── Services/
    │   └── JwtService.cs
    └── Util/
        └── ClaimsPrincipalExtensions.cs
```

---

## Design Decisions & Trade-offs

- **DDD-Tactical over Anemic Model** — Entities enforce their own invariants (factory-only construction, private setters, behavior methods). *Trade-off*: more code per entity, but stronger guarantees at the boundary.
- **Manual DTO mapping over AutoMapper** — Explicit `.Select(...)` projections in repositories + constructor-based DTO mapping in Application. *Trade-off*: more verbose, zero reflection, compile-time safety.
- **Repository + Unit of Work over raw `DbContext`** — Application depends only on `I*Repository` and `IUnitOfWork` ports. *Trade-off*: more abstraction layers, but Application stays persistence-agnostic.
- **No MediatR / no CQRS handlers** — Use-case services are called directly by controllers. *Trade-off*: simpler mental model, fewer moving parts.
- **Keyset pagination over offset pagination** — Cursor-based pagination via `KeySetPageDTO`. *Trade-off*: no random page access, but predictable performance on deep pages.
- **Resource-based authorization via `IAuthorizationService`** — Owner policies (`ClientOwnerOrAdmin`, `EmployeeOwnerOrAdmin`, etc.) are enforced per-resource, not by route alone. *Trade-off*: extra `AuthorizeAsync` call per request.
- **Two separate hashers** — BCrypt for passwords, SHA-256 with `FixedTimeEquals` for refresh tokens. *Trade-off*: two DI registrations, but passwords and tokens have different threat models.
- **Global exception middleware over per-controller try/catch** — Single mapping point from Application exceptions to HTTP status codes. *Trade-off*: relies on exception types being meaningful across layers.
- **Fluent API in Infrastructure over Data Annotations in Domain** — Zero EF attributes on domain entities. *Trade-off*: mapping lives in Infrastructure, keeping Domain pure.

---

## Getting Started

### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server instance
- `dotnet-ef` CLI tool (`dotnet tool install --global dotnet-ef`, for migrations if added)

### Configuration

`Bank_API` reads configuration from `appsettings.json` / `appsettings.Development.json` or from User Secrets.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=<YOUR_SERVER>;Database=<YOUR_DATABASE>;User Id=<YOUR_USER>;Password=<YOUR_PASSWORD>;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Issuer": "<YOUR_ISSUER>",
    "Audience": "<YOUR_AUDIENCE>",
    "SecretKey": "<YOUR_SECRET_KEY_MIN_32_BYTES>",
    "ExpiryMinutes": 10
  }
}
```

**Recommended: use User Secrets for local development**

```bash
cd Bank_API
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<YOUR_CONNECTION_STRING>"
dotnet user-secrets set "Jwt:SecretKey" "<YOUR_SECRET_KEY_MIN_32_BYTES>"
```

> **JWT section name** — `JwtOptions.SectionName` is `"Jwt"`, and both `AddBankJwtAuthentication` and `JwtService` read from `"Jwt"`. Use `"Jwt"` as the section name in your configuration.

### Database setup

If migrations are added to the repository:

```bash
cd Bank_Infrastructure
dotnet ef database update --startup-project ../Bank_API
```

### Run

```bash
git clone <YOUR_REPOSITORY_URL>
cd Bank_Solution
# populate Bank_API/appsettings.json (or use User Secrets above)
dotnet run --project Bank_API
```

Swagger UI is exposed at `/swagger` in the Development environment.

---

## API Reference

83 endpoints across 15 controllers. Anonymous endpoints are noted per controller. All other endpoints require a valid JWT.

| Controller | Route Prefix | Endpoints | Notable Routes |
|---|---|---|---|
| `AuthController` | `/api/Auth` | 3 | `POST /Login`, `POST /Refresh`, `POST /Logout` (all `[AllowAnonymous]`) |
| `AccountsController` | `/api/Accounts` | 12 | `GET /{id}`, `GET /Number/{accountNumber}`, `GET /{id}/Details`, `GET /Page`, `POST /Add`, `POST /AccountNumber/{accountNumber}/Deposit`, `POST /AccountNumber/{accountNumber}/Withdraw`, `PATCH /{id}/Activate`, `PATCH /{id}/Freeze`, `PATCH /{id}/Close` |
| `AccountTypesController` | `/api/AccountTypes` | 5 | `GET /{id}`, `GET /Code/{code}`, `GET /Page` (anonymous); `POST /Add`, `PUT /{id}` (admin) |
| `ClientsController` | `/api/Clients` | 4 | `GET /{id}`, `GET /ClientNumber/{clientNumber}`, `GET /Page`, `POST /AddClient` |
| `CountriesController` | `/api/Countries` | 5 | `GET /{id}`, `GET /Name/{countryName}`, `GET /Page` (anonymous); `POST /Add`, `PATCH /{countryName}` (admin) |
| `CurrenciesController` | `/api/Currencies` | 7 | `GET /{id}`, `GET /Code/{code}`, `GET /Name/{name}`, `GET /Country/{countryId}`, `GET /Page` (anonymous); `POST /Add`, `PUT /{id}` (admin) |
| `EmployeesController` | `/api/Employees` | 11 | `GET /{id}`, `GET /Number/{number}`, `GET /{id}/Details`, `GET /Page`, `POST /Add`, `PATCH /{id}/Activate`, `PATCH /{id}/Resign`, `PATCH /{id}/Terminate`, `PATCH /{id}/UpdateManager`, `PATCH /{id}/UpdateSalary` (admin) |
| `OperationsController` | `/api/Operations` | 4 | `GET /{id}`, `GET /{id}/Details`, `GET /Page` (admin), `GET /Page/Client/{clientId}` (client or admin) |
| `OperationTypesController` | `/api/OperationTypes` | 4 | `GET /{id}`, `GET /Code/{code}`, `GET /Page` (anonymous); `PUT /{id}` (admin) |
| `PaymentHistoriesController` | `/api/PaymentHistories` | 3 | `GET /{id}`, `GET /Operation/{id}` (employee or admin), `GET /Page` (admin) |
| `PeopleController` | `/api/People` | 7 | `GET /{id}`, `GET /NationalNo/{nationalNo}`, `GET /Me`, `GET /Page`, `POST /Add`, `PUT /{id}`, `PUT /Me/Update` |
| `TransactionsController` | `/api/Transactions` | 4 | `GET /{id}`, `GET /Page` (admin), `GET /Page/AccountNumber/{accountNumber}`, `GET /Page/MyAccount/AccountNumber/{accountNumber}` |
| `TransferOperationsController` | `/api/TransferOperations` | 3 | `GET /{id}`, `GET /Page`, `POST /Transfer` |
| `UploadsController` | `/api/Uploads` | 3 | `POST /Upload`, `GET /GetImage/{fileName}`, `GET /GetImage/MyImage` |
| `UsersController` | `/api/Users` | 8 | `GET /{id}`, `GET /UserName/{userName}`, `GET /Me`, `GET /Page`, `PATCH /Activate` (`[AllowAnonymous]`), `PATCH /Close`, `PATCH /Pending`, `POST /Me/Password` |

---

## Security

### What is implemented

- **Password storage** — BCrypt via `BCrypt.Net.BCrypt` (delegated to `IBCryptHasher`).
- **Refresh-token storage** — 64-byte CSPRNG token, hashed with SHA-256, verified with `CryptographicOperations.FixedTimeEquals` (constant-time).
- **Refresh-token rotation** — old token revoked and new token issued in a single `SaveChangesAsync` call.
- **JWT Bearer authentication** — HS256, 4 claims (`userId`, custom `ownerId`, `role`, username-as-email), 10-minute default expiry, `ClockSkew = TimeSpan.Zero`, `ValidateIssuer` / `ValidateAudience` / `ValidateLifetime` / `ValidateIssuerSigningKey` all enabled.
- **Authorization** — 4 role-based policies (`AdminOnly`, `EmployeeOrAdmin`, `ClientOrAdmin`, `ClientOnly`) and 4 ownership-based policies (`ClientOwnerOrEmployeeOrAdmin`, `ClientOwnerOrAdmin`, `EmployeeOwnerOrAdmin`, `UserOwnerOrAdmin`) implemented as `IAuthorizationHandler<Requirement, int>`.
- **Rate limiting** — 7 fixed-window policies, per-user for authenticated endpoints and per-IP for anonymous endpoints; JSON rejection body.
- **HTTPS redirect** — `app.UseHttpsRedirection()` before CORS and authentication.
- **Anonymous access** — 18 endpoints accept unauthenticated requests: 4 use explicit `[AllowAnonymous]` (Auth/Login, Auth/Refresh, Auth/Logout, Users/Activate), and 14 read-only GETs across the four reference-data controllers (AccountTypes, Countries, Currencies, OperationTypes) have no `[Authorize]` attribute. Write actions on those controllers still require the `AdminOnly` policy. All other endpoints require a valid JWT.
