# Product catalog · ASP.NET Core MVC

**Teaching example** · .NET 8 · Razor · Identity · SQL Server

A teaching application for managing product names, prices and stock through server-rendered forms. It combines .NET 8, Razor, ASP.NET Core Identity, EF Core and SQL Server.

## How a request moves

```mermaid
flowchart LR
    Root["/"] --> H[HomeController.LoginRedirect]
    H -->|Anonymous| I[Identity login]
    H -->|Signed in| P[ProdutosController]
    P --> D[ApplicationDbContext] --> S[(SQL Server)]
    P --> V[Razor views]
```

The diagram describes entry through the home page. A redirect is a navigation choice. Access policies must be enforced separately on product actions.

[Program.cs](Program.cs) configures Identity, routing and the database. [Controllers](Controllers) handles requests, [Models](Models) contains form validation, [Views/Produtos](Views/Produtos) renders the catalog and [Data](Data) and [Migrations](Migrations) define persistence. Keeping CRUD in the controller makes the full MVC request easy to trace in class.

## Run locally

Use the .NET 8 SDK, SQL Server and the matching EF Core CLI. Run these PowerShell commands from the repository root. The example uses Windows LocalDB with integrated authentication and a dedicated development database. For another instance, set the same environment variable through your local secret store. Never commit credentials.

```powershell
dotnet restore
dotnet build --no-restore
dotnet tool install --tool-path ./.tools dotnet-ef --version 8.0.11
$env:ConnectionStrings__DefaultConnection = 'Server=(localdb)\MSSQLLocalDB;Database=FlexaCatalogDemo;Integrated Security=True'
$env:ASPNETCORE_ENVIRONMENT = 'Development'
.\.tools\dotnet-ef database update
dotnet run --no-launch-profile --urls http://localhost:5080
```

The environment variable overrides `ConnectionStrings:DefaultConnection` in `appsettings.json`. Check the target before running migrations. Use only disposable data and a local interface.

## Manual acceptance check

1. Open [the application](http://localhost:5080/) in a new browser session. The home action should redirect to the Identity login page. Use a disposable local account.
2. Open the product list, create a product with a name, a price of 10 and stock of 3. Search for part of the name via `/Produtos?search=Demo` if you named it Demo.
3. Open details, edit the quantity, reload the record and confirm the change. Submit a price of zero and check for validation feedback.
4. Delete the test record and confirm it disappears from the list.

The UI uses MVC actions under `/Produtos`, including Create, Details, Edit and Delete. There is no separate JSON API or automated test suite.

## Known limits

The model requires a name and a price from 0.1 to 99999. Stock has no explicit minimum. Before any deployment, enforce authorization and antiforgery validation for writes, test anonymous and authenticated flows and handle records removed between requests. Pin package versions for repeatable restores.

## Verification scope

A redirect from the home page verifies navigation only. Test authenticated access, rejected requests and database writes separately before deployment.
