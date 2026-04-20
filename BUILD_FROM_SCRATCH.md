# MegaStore: Build From Scratch + Concepts Guide

This guide helps you rebuild this project from zero and understand the ideas so you can build a similar app again.

## 1) What this app is

MegaStore is an ASP.NET Core 8 MVC e-commerce app using:
- Entity Framework Core + SQL Server
- ASP.NET Core Identity (users/roles/auth)
- Repository + Unit of Work pattern
- Layered projects:
  - `MegaStore.Web` (UI + startup)
  - `MegaStore.DataAccess` (DbContext, repositories, db initializer)
  - `MegaStore.Entities` (models + interfaces)
  - `MegaStore.Utilities` (constants/helpers/services)

---

## 2) Prerequisites

Install these first:
- .NET SDK 8.x
- SQL Server (or LocalDB on Windows)
- Visual Studio 2022 (or VS Code + C# extension)

Optional tools:
- `dotnet-ef` CLI for manual migration commands

```bash
dotnet tool install --global dotnet-ef
```

---

## 3) Clone and open

```bash
git clone https://github.com/mostafaelsayad745/Mega-Store.git
cd Mega-Store/MegaStore
```

Open solution:
- `MegaStore.sln`

---

## 4) Configure database connection

Edit:
- `MegaStore/MegaStore.Web/appsettings.json`

Update `ConnectionStrings:DefaultConnection` to your SQL Server instance.

Example currently in repo:

```json
"DefaultConnection": "Server=.;Database=MegaStoreTest;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=true"
```

---

## 5) Restore, build, run

From `MegaStore/` (folder containing `MegaStore.sln`):

```bash
dotnet restore MegaStore.sln
dotnet build MegaStore.sln -c Release
dotnet run --project MegaStore.Web/MegaStore.Web.csproj
```

---

## 6) Database creation/migrations behavior

No separate manual DB step is strictly required for first run, because this app calls a DB initializer during startup:
- Applies pending migrations (`Database.Migrate()`)
- Creates default roles
- Creates an admin user if roles do not exist yet

Default seeded admin (from `DbInitializer`):
- Email: `Admin@MegaStore.com`
- Password: `Admin123`

---

## 7) External config (Stripe)

In `MegaStore.Web/appsettings.json`:
- `stripe:SecretKey`
- `stripe:Publishablekey`

You can leave empty while building basic app flow, but fill real keys for payment features.

---

## 8) Key concepts to rebuild another app like this

### A) Layered architecture
- Keep UI, domain models, and data access in separate projects.
- Result: easier maintenance, testing, and scaling.

### B) Repository + Unit of Work
- Repositories encapsulate entity operations.
- Unit of Work coordinates multiple repositories/transactions.
- Result: cleaner controllers and centralized data logic.

### C) EF Core migrations + startup initialization
- Use migrations for schema versioning.
- Apply migrations on startup (or in deployment pipeline).
- Seed required roles/admin safely.

### D) ASP.NET Core Identity
- Built-in auth system for registration/login/roles.
- Role-based authorization for admin/editor/customer areas.

### E) MVC Areas for modular UI
- Split large apps into areas (`Admin`, `Customer`).
- Keeps routes, controllers, and views organized.

### F) DI (Dependency Injection)
- Register DbContext, repositories, and services in `Program.cs`.
- Inject what each class needs instead of manual object creation.

### G) Configuration-first design
- Keep secrets/connection strings in configuration, not hardcoded.
- Use environment-specific settings when needed.

---

## 9) Suggested order to build a new app with same style

1. Create solution with layered projects (Web / Entities / DataAccess / Utilities).
2. Define core models and repository interfaces in `Entities`.
3. Build `DbContext` and repository implementations in `DataAccess`.
4. Add Unit of Work abstraction.
5. Configure DI + SQL Server + Identity in `Program.cs`.
6. Add first migration and DB initializer/seed logic.
7. Implement MVC Areas and feature flows (catalog, cart, orders).
8. Integrate payments/email.
9. Add validation, error handling, logging, and tests.

---

## 10) Quick troubleshooting

- **Build fails due to SDK**: ensure `dotnet --version` is 8.x.
- **DB connection fails**: verify server name and credentials in `appsettings.json`.
- **Migrations not applied**: check startup logs and SQL Server permissions.
- **Auth issues**: verify Identity services and seeded roles/users.
- **Payment issues**: verify Stripe keys and mode (test/live).

---

## 11) One-command local check

```bash
dotnet restore MegaStore.sln && dotnet build MegaStore.sln -c Release && dotnet test MegaStore.sln -c Release
```

(This repository currently has no dedicated test project, but the command is still safe.)
