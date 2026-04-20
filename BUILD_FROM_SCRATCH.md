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

---

## 12) Class-by-class development reference (what each class does)

Use this as your “don’t forget” map when developing.

### `MegaStore.Web`

#### Startup + shared UI
- `Program.cs`
  - Registers MVC, Razor Pages, EF Core SQL Server, Identity, UnitOfWork, DbInitializer, Session, and Stripe config.
  - Sets Stripe API key, runs startup seeding (`SeedData()`), and defines routes for `Admin` and `Customer` areas.
  - This is the composition root: when adding new services/repositories/middleware, wire them here.

- `Controllers/HomeController.cs` (root controller)
  - Default template controller for landing/privacy/error pages.
  - Mostly framework boilerplate; useful for global/static pages.

- `ViewComponents/ShoppingCartViewComponent.cs`
  - Computes and displays cart item count in layout.
  - Reads from session first; if absent, queries DB and stores count in session.
  - Keeps cart badge accurate across page navigation.

#### Admin controllers
- `Areas/Admin/Controllers/CategoryController.cs`
  - CRUD for categories.
  - Uses `IUnitOfWork.Categories` for list/create/edit/delete.
  - Uses TempData messages after write operations.

- `Areas/Admin/Controllers/ProductController.cs`
  - CRUD for products with category selection.
  - Handles image upload to `wwwroot/Images/Products`.
  - Deletes previous image on update and image file on delete.
  - Serves JSON data (`GetData`) for client-side data tables.

- `Areas/Admin/Controllers/OrderController.cs` (Admin only)
  - Manages order lifecycle and details.
  - Supports order detail updates, processing, shipping, and cancellation/refund.
  - Uses Stripe refund API when payment was approved.
  - Uses `OrderVM` as a bound model for detail/update actions.

- `Areas/Admin/Controllers/UsersController.cs` (Admin only)
  - Lists users (excluding current admin).
  - Toggles lock/unlock by changing `LockoutEnd`.
  - Uses direct `MegaStoreDbContext` access.

- `Areas/Admin/Controllers/DashboardController.cs` (Admin only)
  - Collects aggregate counts (orders, approved orders, users, products).
  - Supplies counts through `ViewBag` for dashboard cards/charts.

#### Customer controllers
- `Areas/Customer/Controllers/HomeController.cs`
  - Product catalog listing with pagination (`X.PagedList`).
  - Product details page and add-to-cart logic.
  - Creates or increments `ShoppingCart` rows and refreshes cart session count.

- `Areas/Customer/Controllers/CartController.cs` (Authorized user)
  - Full cart workflow: view, plus/minus quantity, remove item.
  - Checkout summary pre-fills shipping/contact data from `ApplicationUser`.
  - Creates `OrderHeader` + `OrderDetail`, starts Stripe Checkout session.
  - On confirmation, validates paid status, updates order/payment states, and clears cart.

#### Identity scaffold classes
- `Areas/Identity/Pages/Account/*.cshtml.cs`
  - Authentication/account lifecycle pages (login, register, logout, reset password, confirm email, external login, 2FA recovery).
  - These are scaffolded ASP.NET Core Identity page models and are safe extension points for auth customization.

- `Areas/Identity/Pages/Account/Manage/*.cshtml.cs`
  - Authenticated profile management pages (email, password, 2FA, personal data, external logins, recovery codes).
  - Central for “My Account” features.

- `Areas/Identity/Pages/Account/Manage/ManageNavPages.cs`
  - Static helper for active nav tab selection in account management UI.

---

### `MegaStore.DataAccess`

- `Data/MegaStoreDbContext.cs`
  - EF Core DbContext + Identity store (`IdentityDbContext<IdentityUser>`).
  - Defines DbSets for categories, products, users, carts, order headers/details.
  - Core DB model gateway.

- `DbInitializer/IDbInitializer.cs`
  - Contract for startup initialization (`Initialize()`).

- `DbInitializer/DbInitializer.cs`
  - Applies pending migrations.
  - Creates roles (`Admin`, `Editor`, `Customer`) if missing.
  - Seeds default admin user and assigns admin role.

#### Repository implementations
- `Implementations/GenericRepository<T>.cs`
  - Shared generic data access (`GetAll`, `GetFirstOrDefault`, `Add`, `Remove`, `RemoveRange`).
  - Supports optional predicate filtering and comma-separated includes.

- `Implementations/CategoryRepository.cs`
  - Category-specific update behavior.

- `Implementations/ProductRepository.cs`
  - Product-specific update behavior (name/description/price/image/category).

- `Implementations/ShoppingCartRepository.cs`
  - Cart quantity mutators: `IncreaseCount` / `DecreaseCount`.

- `Implementations/OrderHeaderRepository.cs`
  - Order header update.
  - Order/payment status transitions via `UpdateOrderStatus`.

- `Implementations/OrderDetailRepository.cs`
  - Order detail update behavior.

- `Implementations/ApplicationUserRepository.cs`
  - User repository entry point (currently no extra methods beyond generic operations).

- `Implementations/UnitOfWork.cs`
  - Aggregates all repositories in one dependency.
  - Coordinates transaction boundary with `Complete()` (`SaveChangesAsync`).
  - Used by controllers to keep data operations consistent.

#### Migrations
- `Migrations/*.cs` and `*Designer.cs`
  - EF Core schema history.
  - Rebuild DB schema from migration chain.
  - Normally auto-generated; avoid manual edits unless you know exactly why.

---

### `MegaStore.Entities`

#### Domain models
- `Models/Category.cs`
  - Product category entity (`Id`, `Name`, `Description`, `CreatedTime`).

- `Models/Product.cs`
  - Product entity (`Name`, `Description`, `Img`, `Price`, `CategoryId`, nav `Category`).

- `Models/ApplicationUser.cs`
  - Extends `IdentityUser` with domain fields (`Name`, `City`, `Address`).

- `Models/ShoppingCart.cs`
  - User-cart line item (`ProductId`, `ApplicationUserId`, `Count`, nav props).

- `Models/OrderHeader.cs`
  - Order-level aggregate: ownership, status/payment state, Stripe IDs, shipping + contact data, totals/dates.

- `Models/OrderDetail.cs`
  - Order line entity connecting order to product with count and captured price.

- `Models/ErrorViewModel.cs`
  - Basic error page model (`RequestId`, `ShowRequestId`).

#### View models
- `ViewModels/ProductVM.cs`
  - Bundles `Product` + category select list for create/edit forms.

- `ViewModels/ShoppingCartVM.cs`
  - Bundles cart list + computed total + checkout `OrderHeader`.

- `ViewModels/OrderVM.cs`
  - Bundles `OrderHeader` + associated `OrderDetail` lines for admin order screen.

#### Repository contracts
- `Repositories/IGenericRepository<T>.cs`
  - Base read/write contract for all repositories.

- `Repositories/ICategoryRepository.cs`
  - Category contract + `Update`.

- `Repositories/IProductRepository.cs`
  - Product contract + `Update`.

- `Repositories/IShoppingCartRepository.cs`
  - Cart contract + quantity increment/decrement operations.

- `Repositories/IOrderHeaderRepository.cs`
  - Order-header contract + status/payment transition method.

- `Repositories/IOrderDetailRepository.cs`
  - Order-detail contract + `Update`.

- `Repositories/IApplicationUserRepository.cs`
  - User contract (currently generic behavior only).

- `Repositories/IUnitOfWork.cs`
  - Aggregates repository properties + `Complete()` + `Dispose()`.

---

### `MegaStore.Utilities`

- `SD.cs`
  - Central constants (roles, order/payment statuses, session key).
  - Used across controllers/repositories to avoid string duplication.

- `StripeData.cs`
  - Config binding object for Stripe keys from `appsettings`.

- `EmailSender.cs`
  - `IEmailSender` implementation placeholder (currently no-op).
  - Replace with real provider (SendGrid/SMTP/etc.) when enabling real emails.

---

## 13) Development workflow by class type

- **When adding a new business feature**:
  1. Add/extend model in `MegaStore.Entities/Models`.
  2. Add repository contract in `MegaStore.Entities/Repositories`.
  3. Implement repository in `MegaStore.DataAccess/Implementations`.
  4. Expose it through `UnitOfWork` + `IUnitOfWork`.
  5. Register/use in controllers and add views.
  6. Add migration and run app to apply schema.

- **When adding UI form pages**:
  - Prefer a dedicated ViewModel in `MegaStore.Entities/ViewModels` if multiple objects are needed.

- **When adding statuses/constants**:
  - Add in `MegaStore.Utilities/SD.cs` and reuse everywhere.

- **When adding startup/service integration**:
  - Configure in `Program.cs` and keep controllers thin via DI.
