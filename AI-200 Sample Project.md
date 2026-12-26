# ProductCatalog API: ASP.NET Core + Azure SQL on Azure, AI-200 Sample Project

Oct 1, 2026 · @Neil

## Overview

You will build **ProductCatalog**, an ASP.NET Core (.NET 10) Web API backed by Azure SQL. It runs in a container and is deployed by an Azure DevOps pipeline to a **Test** environment and then, after you approve it, to **Live**. Both environments can stay running for about **US$5–6 a month in total**.

Around the API sits one AI-200 service from each skill area:

- **Azure Container Registry** (ACR) and **ACR Tasks** build and store the image.
- **Azure Container Apps** hosts it, scaling to zero (KEDA HTTP scaler).
- **Azure Service Bus** carries a `ProductCreated` event to an **Azure Function**.
- **Azure Key Vault** and **Azure App Configuration** hold secrets and settings.
- **OpenTelemetry** sends traces to **Application Insights**, which you query with **KQL**.

*Diagram: One image is built once, tested in Test, then promoted to Live (Architecture · CI/CD into Test and Live)*

```mermaid
flowchart TB
    dev["Developer<br/>VS Code or VS 2026"] --> repos["Azure Repos<br/>git push to main"]
    repos --> pipe["Azure Pipelines<br/>build + 11 tests"]
    pipe --> acr["Container Registry<br/>built once, :BuildId"]

    subgraph test["Test (rg-prodcat-test)"]
        api["API container app<br/>scales 0 to 2 (KEDA)"] --> sql["Azure SQL<br/>free offer, Entra-only"]
        api --> sb["Service Bus queue<br/>product-events + DLQ"]
        sb --> func["Azure Function<br/>Flex Consumption"]
        plat["Managed identity · Key Vault · App Insights"]
    end

    subgraph live["Live (rg-prodcat-live)"]
        same["Same Bicep template as Test<br/>Same image, promoted only after the approval gate<br/>Own SQL, Service Bus, Key Vault, Function and managed identity"]
    end

    pipe -->|deploy + smoke test| test
    acr -->|same image| live
    test -->|approve| live
    appcs["App Configuration (Free, shared)<br/>one store, label test or live per environment"]
    test --> appcs
    live --> appcs
```

Test and Live are separate resource groups built from the same Bicep template. Only the Container Registry and App Configuration are shared.

**Read this first: what AI-200 is.** AI-200 (Developing AI Cloud Solutions on Azure) replaces AZ-204. It does *not* test Azure SQL. It tests containers, Cosmos DB, PostgreSQL and Redis (with vector search), messaging, Functions, security and monitoring. This project keeps Azure SQL because you asked for it, and wraps the AI-200 services around it. The vector-search topics (Cosmos DB, PostgreSQL, Redis) are optional labs (see the mapping section). They cost money if left running, so you do them for an hour and delete them.

**How to use this doc.** Work top to bottom. Every command is meant to be copied as is. Where VS Code and Visual Studio differ, both are shown and labeled. Commands are PowerShell 7 (`pwsh`), which runs on Windows, macOS and Linux. Replace only values in angle brackets, like `<your-suffix>`.

### Repository layout

```text
productcatalog-azure/
├─ ProductCatalog.slnx                  # solution (.NET 10 creates .slnx by default)
├─ .gitignore  .dockerignore  README.md
├─ src/
│  ├─ ProductCatalog.Api/               # ASP.NET Core minimal API + EF Core + Dockerfile
│  └─ ProductCatalog.Functions/         # Azure Function (Service Bus trigger, isolated worker)
├─ tests/
│  └─ ProductCatalog.Tests/             # xUnit unit + integration tests
├─ infra/
│  ├─ shared.bicep                      # ACR + App Configuration (shared by Test and Live)
│  ├─ main.bicep                        # one environment (Test or Live)
│  └─ modules/shared-access.bicep       # role assignments on the shared resources
├─ pipelines/
│  ├─ azure-pipelines.yml               # Build -> Test env -> (approval) -> Live env
│  └─ templates/deploy-env.yml          # reusable deploy + smoke-test stage
└─ scripts/
   ├─ smoke-test.ps1                    # post-deployment verification
   └─ queries.kql                       # KQL queries for the demo
```

### The 16-hour plan

| Phase | What you do | Hours | Running total |
| --- | --- | --- | --- |
| 0 | Install tools, create accounts, **set the budget alert** | 1.5 | 1.5 |
| 1 | Build the API (both editors) | 2.0 | 3.5 |
| 2 | Database, migrations, local run | 1.0 | 4.5 |
| 3 | Unit and integration tests | 1.0 | 5.5 |
| 4 | Container, Bicep, provision Test and Live, Function | 3.0 | 8.5 |
| 5 | Azure DevOps repo, service connection, environments, pipeline | 3.0 | 11.5 |
| 6 | Verify: smoke tests, App Insights, KQL, config change without redeploy | 1.0 | 12.5 |
| 7 | Push to GitHub, README, screenshots | 0.5 | 13.0 |
| 8 | Rehearse the interview talking points | 1.0 | 14.0 |
| — | Buffer for waiting on Azure deployments | 2.0 | **16.0** |

Suggested split: day 1 covers phases 0–4, day 2 covers phases 5–8.

## Cost: the cheapest way to keep Test and Live running

**Recommendation:** use Container Apps (scale to zero), the Azure SQL free offer, Functions Flex Consumption, the App Configuration Free tier and the Basic tier of everything else. ACR Basic is the only fixed charge. None of this uses first-year free credits. Each allowance below applies to any subscription, every month.

Prices are approximate pay-as-you-go list prices in US dollars as of the doc date. Confirm them in the [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/) for your region and currency.

| Resource (per environment unless noted) | Tier chosen | Why it's cheap | Approx. US$/month, both environments |
| --- | --- | --- | --- |
| Container Registry (shared) | Basic | The only fixed cost | \~5.00 |
| Container Apps (API) | Consumption, min replicas 0 | [Free grant per subscription](https://learn.microsoft.com/en-us/azure/container-apps/billing): 180,000 vCPU-s, 360,000 GiB-s, 2M requests a month; no charge at zero replicas | 0 |
| Azure SQL Database | [Free offer](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer), serverless GP, auto-pause | 100,000 vCore-s and 32 GB per database each month, for the life of the subscription; up to 10 databases | 0 |
| Azure Functions | Flex Consumption | Monthly free execution grant; scales to zero | 0 |
| Storage account (for the Function) | Standard LRS | A few MB | < 0.50 |
| Service Bus | Basic | Billed per million operations | < 0.10 |
| Key Vault | Standard | Billed per 10,000 operations | < 0.10 |
| App Configuration (shared) | Free | One Free store per subscription; Test and Live are separated by **labels** | 0 |
| Log Analytics + Application Insights | Pay-as-you-go, **daily cap of 0.05 GB** | Stays inside the monthly free ingestion allowance | 0 |
| **Total** |  |  | **\~5–6** |

### Alternatives

| Option | Monthly cost, both environments | What you gain | What you lose |
| --- | --- | --- | --- |
| **A. Recommended (this doc)** | \~US$5–6 | Every container skill: ACR, ACR Tasks, Container Apps, revisions, scaling | Nothing |
| **B. Cheapest containers** | \~US$0.50 | Same as A, but the image is stored in the free GitHub Container Registry. Create ACR only on build day (billed per day, about US$0.17), then delete it | The pipeline no longer uses ACR, so the ACR story becomes "I did it, then optimised cost" |
| **C. App Service Free (F1), no containers** | \~US$0 | Simplest deployment (zip deploy) | 60 CPU-minutes a day, no Always On, no container skills (20–25% of the exam) |
| **D. App Service B1 Linux containers** | \~US$26+ (about US$13 per environment) | Always warm, deployment slots | 5× the cost |

Cheapest of all: choose **B** and delete the whole Live resource group between interviews. You can recreate it in about 10 minutes with the Bicep in this doc.

### Never leave these running

AKS (you pay for the node VMs), Azure Managed Redis, Azure Database for PostgreSQL Flexible Server, and Cosmos DB provisioned beyond the free tier. Do those AI-200 topics as one-hour labs, then delete the resource group. Cosmos DB has a [free tier](https://learn.microsoft.com/en-us/azure/cosmos-db/free-tier) (1,000 RU/s and 25 GB, one account per subscription). That makes the Cosmos DB vector-search lab free.

### Guardrails (5 minutes, do these in phase 0)

1. In the Azure portal, open **Cost Management → Budgets → Add**. Create a monthly budget of **US$10** with an email alert at 80%.
2. When a database is created, keep the free offer's **Behavior when free limit reached** setting at **Auto-pause** (the Bicep does this). You can never be billed for SQL.
3. Keep `minReplicas: 0` on the Container Apps (the Bicep does this). The first request after idle takes 10–40 seconds while the container starts and SQL resumes. Say this in the interview: it is a deliberate cost trade-off.

## AI-200 learning path mapped onto this project

The project covers about **70% of the AI-200 skills hands-on**: all of the container, messaging, Functions, security and monitoring areas. The vector-database area is the gap. It is covered by optional one-hour labs plus talking points.

The skill list below is from the official [AI-200 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200) (exam weights in brackets). In the Coverage column:

- **Built**: you do it in this project.
- **Talk**: you can explain it from what you built.
- **Lab**: an optional hour on its own.

| Exam area | Skill | Where you do it in this doc | Coverage |
| --- | --- | --- | --- |
| Containers (20–25%) | Build, store and version images in Azure Container Registry | Phase 4 `shared.bicep`; every pipeline run tags the image `:<BuildId>` | Built |
| Containers | Build images with ACR Tasks | `az acr build` in phase 4 and in the pipeline Build stage (no Docker on the build agent) | Built |
| Containers | Deploy containers to App Service with environment variables and secrets | Same idea in Container Apps (env vars plus a secret reference); App Service is option D in the cost section | Talk |
| Containers | Deploy to Container Apps: environment configuration, revision management | `main.bicep` managed environment and app; every deploy creates a new revision; rollback in phase 6 | Built |
| Containers | Event-driven scaling with KEDA in Container Apps | HTTP scale rule, `minReplicas 0` to `maxReplicas 2` | Built (HTTP); Service Bus scaler is a talking point |
| Containers | Deploy to AKS with manifest files | Not run, to save cost; see interview talking points | Talk |
| Containers | Monitor and troubleshoot Container Apps (logs, events, connectivity) | Phase 6: `az containerapp logs show`, Log Analytics KQL | Built |
| Data (25–30%) | Cosmos DB for NoSQL: SDK, RU, indexing, vector search, change feed | Optional lab on the Cosmos DB free tier | Lab |
| Data | Azure Database for PostgreSQL: SDK, schema, pgvector, RAG | Optional lab; delete afterwards | Lab |
| Data | Azure Managed Redis: caching, expiry, vector index | Optional lab; delete afterwards | Lab |
| Data | *(not on the exam)* Azure SQL with EF Core and managed identity | Phases 2 and 4: free-offer database, passwordless connection | Built |
| Connect (20–25%) | Service Bus queues, messages, dead-letter queue | The API publishes `ProductCreated`; the Function completes or dead-letters it | Built |
| Connect | Service Bus topics and subscriptions | Needs the Standard tier (\~US$10/month), so not built | Talk |
| Connect | Event Grid: filters, custom events, retries | Not built; contrast it with Service Bus in the interview | Talk |
| Connect | Azure Functions: triggers, bindings, serverless APIs | `ProductCatalog.Functions` with a Service Bus trigger, isolated worker, .NET 10 | Built |
| Connect | Configure and deploy function apps | Phase 4 (Flex Consumption) and the pipeline zip deploy | Built |
| Secure (20–25%) | Key Vault: secrets, retrieval, rotation | `Catalog:SupplierApiKey` held as a Key Vault reference; rotation demo in phase 6 | Built |
| Secure | App Configuration | Shared Free store, `test` / `live` labels, dynamic refresh through a sentinel key | Built |
| Secure | *(core skill)* Managed identity and RBAC | One user-assigned identity per environment; no passwords anywhere | Built |
| Monitor | Trace distributed systems with OpenTelemetry | Azure Monitor OpenTelemetry distro: HTTP, SQL and Service Bus spans in one trace | Built |
| Monitor | Write KQL queries for logs and metrics | `scripts/queries.kql`, run in phase 6 | Built |

The audience profile also mentions Python. This project is C# because the role you're interviewing for is C#. Every Azure SDK used here has a Python equivalent with the same concepts.

### Optional labs (do after the 16 hours, about 1 hour each)

1. **Cosmos DB vector search (free tier):** follow [Vector search in Azure Cosmos DB for NoSQL](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/vector-search). Reuse `Product` as the document, and add an `embedding` property.
2. **PostgreSQL with pgvector:** follow [Enable and use pgvector](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-use-pgvector). Create a Burstable B1ms server, run the lab, then delete the resource group the same day.
3. **AKS manifests:** create a one-node AKS cluster and `kubectl apply` a Deployment and a Service that use the image you already have in ACR. Delete the cluster the same day.

The study guide links to the self-paced [AI-200 learning paths](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-204#two-ways-to-prepare). You do not need them to finish this project.

## Phase 0: Prerequisites and tool setup (1.5 hours)

By the end of this phase every tool works, you're signed in to Azure, and your budget alert is set.

### 0.1 Accounts (do these first, in this order)

1. **Azure subscription.** A Pay-As-You-Go subscription where you are **Owner**. Owner is needed because the Bicep templates create role assignments.
2. **Azure DevOps organization.** Go to [dev.azure.com](https://dev.azure.com), sign in with the same Microsoft account, and create an organization. Then create a **private** project named `ProductCatalog` (Version control: Git, Work item process: Agile).
3. **Nothing to request for build agents.** New Azure DevOps organizations get no free Microsoft-hosted build time unless you ask for it, so use a free **self-hosted agent** on your own PC (set up in phase 5.3). It runs the same pipeline. If you'd rather not leave your PC on, you can optionally request a hosted agent at [aka.ms/azpipelines-parallelism-request](https://aka.ms/azpipelines-parallelism-request) (2–3 business days).
4. **GitHub account** for the public showcase copy (phase 7).

### 0.2 Install the tools (Windows, PowerShell as Administrator)

```powershell
winget install --id Microsoft.DotNet.SDK.10 -e
winget install --id Git.Git -e
winget install --id Microsoft.AzureCLI -e
winget install --id Microsoft.PowerShell -e
winget install --id Docker.DockerDesktop -e
winget install --id Microsoft.Azure.FunctionsCoreTools -e
```

Close the terminal, then open a new **PowerShell 7** (`pwsh`) terminal and run:

```powershell
dotnet tool install --global dotnet-ef
az bicep install
az extension add --name containerapp --upgrade --yes
```

On macOS, install the same tools with Homebrew: `dotnet-sdk`, `git`, `azure-cli`, `powershell`, `docker` and `azure-functions-core-tools@4`.

### 0.3 Choose your editor (or set up both)

|  | VS Code | Visual Studio 2026 |
| --- | --- | --- |
| Install | `winget install --id Microsoft.VisualStudioCode -e` | Install Visual Studio 2026 Community from visualstudio.microsoft.com with the **ASP.NET and web development** and **Azure development** workloads |
| Extensions | Run the `code --install-extension` block below | Azure, Docker and Functions tooling ship with the workloads |
| Run and debug | **F5**, then choose **C#** | **F5** with `ProductCatalog.Api` as the startup project |
| Azure sign-in | Azure icon in the Activity Bar, then **Sign in to Azure** | **File → Account Settings → Add an account** |
| Git | **Source Control** view (Ctrl+Shift+G) | **Git Changes** window (Ctrl+0, Ctrl+G) |

VS Code extensions:

```powershell
code --install-extension ms-dotnettools.csdevkit
code --install-extension ms-azuretools.vscode-bicep
code --install-extension ms-azuretools.vscode-azurecontainerapps
code --install-extension ms-azuretools.vscode-azurefunctions
code --install-extension ms-azuretools.vscode-containers
code --install-extension ms-azure-devops.azure-pipelines
code --install-extension humao.rest-client
code --install-extension ms-mssql.mssql
```

### 0.4 Verify

```powershell
dotnet --version        # 10.0.x
az version              # 2.6x or later
az bicep version
func --version          # 4.x
docker version          # Docker Desktop must be running
dotnet ef --version     # 10.x
```

### 0.5 Sign in to Azure and prepare the subscription

```powershell
az login
az account list --output table
az account set --subscription "<your subscription name or id>"

# Register every resource provider this project uses (avoids 'MissingSubscriptionRegistration' later)
'Microsoft.App','Microsoft.ContainerRegistry','Microsoft.OperationalInsights','Microsoft.Insights',
'Microsoft.ServiceBus','Microsoft.Sql','Microsoft.KeyVault','Microsoft.AppConfiguration',
'Microsoft.Web','Microsoft.Storage','Microsoft.ManagedIdentity' |
  ForEach-Object { az provider register --namespace $_ }
```

Registration runs in the background and finishes within minutes. Set up the **US$10 budget alert** from the cost section now.

### 0.6 Pick a region

Use **one region for everything**. All free-offer SQL databases in a subscription must share one region, and that region cannot be changed later. This doc uses `eastus2`. Choose one close to you that supports Container Apps and Flex Consumption, such as `uksouth`, `westeurope` or `eastus2`. Check Flex Consumption support with:

```powershell
az functionapp list-flexconsumption-locations --output table
```

### 0.7 Clone the Azure Repos repository (recommended)

You only need one copy of the project on your machine. There are two ways to get it, and the rest of the doc works with either. **Do this step after 0.2**, because it needs Git.

|  | Clone first (recommended) | Create locally, push later (what Phase 1 and 5.1 describe) |
| --- | --- | --- |
| Idea | Azure Repos already has an empty repo. You clone it and build inside the clone | You `git init` on your machine and push to Azure Repos in Phase 5 |
| Remote `origin` | Already set | You add it in 5.1 |
| Code is backed up | From your first push | Only at Phase 5 |
| Skip in Phase 5.1 | The `git remote add` command | Nothing |

**Steps to clone first:**

1. In Azure DevOps, open your `ProductCatalog` project and choose **Repos → Files**. A new project has an empty repo. Click **Clone**, then copy the **HTTPS** URL. It looks like `https://<your-org>@dev.azure.com/<your-org>/ProductCatalog/_git/ProductCatalog`.
2. Choose a parent folder with a short path, such as `C:\dev`, then clone:

   ```powershell
   mkdir C:\dev; cd C:\dev
   git clone https://<your-org>@dev.azure.com/<your-org>/ProductCatalog/_git/ProductCatalog productcatalog-azure
   cd productcatalog-azure
   ```

   A browser window opens the first time, so sign in with the same Microsoft account (Git Credential Manager remembers it). Git warns `You appear to have cloned an empty repository`: that is expected.
3. Set your name and email once for all repos (use the email tied to your Azure DevOps account):

   ```powershell
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   git branch -M main
   ```
4. **Visual Studio alternative:** open **Git → Clone Repository**, choose **Azure DevOps** under *Browse a repository*, sign in, select `ProductCatalog`, set the local path to `C:\dev\productcatalog-azure`, and click **Clone**. **VS Code alternative:** press **Ctrl+Shift+P**, run **Git: Clone**, paste the URL, and choose `C:\dev`.

**How this changes Phase 1.1:** you are already inside the repository folder, so skip the first two lines of the block (`mkdir productcatalog-azure; cd productcatalog-azure` and `git init -b main`). Start at `dotnet new gitignore` and run the rest exactly as written, from this folder.

**How this changes Phase 5.1:** skip the `git remote add origin ...` line. Run only `git push -u origin main`.

If you'd rather create locally and push later, ignore this step. Both end in the same place.

## Phase 1: Build the ASP.NET Core Web API (2 hours)

By the end of this phase you have a minimal API with CRUD endpoints for products, health checks, an info endpoint, and hooks for Service Bus, App Configuration, Key Vault and OpenTelemetry. Each hook switches itself off when it isn't configured, so the same code runs on your laptop, in tests and in Azure.

### 1.1 Create the solution (both editors)

Run this in a terminal: **VS Code** → Terminal → New Terminal; **Visual Studio** → View → Terminal (Developer PowerShell). The solution layout is then the same for both editors. You open it afterwards.

```powershell
mkdir productcatalog-azure; cd productcatalog-azure
git init -b main
dotnet new gitignore
dotnet new sln -n ProductCatalog
dotnet new webapi -n ProductCatalog.Api -o src/ProductCatalog.Api
dotnet new xunit  -n ProductCatalog.Tests -o tests/ProductCatalog.Tests
dotnet sln add src/ProductCatalog.Api tests/ProductCatalog.Tests
dotnet add tests/ProductCatalog.Tests reference src/ProductCatalog.Api
Remove-Item src/ProductCatalog.Api/ProductCatalog.Api.http   # replaced below

# API packages (EF pinned to 10.0.x so a future EF 11 release can't break the build)
$api = 'src/ProductCatalog.Api'
dotnet add $api package Microsoft.EntityFrameworkCore.SqlServer --version '10.0.*'
dotnet add $api package Microsoft.EntityFrameworkCore.Sqlite --version '10.0.*'
dotnet add $api package Microsoft.EntityFrameworkCore.Design --version '10.0.*'
dotnet add $api package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore --version '10.0.*'
dotnet add $api package Azure.Identity
dotnet add $api package Azure.Messaging.ServiceBus
dotnet add $api package Microsoft.Azure.AppConfiguration.AspNetCore
dotnet add $api package Azure.Monitor.OpenTelemetry.AspNetCore

# Test packages
dotnet add tests/ProductCatalog.Tests package Microsoft.AspNetCore.Mvc.Testing --version '10.0.*'
```

Open the solution:

- **VS Code:** run `code .`. C# Dev Kit loads `ProductCatalog.slnx` in the **Solution Explorer** panel.
- **Visual Studio:** use **File → Open → Project/Solution** and choose `ProductCatalog.slnx`. If you prefer the GUI for packages, right-click the project, choose **Manage NuGet Packages**, and add the same packages.

### 1.2 Add the code

Create each file at the path shown, replacing any file the template created. In **Visual Studio**, right-click a folder and choose **Add → New Item → Class**, then paste over the generated code. In **VS Code**, right-click in the Explorer and choose **New File**, typing the path with its folders, for example `Models/Product.cs`.

**`src/ProductCatalog.Api/Models/Product.cs`**

```csharp
namespace ProductCatalog.Api.Models;

public class Product
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public string? Description { get; set; }
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public DateTime CreatedUtc { get; set; }
}
```

**`src/ProductCatalog.Api/Contracts/ProductContracts.cs`**

```csharp
using ProductCatalog.Api.Models;

namespace ProductCatalog.Api.Contracts;

// What clients send (POST and PUT)
public record ProductRequest(string Name, string? Description, decimal Price, int Stock);

// What clients get back - the entity is never exposed directly
public record ProductResponse(int Id, string Name, string? Description, decimal Price, int Stock, DateTime CreatedUtc)
{
    public static ProductResponse From(Product p) =>
        new(p.Id, p.Name, p.Description, p.Price, p.Stock, p.CreatedUtc);
}
```

**`src/ProductCatalog.Api/Validation/ProductValidator.cs`**

```csharp
using ProductCatalog.Api.Contracts;

namespace ProductCatalog.Api.Validation;

public static class ProductValidator
{
    public const int MaxNameLength = 100;
    public const int MaxDescriptionLength = 500;

    // Returns field -> messages, the shape TypedResults.ValidationProblem expects
    public static Dictionary<string, string[]> Validate(ProductRequest request)
    {
        var errors = new Dictionary<string, string[]>();

        if (string.IsNullOrWhiteSpace(request.Name))
            errors["name"] = ["Name is required."];
        else if (request.Name.Trim().Length > MaxNameLength)
            errors["name"] = [$"Name must be {MaxNameLength} characters or fewer."];

        if (request.Description is { Length: > MaxDescriptionLength })
            errors["description"] = [$"Description must be {MaxDescriptionLength} characters or fewer."];

        if (request.Price <= 0)
            errors["price"] = ["Price must be greater than zero."];

        if (request.Stock < 0)
            errors["stock"] = ["Stock cannot be negative."];

        return errors;
    }
}
```

**`src/ProductCatalog.Api/Data/CatalogDbContext.cs`**

```csharp
using Microsoft.EntityFrameworkCore;
using ProductCatalog.Api.Models;
using ProductCatalog.Api.Validation;

namespace ProductCatalog.Api.Data;

public class CatalogDbContext(DbContextOptions<CatalogDbContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>(product =>
        {
            product.Property(p => p.Name).HasMaxLength(ProductValidator.MaxNameLength).IsRequired();
            product.Property(p => p.Description).HasMaxLength(ProductValidator.MaxDescriptionLength);
            product.Property(p => p.Price).HasPrecision(10, 2);
            product.HasIndex(p => p.Name);

            // Seed data goes into the migration. Use a fixed date: DateTime.UtcNow here would
            // make EF think the model changed on every build.
            var seeded = new DateTime(2026, 1, 1, 0, 0, 0, DateTimeKind.Utc);
            product.HasData(
                new Product { Id = 1, Name = "Contoso Coffee Beans 1kg", Description = "Medium roast, whole bean.", Price = 18.50m, Stock = 120, CreatedUtc = seeded },
                new Product { Id = 2, Name = "Fabrikam Travel Mug", Description = "Insulated, 450 ml.", Price = 24.99m, Stock = 45, CreatedUtc = seeded },
                new Product { Id = 3, Name = "Northwind Pour-Over Kit", Description = "Dripper, filters and kettle.", Price = 59.00m, Stock = 12, CreatedUtc = seeded });
        });
    }
}
```

**`src/ProductCatalog.Api/Messaging/ProductEvents.cs`**

```csharp
using Azure.Messaging.ServiceBus;

namespace ProductCatalog.Api.Messaging;

public record ProductEvent(string EventType, int ProductId, string Name, decimal Price, DateTime OccurredUtc);

public interface IProductEventPublisher
{
    Task PublishAsync(ProductEvent productEvent, CancellationToken cancellationToken = default);
}

// Used in Azure: sends the event to a Service Bus queue using the managed identity
public sealed class ServiceBusProductEventPublisher(
    ServiceBusClient client,
    IConfiguration configuration,
    ILogger<ServiceBusProductEventPublisher> logger) : IProductEventPublisher, IAsyncDisposable
{
    private readonly ServiceBusSender _sender =
        client.CreateSender(configuration["ServiceBus:QueueName"] ?? "product-events");

    public async Task PublishAsync(ProductEvent productEvent, CancellationToken cancellationToken = default)
    {
        var message = new ServiceBusMessage(BinaryData.FromObjectAsJson(productEvent))
        {
            ContentType = "application/json",
            Subject = productEvent.EventType,
            MessageId = Guid.NewGuid().ToString()
        };

        await _sender.SendMessageAsync(message, cancellationToken);
        logger.LogInformation("Published {EventType} for product {ProductId}", productEvent.EventType, productEvent.ProductId);
    }

    public ValueTask DisposeAsync() => _sender.DisposeAsync();
}

// Used locally when Service Bus isn't configured: just logs
public sealed class LoggingProductEventPublisher(ILogger<LoggingProductEventPublisher> logger) : IProductEventPublisher
{
    public Task PublishAsync(ProductEvent productEvent, CancellationToken cancellationToken = default)
    {
        logger.LogInformation("Service Bus not configured; would publish {EventType} for product {ProductId}",
            productEvent.EventType, productEvent.ProductId);
        return Task.CompletedTask;
    }
}
```

**`src/ProductCatalog.Api/Endpoints/ProductEndpoints.cs`**

```csharp
using Microsoft.AspNetCore.Http.HttpResults;
using Microsoft.EntityFrameworkCore;
using ProductCatalog.Api.Contracts;
using ProductCatalog.Api.Data;
using ProductCatalog.Api.Messaging;
using ProductCatalog.Api.Models;
using ProductCatalog.Api.Validation;

namespace ProductCatalog.Api.Endpoints;

public static class ProductEndpoints
{
    public static RouteGroupBuilder MapProductEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/products").WithTags("Products");

        group.MapGet("/", async (CatalogDbContext db, CancellationToken ct) =>
        {
            var products = await db.Products.AsNoTracking().OrderBy(p => p.Name).ToListAsync(ct);
            return TypedResults.Ok(products.Select(ProductResponse.From));
        });

        group.MapGet("/{id:int}", async Task<Results<Ok<ProductResponse>, NotFound>> (
            int id, CatalogDbContext db, CancellationToken ct) =>
        {
            var product = await db.Products.FindAsync([id], ct);
            if (product is null) return TypedResults.NotFound();
            return TypedResults.Ok(ProductResponse.From(product));
        });

        group.MapPost("/", async Task<Results<Created<ProductResponse>, ValidationProblem>> (
            ProductRequest request, CatalogDbContext db, IProductEventPublisher publisher,
            ILoggerFactory loggerFactory, CancellationToken ct) =>
        {
            var errors = ProductValidator.Validate(request);
            if (errors.Count > 0) return TypedResults.ValidationProblem(errors);

            var product = new Product
            {
                Name = request.Name.Trim(),
                Description = request.Description?.Trim(),
                Price = request.Price,
                Stock = request.Stock,
                CreatedUtc = DateTime.UtcNow
            };
            db.Products.Add(product);
            await db.SaveChangesAsync(ct);

            await PublishSafelyAsync(publisher,
                new ProductEvent("ProductCreated", product.Id, product.Name, product.Price, DateTime.UtcNow),
                loggerFactory, ct);

            return TypedResults.Created($"/api/products/{product.Id}", ProductResponse.From(product));
        });

        group.MapPut("/{id:int}", async Task<Results<Ok<ProductResponse>, NotFound, ValidationProblem>> (
            int id, ProductRequest request, CatalogDbContext db, CancellationToken ct) =>
        {
            var errors = ProductValidator.Validate(request);
            if (errors.Count > 0) return TypedResults.ValidationProblem(errors);

            var product = await db.Products.FindAsync([id], ct);
            if (product is null) return TypedResults.NotFound();

            product.Name = request.Name.Trim();
            product.Description = request.Description?.Trim();
            product.Price = request.Price;
            product.Stock = request.Stock;
            await db.SaveChangesAsync(ct);

            return TypedResults.Ok(ProductResponse.From(product));
        });

        group.MapDelete("/{id:int}", async Task<Results<NoContent, NotFound>> (
            int id, CatalogDbContext db, CancellationToken ct) =>
        {
            var deleted = await db.Products.Where(p => p.Id == id).ExecuteDeleteAsync(ct);
            if (deleted == 0) return TypedResults.NotFound();
            return TypedResults.NoContent();
        });

        return group;
    }

    // The product is already saved. If messaging fails we log and carry on rather than
    // failing the request (interview point: the transactional outbox pattern fixes this properly).
    private static async Task PublishSafelyAsync(IProductEventPublisher publisher, ProductEvent productEvent,
        ILoggerFactory loggerFactory, CancellationToken ct)
    {
        try
        {
            await publisher.PublishAsync(productEvent, ct);
        }
        catch (Exception ex)
        {
            loggerFactory.CreateLogger("ProductEndpoints").LogWarning(ex,
                "Could not publish {EventType} for product {ProductId}", productEvent.EventType, productEvent.ProductId);
        }
    }
}
```

**`src/ProductCatalog.Api/Program.cs`** (replace the template's file completely)

```csharp
using Azure.Identity;
using Azure.Messaging.ServiceBus;
using Azure.Monitor.OpenTelemetry.AspNetCore;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration.AzureAppConfiguration;
using ProductCatalog.Api.Data;
using ProductCatalog.Api.Endpoints;
using ProductCatalog.Api.Messaging;

var builder = WebApplication.CreateBuilder(args);

// One credential for every Azure service. In Azure it uses the user-assigned managed identity
// (found through the AZURE_CLIENT_ID environment variable); on your laptop it uses 'az login'.
var credential = new DefaultAzureCredential();

// 1. Azure App Configuration + Key Vault references (only when an endpoint is configured)
var appConfigEndpoint = builder.Configuration["AppConfig:Endpoint"];
var appConfigLabel = builder.Configuration["AppConfig:Label"];
var useAppConfig = !string.IsNullOrWhiteSpace(appConfigEndpoint);
if (useAppConfig)
{
    builder.Configuration.AddAzureAppConfiguration(options =>
    {
        options.Connect(new Uri(appConfigEndpoint!), credential)
            .Select("Catalog:*", LabelFilter.Null)   // shared defaults (no label)
            .Select("Catalog:*", appConfigLabel)     // environment overrides: 'test' or 'live'
            .ConfigureKeyVault(kv => kv.SetCredential(credential))
            .ConfigureRefresh(refresh => refresh
                .Register("Catalog:Sentinel", appConfigLabel, refreshAll: true)
                .SetRefreshInterval(TimeSpan.FromMinutes(5)));   // Free tier allows 1,000 requests/day
    });
    builder.Services.AddAzureAppConfiguration();
}

// 2. OpenTelemetry -> Application Insights (only when a connection string is present)
if (!string.IsNullOrWhiteSpace(builder.Configuration["APPLICATIONINSIGHTS_CONNECTION_STRING"]))
{
    builder.Services.AddOpenTelemetry().UseAzureMonitor();
}

// 3. Database: SQL Server/Azure SQL normally, SQLite in integration tests
builder.Services.AddDbContext<CatalogDbContext>((sp, options) =>
{
    var config = sp.GetRequiredService<IConfiguration>();
    var connectionString = config.GetConnectionString("CatalogDb")
        ?? throw new InvalidOperationException("Connection string 'CatalogDb' is missing.");

    if (string.Equals(config["Database:Provider"], "Sqlite", StringComparison.OrdinalIgnoreCase))
        options.UseSqlite(connectionString);
    else
        options.UseSqlServer(connectionString, sql => sql.EnableRetryOnFailure()); // rides out serverless resume
});

// 4. Messaging: Service Bus in Azure, a logging stub locally
var serviceBusNamespace = builder.Configuration["ServiceBus:FullyQualifiedNamespace"];
if (!string.IsNullOrWhiteSpace(serviceBusNamespace))
{
    builder.Services.AddSingleton(new ServiceBusClient(serviceBusNamespace, credential));
    builder.Services.AddSingleton<IProductEventPublisher, ServiceBusProductEventPublisher>();
}
else
{
    builder.Services.AddSingleton<IProductEventPublisher, LoggingProductEventPublisher>();
}

builder.Services.AddHealthChecks().AddDbContextCheck<CatalogDbContext>("database", tags: ["ready"]);
builder.Services.AddProblemDetails();
builder.Services.AddOpenApi();

var app = builder.Build();

// Apply EF Core migrations at startup. A failure is logged rather than crashing the container,
// so /health/live stays up and /health/ready reports the database problem.
await using (var scope = app.Services.CreateAsyncScope())
{
    var db = scope.ServiceProvider.GetRequiredService<CatalogDbContext>();
    try
    {
        if (db.Database.IsSqlite())
            await db.Database.EnsureCreatedAsync();
        else if (app.Configuration.GetValue("Database:MigrateOnStartup", true))
            await db.Database.MigrateAsync();
    }
    catch (Exception ex)
    {
        app.Logger.LogError(ex, "Database migration failed; /health/ready will report Unhealthy.");
    }
}

app.UseExceptionHandler();
app.UseStatusCodePages();
if (useAppConfig) app.UseAzureAppConfiguration();

app.MapOpenApi();                       // /openapi/v1.json
app.MapProductEndpoints();

app.MapGet("/api/info", (IConfiguration config) => new
{
    environment = config["App:EnvironmentName"] ?? "local",
    version = config["App:Version"] ?? "dev",
    banner = config["Catalog:Banner"] ?? "(not set)",
    supplierApiKeyConfigured = !string.IsNullOrEmpty(config["Catalog:SupplierApiKey"]) // never return the secret itself
}).WithTags("Info");

app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });
app.MapHealthChecks("/health/ready", new HealthCheckOptions { Predicate = c => c.Tags.Contains("ready") });
app.MapGet("/", () => Results.Redirect("/api/info")).ExcludeFromDescription();

app.Run();

public partial class Program { }   // lets the integration tests use WebApplicationFactory<Program>
```

**`src/ProductCatalog.Api/appsettings.json`**

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
    }
  },
  "AllowedHosts": "*",
  "App": { "EnvironmentName": "local", "Version": "dev" },
  "Catalog": { "Banner": "Running locally" },
  "Database": { "Provider": "SqlServer", "MigrateOnStartup": true },
  "ServiceBus": { "QueueName": "product-events" }
}
```

**`src/ProductCatalog.Api/Properties/launchSettings.json`** (fixes the port at 5080 so every URL in this doc works)

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "api/info",
      "applicationUrl": "http://localhost:5080",
      "environmentVariables": { "ASPNETCORE_ENVIRONMENT": "Development" }
    }
  }
}
```

**`src/ProductCatalog.Api/ProductCatalog.Api.http`** (manual tests: click **Send Request** above each request in Visual Studio, or in VS Code with REST Client)

```http
@baseUrl = http://localhost:5080

### Info (environment, version, App Configuration values)
GET {{baseUrl}}/api/info

### Readiness (checks the database)
GET {{baseUrl}}/health/ready

### List products
GET {{baseUrl}}/api/products

### Get one product
GET {{baseUrl}}/api/products/1

### Create a product (publishes ProductCreated)
POST {{baseUrl}}/api/products
Content-Type: application/json

{ "name": "Demo product", "description": "Created from the .http file", "price": 9.99, "stock": 10 }

### Invalid product (expect 400 with validation errors)
POST {{baseUrl}}/api/products
Content-Type: application/json

{ "name": "", "price": 0, "stock": -1 }
```

### 1.3 Build and commit

```powershell
dotnet build
git add .
git commit -m "Phase 1: ProductCatalog API"
```

You should see `Build succeeded` with 0 errors. Don't run the API yet: the database comes in phase 2. In Visual Studio, use **Build → Build Solution** (Ctrl+Shift+B) and the **Git Changes** window to commit.

## Phase 2: Database, migrations and first local run (1 hour)

By the end of this phase the API runs on your machine against a local SQL Server. The schema and the 3 seed products come from an EF Core migration, the same one Azure SQL receives later.

### 2.1 Start a local SQL Server (pick one)

**Option A: SQL Server in Docker (either editor, Windows or Mac).** Docker Desktop must be running.

```powershell
docker run --name productcatalog-sql -e 'ACCEPT_EULA=Y' -e 'MSSQL_SA_PASSWORD=Local_Dev_Pa55w0rd!' `
  -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
```

On Apple Silicon Macs, turn on **Use Rosetta** in Docker Desktop settings first. Later sessions only need `docker start productcatalog-sql`.

**Option B: LocalDB (Visual Studio on Windows only, nothing to start).** LocalDB is installed with the ASP.NET workload.

### 2.2 Store the connection string as a user secret (not in source control)

User secrets live in your Windows profile, not in the repo, and load only when `ASPNETCORE_ENVIRONMENT=Development`.

```powershell
dotnet user-secrets init --project src/ProductCatalog.Api

# Option A (Docker)
dotnet user-secrets set 'ConnectionStrings:CatalogDb' 'Server=localhost,1433;Database=ProductCatalog;User Id=sa;Password=Local_Dev_Pa55w0rd!;TrustServerCertificate=True' --project src/ProductCatalog.Api

# Option B (LocalDB)
dotnet user-secrets set 'ConnectionStrings:CatalogDb' 'Server=(localdb)\MSSQLLocalDB;Database=ProductCatalog;Trusted_Connection=True;TrustServerCertificate=True' --project src/ProductCatalog.Api
```

**Visual Studio GUI alternative:** right-click `ProductCatalog.Api`, choose **Manage User Secrets**, and paste:

```json
{ "ConnectionStrings": { "CatalogDb": "Server=(localdb)\\MSSQLLocalDB;Database=ProductCatalog;Trusted_Connection=True;TrustServerCertificate=True" } }
```

### 2.3 Create the first migration

```powershell
dotnet ef migrations add InitialCreate --project src/ProductCatalog.Api --output-dir Data/Migrations
```

This creates `src/ProductCatalog.Api/Data/Migrations/` with the `Products` table, its index and 3 `InsertData` rows. It doesn't touch the database: the API applies the migration when it starts (`MigrateAsync` in `Program.cs`).

In Visual Studio you can run the same command in **View → Terminal**. The Package Manager Console `Add-Migration` command would need the extra `Microsoft.EntityFrameworkCore.Tools` package, so the terminal is simpler.

Optional: see the exact SQL a DBA would review:

```powershell
dotnet ef migrations script --idempotent --project src/ProductCatalog.Api --output artifacts/migrate.sql
```

### 2.4 Run it

|  | VS Code | Visual Studio |
| --- | --- | --- |
| Start | **Run and Debug** (Ctrl+Shift+D), then **F5**, then pick **C#: ProductCatalog.Api \[http\]**, or run `dotnet run --project src/ProductCatalog.Api` | Choose the **http** profile in the toolbar, then **F5** |
| Try it | Open `ProductCatalog.Api.http` and click **Send Request** | Open `ProductCatalog.Api.http` and click the green ▷ next to each request |
| Look at the data | **SQL Server** extension: add a connection to `localhost,1433`, user `sa` | **View → SQL Server Object Explorer**, then `(localdb)\MSSQLLocalDB` |

What you should see:

| Request | Expected result |
| --- | --- |
| `GET /api/info` | `{"environment":"local","version":"dev","banner":"Running locally","supplierApiKeyConfigured":false}` |
| `GET /health/ready` | `Healthy` |
| `GET /api/products` | The 3 seeded products, sorted by name |
| `POST /api/products` (valid) | `201 Created` with `id` 4; the console logs `Service Bus not configured; would publish ProductCreated for product 4` |
| `POST /api/products` (invalid) | `400` with `errors.name`, `errors.price` and `errors.stock` |
| `GET /openapi/v1.json` | The OpenAPI document |

### 2.5 Commit

```powershell
git add .
git commit -m "Phase 2: EF Core migration and local database"
```

## Phase 3: Unit and integration tests (1 hour)

By the end of this phase **11 tests pass**: 6 unit tests on validation and 5 integration tests that call the real HTTP pipeline. The pipeline runs them on every commit, and a failing test stops the deployment.

The integration tests use `WebApplicationFactory`, which hosts the whole API in memory. Two things are swapped out: SQL Server becomes a throwaway SQLite file, and Service Bus becomes a fake publisher. No Docker or Azure is needed in CI.

Delete the template's `tests/ProductCatalog.Tests/UnitTest1.cs`, then add these three files.

**`tests/ProductCatalog.Tests/Unit/ProductValidatorTests.cs`**

```csharp
using ProductCatalog.Api.Contracts;
using ProductCatalog.Api.Validation;

namespace ProductCatalog.Tests.Unit;

public class ProductValidatorTests
{
    [Fact]
    public void Valid_request_has_no_errors()
    {
        var errors = ProductValidator.Validate(new ProductRequest("Mug", "Blue", 9.99m, 3));
        Assert.Empty(errors);
    }

    [Theory]
    [InlineData("", 9.99, 1, "name")]
    [InlineData("Mug", 0, 1, "price")]
    [InlineData("Mug", -5, 1, "price")]
    [InlineData("Mug", 9.99, -1, "stock")]
    public void Invalid_request_reports_the_field(string name, double price, int stock, string expectedField)
    {
        // decimal can't be an attribute argument, so the test data uses double
        var errors = ProductValidator.Validate(new ProductRequest(name, null, (decimal)price, stock));
        Assert.True(errors.ContainsKey(expectedField));
    }

    [Fact]
    public void Name_longer_than_100_characters_is_rejected()
    {
        var errors = ProductValidator.Validate(new ProductRequest(new string('x', 101), null, 1m, 0));
        Assert.Contains("name", errors.Keys);
    }
}
```

**`tests/ProductCatalog.Tests/Integration/ApiFactory.cs`**

```csharp
using System.Collections.Concurrent;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Data.Sqlite;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using ProductCatalog.Api.Messaging;

namespace ProductCatalog.Tests.Integration;

// Records events instead of sending them to Service Bus
public class FakeProductEventPublisher : IProductEventPublisher
{
    public ConcurrentQueue<ProductEvent> Published { get; } = new();

    public Task PublishAsync(ProductEvent productEvent, CancellationToken cancellationToken = default)
    {
        Published.Enqueue(productEvent);
        return Task.CompletedTask;
    }
}

// Hosts the real API in memory with SQLite and the fake publisher
public class ApiFactory : WebApplicationFactory<Program>
{
    private readonly string _dbPath =
        Path.Combine(Path.GetTempPath(), $"productcatalog-tests-{Guid.NewGuid():N}.db");

    public FakeProductEventPublisher Events { get; } = new();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");   // no user secrets, no Azure services
        builder.UseSetting("Database:Provider", "Sqlite");
        builder.UseSetting("ConnectionStrings:CatalogDb", $"Data Source={_dbPath}");

        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<IProductEventPublisher>();
            services.AddSingleton<IProductEventPublisher>(Events);
        });
    }

    protected override void Dispose(bool disposing)
    {
        base.Dispose(disposing);
        SqliteConnection.ClearAllPools();
        try { File.Delete(_dbPath); } catch (IOException) { /* temp file, ignore */ }
    }
}
```

**`tests/ProductCatalog.Tests/Integration/ProductApiTests.cs`**

```csharp
using System.Net;
using System.Net.Http.Json;
using ProductCatalog.Api.Contracts;

namespace ProductCatalog.Tests.Integration;

public class ProductApiTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client = factory.CreateClient();

    [Fact]
    public async Task Health_live_returns_200()
    {
        var response = await _client.GetAsync("/health/live");
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    }

    [Fact]
    public async Task Get_products_returns_seeded_products()
    {
        var products = await _client.GetFromJsonAsync<List<ProductResponse>>("/api/products");
        Assert.NotNull(products);
        Assert.Contains(products, p => p.Name == "Fabrikam Travel Mug");
    }

    [Fact]
    public async Task Create_product_returns_201_saves_it_and_publishes_event()
    {
        var request = new ProductRequest("Integration test kettle", "Created by a test", 35.00m, 5);

        var response = await _client.PostAsJsonAsync("/api/products", request);

        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
        var created = await response.Content.ReadFromJsonAsync<ProductResponse>();
        Assert.NotNull(created);
        Assert.Equal($"/api/products/{created.Id}", response.Headers.Location?.ToString());

        var fetched = await _client.GetFromJsonAsync<ProductResponse>($"/api/products/{created.Id}");
        Assert.Equal("Integration test kettle", fetched!.Name);

        Assert.Contains(factory.Events.Published,
            e => e.EventType == "ProductCreated" && e.ProductId == created.Id);
    }

    [Fact]
    public async Task Create_invalid_product_returns_400_with_field_errors()
    {
        var response = await _client.PostAsJsonAsync("/api/products", new ProductRequest("", null, 0m, -1));

        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
        var body = await response.Content.ReadAsStringAsync();
        Assert.Contains("price", body);
        Assert.Contains("stock", body);
    }

    [Fact]
    public async Task Get_missing_product_returns_404()
    {
        var response = await _client.GetAsync("/api/products/999999");
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

### Run the tests

| VS Code | Visual Studio | Terminal |
| --- | --- | --- |
| **Testing** view (beaker icon), then **Run Tests** | **Test → Test Explorer**, then **Run All** (Ctrl+R, A) | `dotnet test` |

Expected: `Passed! - Failed: 0, Passed: 11`. Commit:

```powershell
git add .
git commit -m "Phase 3: unit and integration tests"
```

## Phase 4: Containerise and provision Test and Live (3 hours)

By the end of this phase both environments are running in Azure and answering on their own `https://…azurecontainerapps.io` URLs. Everything is created from Bicep and two scripts, so you can delete and recreate an environment at any time.

**Security design (say this in the interview):** no passwords or keys anywhere.

- Each environment has one **user-assigned managed identity**. It is the identity the app uses to pull from ACR, read App Configuration, read Key Vault secrets, send and receive on Service Bus, and connect to Azure SQL.
- SQL is set to **Entra-only authentication**: SQL logins are disabled.
- The managed identity is the server's Entra admin. A personal Microsoft account (for example a Gmail-based login) [cannot be the Entra admin of Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-guest-users), so this is the setup that works for every account type.
- With a work account you would make an Entra *group* the admin, and grant the app only `db_datareader`, `db_datawriter` and `db_ddladmin`. The interview section has the script for that.

### 4.1 Dockerfile

**`src/ProductCatalog.Api/Dockerfile`** (multi-stage build: the SDK image compiles, and the small ASP.NET runtime image runs as a non-root user)

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY src/ProductCatalog.Api/ProductCatalog.Api.csproj src/ProductCatalog.Api/
RUN dotnet restore src/ProductCatalog.Api/ProductCatalog.Api.csproj
COPY src/ProductCatalog.Api/ src/ProductCatalog.Api/
RUN dotnet publish src/ProductCatalog.Api/ProductCatalog.Api.csproj -c Release -o /app/publish --no-restore

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
EXPOSE 8080
COPY --from=build /app/publish .
USER $APP_UID
ENTRYPOINT ["dotnet", "ProductCatalog.Api.dll"]
```

**`.dockerignore`** (repository root)

```text
**/bin
**/obj
**/.vs
**/.vscode
.git
tests
artifacts
```

The build context is the **repository root** (the `COPY` paths start with `src/`). In Visual Studio, don't use **Add → Docker Support**: it generates a different Dockerfile that expects a different context.

Optional local check (Docker SQL option only):

```powershell
docker build -f src/ProductCatalog.Api/Dockerfile -t productcatalog-api:local .
docker run --rm -p 8080:8080 -e 'ConnectionStrings__CatalogDb=Server=host.docker.internal,1433;Database=ProductCatalog;User Id=sa;Password=Local_Dev_Pa55w0rd!;TrustServerCertificate=True' productcatalog-api:local
# browse http://localhost:8080/api/info, then Ctrl+C
```

### 4.2 The Azure Function (Service Bus consumer)

**VS Code / terminal:**

```powershell
mkdir src/ProductCatalog.Functions; cd src/ProductCatalog.Functions
func init --worker-runtime dotnet-isolated --target-framework net10.0
cd ../..
dotnet add src/ProductCatalog.Functions package Microsoft.Azure.Functions.Worker.Extensions.ServiceBus
dotnet sln add src/ProductCatalog.Functions
```

**Visual Studio alternative:** right-click the solution and choose **Add → New Project → Azure Functions**. Name it `ProductCatalog.Functions`, set the location to the `src` folder, and pick **.NET 10 Isolated**, trigger **Service Bus Queue trigger**, connection setting `ServiceBusConnection`, queue `product-events`. Delete the generated function class.

Keep the generated `Program.cs` and `host.json`. Add this file:

**`src/ProductCatalog.Functions/ProductCreatedHandler.cs`**

```csharp
using System.Text.Json;
using Azure.Messaging.ServiceBus;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.Logging;

namespace ProductCatalog.Functions;

// Same shape the API publishes (PascalCase JSON from BinaryData.FromObjectAsJson)
public record ProductEvent(string EventType, int ProductId, string Name, decimal Price, DateTime OccurredUtc);

public class ProductCreatedHandler(ILogger<ProductCreatedHandler> logger)
{
    [Function(nameof(ProductCreatedHandler))]
    public async Task Run(
        [ServiceBusTrigger("product-events", Connection = "ServiceBusConnection", AutoCompleteMessages = false)]
        ServiceBusReceivedMessage message,
        ServiceBusMessageActions messageActions)
    {
        ProductEvent? productEvent = null;
        try { productEvent = message.Body.ToObjectFromJson<ProductEvent>(); }
        catch (JsonException) { /* handled below */ }

        if (productEvent is null || productEvent.ProductId <= 0)
        {
            // Poison message: move it to the dead-letter queue instead of retrying forever
            logger.LogWarning("Message {MessageId} is not a valid ProductEvent; dead-lettering", message.MessageId);
            await messageActions.DeadLetterMessageAsync(message,
                deadLetterReason: "InvalidPayload",
                deadLetterErrorDescription: "Body could not be read as a ProductEvent.");
            return;
        }

        // A real system does the slow work here: e-mail, search index update, generating an embedding...
        logger.LogInformation("Processed {EventType} for product {ProductId} '{Name}' priced {Price}",
            productEvent.EventType, productEvent.ProductId, productEvent.Name, productEvent.Price);

        await messageActions.CompleteMessageAsync(message);
    }
}
```

Run `dotnet build` and expect 0 errors.

The connection setting `ServiceBusConnection` has no connection string. In Azure it is three app settings: `ServiceBusConnection__fullyQualifiedNamespace`, `__credential=managedidentity` and `__clientId`. That is identity-based binding, and the provisioning script sets them.

### 4.3 Bicep: shared resources

**`infra/shared.bicep`** (one ACR and one Free App Configuration store, used by both environments)

```bicep
// Shared by Test and Live: the image registry and the App Configuration store
targetScope = 'resourceGroup'

param location string = resourceGroup().location

@description('Object ID of the person deploying (gets App Configuration Data Owner).')
param adminObjectId string

var suffix = uniqueString(resourceGroup().id)
var tags = { app: 'productcatalog' }
var appConfigDataOwner = '5ae67dd6-50cb-40e7-96ff-dc2bfa4b606b'

resource acr 'Microsoft.ContainerRegistry/registries@2023-07-01' = {
  name: 'acrprodcat${suffix}'
  location: location
  tags: tags
  sku: { name: 'Basic' }                    // ~US$5/month, the only fixed cost
  properties: { adminUserEnabled: false }   // pulls use managed identity, never the admin password
}

resource appConfig 'Microsoft.AppConfiguration/configurationStores@2023-03-01' = {
  name: 'appcs-prodcat-${suffix}'
  location: location
  tags: tags
  sku: { name: 'free' }                     // one Free store per subscription; labels separate environments
}

resource appConfigOwner 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(appConfig.id, adminObjectId, appConfigDataOwner)
  scope: appConfig
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', appConfigDataOwner)
    principalId: adminObjectId
    principalType: 'User'
  }
}

output acrName string = acr.name
output acrLoginServer string = acr.properties.loginServer
output appConfigName string = appConfig.name
output appConfigEndpoint string = appConfig.properties.endpoint
```

**`infra/modules/shared-access.bicep`** (lets an environment's identity use the shared resources)

```bicep
// Deployed into the shared resource group by main.bicep
param acrName string
param appConfigName string
param principalId string

var acrPull = '7f951dda-4ed3-4680-a7ca-43fe172d538d'
var appConfigDataReader = '516239f1-63e1-4d78-a4de-a74fb236a071'

resource acr 'Microsoft.ContainerRegistry/registries@2023-07-01' existing = {
  name: acrName
}

resource appConfig 'Microsoft.AppConfiguration/configurationStores@2023-03-01' existing = {
  name: appConfigName
}

resource acrPullAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(acr.id, principalId, acrPull)
  scope: acr
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', acrPull)
    principalId: principalId
    principalType: 'ServicePrincipal'
  }
}

resource appConfigReaderAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(appConfig.id, principalId, appConfigDataReader)
  scope: appConfig
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', appConfigDataReader)
    principalId: principalId
    principalType: 'ServicePrincipal'
  }
}
```

### 4.4 Bicep: one environment

**`infra/main.bicep`** (deployed twice: once to `rg-prodcat-test`, once to `rg-prodcat-live`)

```bicep
// One ProductCatalog environment (test or live). Deploy with scripts/provision-env.ps1.
targetScope = 'resourceGroup'

@allowed(['test', 'live'])
param environmentName string

param location string = resourceGroup().location

@description('Full image reference, e.g. acrprodcatxxxx.azurecr.io/productcatalog-api:42')
param containerImage string

param sharedResourceGroup string
param acrName string
param appConfigName string

@description('Object ID of the person deploying (gets Key Vault Secrets Officer).')
param adminObjectId string

var suffix = uniqueString(resourceGroup().id)
var tags = { app: 'productcatalog', environment: environmentName }
var roleIds = {
  keyVaultSecretsUser: '4633458b-17de-408a-b874-0445c86b69e6'
  keyVaultSecretsOfficer: 'b86a8fe4-44ce-4948-aee5-eccb2c155cd7'
  serviceBusDataSender: '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39'
  serviceBusDataReceiver: '4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0'
}

// ---------- Shared resources (other resource group) ----------
resource acr 'Microsoft.ContainerRegistry/registries@2023-07-01' existing = {
  name: acrName
  scope: resourceGroup(sharedResourceGroup)
}

resource appConfig 'Microsoft.AppConfiguration/configurationStores@2023-03-01' existing = {
  name: appConfigName
  scope: resourceGroup(sharedResourceGroup)
}

// ---------- Identity: the app's single, passwordless identity ----------
resource identity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: 'id-prodcat-${environmentName}'
  location: location
  tags: tags
}

module sharedAccess 'modules/shared-access.bicep' = {
  name: 'shared-access-${environmentName}'
  scope: resourceGroup(sharedResourceGroup)
  params: {
    acrName: acrName
    appConfigName: appConfigName
    principalId: identity.properties.principalId
  }
}

// ---------- Monitoring ----------
resource logs 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'log-prodcat-${environmentName}'
  location: location
  tags: tags
  properties: {
    sku: { name: 'PerGB2018' }
    retentionInDays: 30
    workspaceCapping: { dailyQuotaGb: json('0.05') }   // cost guardrail: ~1.5 GB/month max
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: 'appi-prodcat-${environmentName}'
  location: location
  tags: tags
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: logs.id
  }
}

// ---------- Key Vault (RBAC authorization, no access policies) ----------
resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'kv-prodcat-${environmentName}-${take(suffix, 6)}'
  location: location
  tags: tags
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    softDeleteRetentionInDays: 7
  }
}

resource kvAppAccess 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, identity.id, roleIds.keyVaultSecretsUser)
  scope: keyVault
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', roleIds.keyVaultSecretsUser)
    principalId: identity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource kvAdminAccess 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, adminObjectId, roleIds.keyVaultSecretsOfficer)
  scope: keyVault
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', roleIds.keyVaultSecretsOfficer)
    principalId: adminObjectId
    principalType: 'User'
  }
}

// ---------- Azure SQL: free offer, Entra-only auth ----------
resource sqlServer 'Microsoft.Sql/servers@2023-08-01-preview' = {
  name: 'sql-prodcat-${environmentName}-${suffix}'
  location: location
  tags: tags
  properties: {
    minimalTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'
    administrators: {
      administratorType: 'ActiveDirectory'
      azureADOnlyAuthentication: true          // SQL logins disabled
      principalType: 'Application'
      login: identity.name
      sid: identity.properties.clientId        // applications are identified by client ID
      tenantId: tenant().tenantId
    }
  }
}

// Container Apps (consumption) has no fixed outbound IP, so allow Azure services.
// Production: VNet integration + private endpoint (costs extra).
resource sqlAllowAzure 'Microsoft.Sql/servers/firewallRules@2023-08-01-preview' = {
  parent: sqlServer
  name: 'AllowAllWindowsAzureIps'
  properties: { startIpAddress: '0.0.0.0', endIpAddress: '0.0.0.0' }
}

resource database 'Microsoft.Sql/servers/databases@2023-08-01-preview' = {
  parent: sqlServer
  name: 'productcatalog'
  location: location
  tags: tags
  sku: { name: 'GP_S_Gen5_2', tier: 'GeneralPurpose', family: 'Gen5', capacity: 2 }
  properties: {
    useFreeLimit: true                          // the free offer
    freeLimitExhaustionBehavior: 'AutoPause'    // never bills: pauses until next month instead
    autoPauseDelay: 60
    minCapacity: json('0.5')
    maxSizeBytes: 34359738368                   // 32 GB
    requestedBackupStorageRedundancy: 'Local'
  }
}

// ---------- Service Bus (Basic: queues only) ----------
resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: 'sb-prodcat-${environmentName}-${suffix}'
  location: location
  tags: tags
  sku: { name: 'Basic', tier: 'Basic' }
  properties: { disableLocalAuth: true }        // no SAS keys: Entra ID only
}

resource queue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: serviceBus
  name: 'product-events'
  properties: {
    maxDeliveryCount: 5                         // after 5 failed attempts -> dead-letter queue
    lockDuration: 'PT1M'
  }
}

resource sbSendAccess 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(serviceBus.id, identity.id, roleIds.serviceBusDataSender)
  scope: serviceBus
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', roleIds.serviceBusDataSender)
    principalId: identity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbReceiveAccess 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(serviceBus.id, identity.id, roleIds.serviceBusDataReceiver)
  scope: serviceBus
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', roleIds.serviceBusDataReceiver)
    principalId: identity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

// ---------- Storage for the Function app ----------
resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'stprodcat${environmentName}${take(suffix, 8)}'
  location: location
  tags: tags
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
  }
}

// ---------- Container Apps ----------
resource containerEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: 'cae-prodcat-${environmentName}'
  location: location
  tags: tags
  properties: {
    appLogsConfiguration: {
      destination: 'log-analytics'
      logAnalyticsConfiguration: {
        customerId: logs.properties.customerId
        sharedKey: logs.listKeys().primarySharedKey
      }
    }
    workloadProfiles: [ { name: 'Consumption', workloadProfileType: 'Consumption' } ]
  }
}

resource api 'Microsoft.App/containerApps@2024-03-01' = {
  name: 'ca-prodcat-api-${environmentName}'
  location: location
  tags: tags
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: { '${identity.id}': {} }
  }
  dependsOn: [ sharedAccess, kvAppAccess, sbSendAccess ]   // roles exist before the first start
  properties: {
    managedEnvironmentId: containerEnv.id
    workloadProfileName: 'Consumption'
    configuration: {
      activeRevisionsMode: 'Single'
      ingress: { external: true, targetPort: 8080, transport: 'auto', allowInsecure: false }
      registries: [ { server: acr.properties.loginServer, identity: identity.id } ]
      secrets: [ { name: 'appinsights-connection-string', value: appInsights.properties.ConnectionString } ]
    }
    template: {
      containers: [
        {
          name: 'api'
          image: containerImage
          resources: { cpu: json('0.25'), memory: '0.5Gi' }
          env: [
            { name: 'AZURE_CLIENT_ID', value: identity.properties.clientId }
            { name: 'App__EnvironmentName', value: environmentName }
            { name: 'ConnectionStrings__CatalogDb', value: 'Server=tcp:${sqlServer.properties.fullyQualifiedDomainName},1433;Database=${database.name};Authentication=Active Directory Managed Identity;User Id=${identity.properties.clientId};Encrypt=True;Connection Timeout=60;' }
            { name: 'AppConfig__Endpoint', value: appConfig.properties.endpoint }
            { name: 'AppConfig__Label', value: environmentName }
            { name: 'ServiceBus__FullyQualifiedNamespace', value: '${serviceBus.name}.servicebus.windows.net' }
            { name: 'ServiceBus__QueueName', value: queue.name }
            { name: 'APPLICATIONINSIGHTS_CONNECTION_STRING', secretRef: 'appinsights-connection-string' }
          ]
          probes: [
            { type: 'Liveness', httpGet: { path: '/health/live', port: 8080 }, initialDelaySeconds: 5, periodSeconds: 30 }
            { type: 'Readiness', httpGet: { path: '/health/live', port: 8080 }, initialDelaySeconds: 3, periodSeconds: 10 }
          ]
        }
      ]
      scale: {
        minReplicas: 0            // scale to zero = no compute charge when idle
        maxReplicas: 2
        rules: [ { name: 'http-requests', http: { metadata: { concurrentRequests: '20' } } } ]
      }
    }
  }
}

output apiUrl string = 'https://${api.properties.configuration.ingress.fqdn}'
output containerAppName string = api.name
output keyVaultName string = keyVault.name
output sqlServerName string = sqlServer.name
output serviceBusFqdn string = '${serviceBus.name}.servicebus.windows.net'
output serviceBusName string = serviceBus.name
output storageAccountName string = storage.name
output functionAppName string = 'func-prodcat-${environmentName}-${take(suffix, 6)}'
output identityResourceId string = identity.id
output identityClientId string = identity.properties.clientId
output appInsightsConnectionString string = appInsights.properties.ConnectionString
```

In **VS Code**, the Bicep extension gives IntelliSense and red squiggles. Run `az bicep build --file infra/main.bicep` to check the syntax, and expect only warnings (preview API versions).

### 4.5 Provisioning scripts

**`scripts/variables.ps1`** (dot-source this in every new terminal: `. ./scripts/variables.ps1`)

```powershell
$Location  = 'eastus2'              # your region from 0.6
$SharedRg  = 'rg-prodcat-shared'
$ImageRepo = 'productcatalog-api'

$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $true   # make failed az commands stop the script

function Get-EnvRg([string] $Environment) { "rg-prodcat-$Environment" }

# New role assignments take 1-5 minutes to apply; retry instead of failing
function Invoke-WithRetry([scriptblock] $Action, [int] $Attempts = 10) {
    for ($i = 1; $i -le $Attempts; $i++) {
        try { return & $Action }
        catch {
            if ($i -eq $Attempts) { throw }
            Write-Host "  waiting for role assignments to apply ($i/$Attempts)..."
            Start-Sleep -Seconds 30
        }
    }
}
```

**`scripts/provision-shared.ps1`**

```powershell
# Creates the shared resource group, ACR + App Configuration, and the first image (via ACR Tasks)
. "$PSScriptRoot/variables.ps1"
$repoRoot = Resolve-Path "$PSScriptRoot/.."
$me = az ad signed-in-user show --query id -o tsv

az group create --name $SharedRg --location $Location --tags app=productcatalog | Out-Null
$out = az deployment group create --resource-group $SharedRg --name shared `
    --template-file "$repoRoot/infra/shared.bicep" --parameters adminObjectId=$me `
    --query properties.outputs -o json | ConvertFrom-Json

$acr   = $out.acrName.value
$appcs = $out.appConfigName.value
Write-Host "ACR: $acr   App Configuration: $appcs"

# Default (unlabelled) setting shared by every environment
Invoke-WithRetry {
    az appconfig kv set --name $appcs --key 'Catalog:Banner' --value 'Welcome to ProductCatalog' --auth-mode login --yes | Out-Null
}

# Build the first image IN AZURE with ACR Tasks - no local Docker needed
az acr build --registry $acr --image "${ImageRepo}:initial" `
    --file "$repoRoot/src/ProductCatalog.Api/Dockerfile" $repoRoot
```

**`scripts/provision-env.ps1`**

```powershell
# Creates or updates one environment. Safe to re-run (it keeps the currently deployed image).
param(
    [Parameter(Mandatory)] [ValidateSet('test', 'live')] [string] $Environment,
    [string] $ImageTag
)
. "$PSScriptRoot/variables.ps1"
$repoRoot = Resolve-Path "$PSScriptRoot/.."
$rg       = Get-EnvRg $Environment
$appName  = "ca-prodcat-api-$Environment"
$me       = az ad signed-in-user show --query id -o tsv
$shared   = az deployment group show --resource-group $SharedRg --name shared --query properties.outputs -o json | ConvertFrom-Json

az group create --name $rg --location $Location --tags app=productcatalog environment=$Environment | Out-Null

# Which image? -ImageTag if given; else whatever is already running; else 'initial'
$image = "$($shared.acrLoginServer.value)/${ImageRepo}:$(if ($ImageTag) { $ImageTag } else { 'initial' })"
if (-not $ImageTag) {
    $running = az containerapp list --resource-group $rg --query "[?name=='$appName'].properties.template.containers[0].image | [0]" -o tsv
    if ($running) { $image = $running }
}
Write-Host "Deploying infrastructure for '$Environment' with image $image (5-10 minutes)..."

# 1. Infrastructure
$out = az deployment group create --resource-group $rg --name main `
    --template-file "$repoRoot/infra/main.bicep" `
    --parameters environmentName=$Environment containerImage=$image sharedResourceGroup=$SharedRg `
                 acrName=$($shared.acrName.value) appConfigName=$($shared.appConfigName.value) adminObjectId=$me `
    --query properties.outputs -o json | ConvertFrom-Json

# 2. Key Vault secret (demo value) - read by the app through an App Configuration Key Vault reference
$kv = $out.keyVaultName.value
$hasSecret = Invoke-WithRetry { az keyvault secret list --vault-name $kv --query "[?name=='SupplierApiKey'] | length(@)" -o tsv }
if ($hasSecret -eq '0') {
    az keyvault secret set --vault-name $kv --name SupplierApiKey --value ([guid]::NewGuid().ToString('N')) | Out-Null
}

# 3. App Configuration values for this environment (label = environment name)
$appcs = $shared.appConfigName.value
az appconfig kv set --name $appcs --key 'Catalog:Banner' --value "Welcome to the $Environment environment" --label $Environment --auth-mode login --yes | Out-Null
az appconfig kv set --name $appcs --key 'Catalog:Sentinel' --value '1' --label $Environment --auth-mode login --yes | Out-Null
az appconfig kv set-keyvault --name $appcs --key 'Catalog:SupplierApiKey' --label $Environment `
    --secret-identifier "https://$kv.vault.azure.net/secrets/SupplierApiKey" --auth-mode login --yes | Out-Null

# 4. Function app on Flex Consumption (created once; code is deployed by the pipeline)
$func = $out.functionAppName.value
$exists = az functionapp list --resource-group $rg --query "[?name=='$func'] | length(@)" -o tsv
if ($exists -eq '0') {
    Write-Host "Creating function app $func..."
    az functionapp create --resource-group $rg --name $func --storage-account $out.storageAccountName.value `
        --flexconsumption-location $Location --runtime dotnet-isolated --runtime-version 10.0 `
        --disable-app-insights true | Out-Null
}
az functionapp identity assign --resource-group $rg --name $func --identities $out.identityResourceId.value | Out-Null
az functionapp config appsettings set --resource-group $rg --name $func --settings `
    "ServiceBusConnection__fullyQualifiedNamespace=$($out.serviceBusFqdn.value)" `
    'ServiceBusConnection__credential=managedidentity' `
    "ServiceBusConnection__clientId=$($out.identityClientId.value)" `
    "APPLICATIONINSIGHTS_CONNECTION_STRING=$($out.appInsightsConnectionString.value)" | Out-Null

Write-Host "`nDone. '$Environment' API: $($out.apiUrl.value)"
Write-Host "Container app: $appName   Function app: $func   Resource group: $rg"
```

### 4.6 Run it

```powershell
. ./scripts/variables.ps1
./scripts/provision-shared.ps1            # ~5 min (the ACR build streams its log)
./scripts/provision-env.ps1 -Environment test   # ~10 min
./scripts/provision-env.ps1 -Environment live   # ~10 min
```

Write down the two API URLs and the two function app names the script prints. You need them for the pipeline.

### 4.7 First check

Open `<test API URL>/api/info`. The first call can take 30–60 seconds: the container starts from zero, then Azure SQL resumes and the migration runs. You should see:

```json
{ "environment": "test", "version": "dev", "banner": "Welcome to the test environment", "supplierApiKeyConfigured": true }
```

The values prove the setup end to end:

- `banner` came from App Configuration, using the `test` label.
- `supplierApiKeyConfigured: true` means the app followed a Key Vault reference using its managed identity.
- `/api/products` returning the 3 seed products means the passwordless SQL connection and the migration worked.

Repeat for Live. Then commit:

```powershell
git add .
git commit -m "Phase 4: Dockerfile, Function, Bicep and provisioning scripts"
```

The Function has no code deployed yet. The pipeline deploys it in phase 5. If you want to try it now: `cd src/ProductCatalog.Functions; func azure functionapp publish <test function app name>`.

## Phase 5: Azure DevOps CI/CD to Test and Live (3 hours)

By the end of this phase every push to `main` runs a pipeline:

1. **Build**: compile, run the 11 tests, then build the image once in ACR, tagged with the build ID.
2. **Deploy to Test**: deploy that image and the Function zip, then run the smoke tests.
3. **Wait** for your approval.
4. **Deploy to Live**: deploy the *same* image and run the same smoke tests.

The pipeline only ships code. Infrastructure changes go through `provision-env.ps1`. The interview section explains why.

### 5.1 Push the code to Azure Repos

In Azure DevOps, open **Repos** in your `ProductCatalog` project and copy the HTTPS clone URL.

```powershell
git remote add origin https://dev.azure.com/<your-org>/ProductCatalog/_git/ProductCatalog
git push -u origin main
```

A browser window opens to sign in (Git Credential Manager). In **Visual Studio**, use **Git Changes → Push**. In **VS Code**, use **Source Control → … → Push**.

### 5.2 Create the Azure service connection (no secrets)

1. Go to **Project settings** (bottom left) → **Service connections** → **New service connection** → **Azure Resource Manager**.
2. For the identity type, choose **App registration (automatic)**. For the credential, choose **Workload identity federation**.
3. Set **Scope level** to **Subscription**, pick your subscription, and leave the resource group blank.
4. Name the connection `sc-prodcat-azure` and tick **Grant access permission to all pipelines**. Save.

Azure DevOps creates an Entra app registration and gives it **Contributor** on the subscription. It signs in with short-lived federated tokens, so there is no client secret to leak or rotate.

### 5.3 Build agent

- **Option A: Microsoft-hosted (optional: only after you request the free grant).** Nothing to do. The pipeline uses `ubuntu-latest`.
- **Option B: self-hosted on your PC (recommended: works immediately, free).**
  1. In Azure DevOps, click your avatar (top right) → **Personal access tokens** → **New token**. Scope: **Agent Pools (Read & manage)**, expiry 30 days. Copy it.
  2. Go to **Project settings → Agent pools → Default → New agent → Windows**, download the zip, and extract it to `C:\agents\prodcat`.
  3. In that folder run `.\config.cmd`. Enter the server URL `https://dev.azure.com/<your-org>`, choose authentication **PAT**, paste the token, and press Enter for the remaining defaults.
  4. Run `.\run.cmd` and leave that window open while pipelines run.
  5. The pipeline uses this agent by default. When you run it, leave **Use self-hosted agent** ticked. The agent uses the .NET SDK, Azure CLI and PowerShell 7 you installed in phase 0, and it only runs while run.cmd is open on your PC.

### 5.4 Environments and the Live approval gate

1. Go to **Pipelines → Environments → New environment**. Name it `productcatalog-test`, choose Resource **None**, and create it.
2. Create `productcatalog-live` the same way.
3. Open `productcatalog-live` → **⋮** → **Approvals and checks** → **+** → **Approvals**. Add yourself as approver, set the timeout to 1 day, and create it.

Every deployment then shows up in the environment's history: which build reached Test and Live, and when. That deployment history is the audit trail.

### 5.5 The pipeline files

Replace the three `<…>` placeholders with the values printed in phase 4. To see them again, run `az acr list -o table` and `az functionapp list -o table`.

**`pipelines/azure-pipelines.yml`**

```yaml
# Build once, deploy the same image to Test, then (after approval) to Live
trigger:
  branches:
    include: [ main ]
  paths:
    exclude: [ README.md, docs/* ]

pr: none   # with Azure Repos, PR validation is configured as a branch policy instead

parameters:
- name: useSelfHostedAgent
  displayName: Use self-hosted agent (pool 'Default')
  type: boolean
  default: true

variables:
  serviceConnection: sc-prodcat-azure
  acrName: <acr name, e.g. acrprodcatabc123>
  imageRepo: productcatalog-api
  imageTag: $(Build.BuildId)
  buildConfiguration: Release

pool:
  ${{ if parameters.useSelfHostedAgent }}:
    name: Default
  ${{ else }}:
    vmImage: ubuntu-latest

stages:
- stage: Build
  displayName: Build, test, publish image
  jobs:
  - job: Build
    steps:
    - task: UseDotNet@2
      displayName: Install .NET 10 SDK
      inputs:
        packageType: sdk
        version: 10.0.x

    - script: dotnet restore
      displayName: Restore

    - script: dotnet build --no-restore --configuration $(buildConfiguration)
      displayName: Build

    - script: dotnet test --no-build --configuration $(buildConfiguration) --logger trx --results-directory $(Agent.TempDirectory)/TestResults
      displayName: Unit + integration tests

    - task: PublishTestResults@2
      displayName: Publish test results
      condition: succeededOrFailed()
      inputs:
        testResultsFormat: VSTest
        testResultsFiles: '**/*.trx'
        searchFolder: $(Agent.TempDirectory)/TestResults

    - script: dotnet publish src/ProductCatalog.Functions --configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)/functions
      displayName: Publish Function app

    - task: ArchiveFiles@2
      displayName: Zip Function app
      inputs:
        rootFolderOrFile: $(Build.ArtifactStagingDirectory)/functions
        includeRootFolder: false
        archiveType: zip
        archiveFile: $(Build.ArtifactStagingDirectory)/drop/functions.zip

    - task: CopyFiles@2
      displayName: Copy smoke test script
      inputs:
        SourceFolder: scripts
        Contents: smoke-test.ps1
        TargetFolder: $(Build.ArtifactStagingDirectory)/drop

    - publish: $(Build.ArtifactStagingDirectory)/drop
      artifact: drop
      displayName: Publish artifact

    - task: AzureCLI@2
      displayName: Build + push image with ACR Tasks
      inputs:
        azureSubscription: sc-prodcat-azure
        scriptType: pscore
        scriptLocation: inlineScript
        inlineScript: |
          az acr build --registry $(acrName) --image "$(imageRepo):$(imageTag)" --file src/ProductCatalog.Api/Dockerfile .

- template: templates/deploy-env.yml
  parameters:
    environmentName: test
    dependsOn: Build
    resourceGroup: rg-prodcat-test
    containerApp: ca-prodcat-api-test
    functionApp: <test function app name, e.g. func-prodcat-test-abc123>

- template: templates/deploy-env.yml
  parameters:
    environmentName: live
    dependsOn: Deploy_test
    resourceGroup: rg-prodcat-live
    containerApp: ca-prodcat-api-live
    functionApp: <live function app name, e.g. func-prodcat-live-def456>
```

**`pipelines/templates/deploy-env.yml`** (one stage template used for both environments, so Test and Live are deployed the same way)

```yaml
parameters:
- name: environmentName
  type: string
- name: dependsOn
  type: string
- name: resourceGroup
  type: string
- name: containerApp
  type: string
- name: functionApp
  type: string
- name: serviceConnection
  type: string
  default: sc-prodcat-azure

stages:
- stage: Deploy_${{ parameters.environmentName }}
  displayName: Deploy to ${{ parameters.environmentName }}
  dependsOn: ${{ parameters.dependsOn }}
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: Deploy
    displayName: Deploy + smoke test
    environment: productcatalog-${{ parameters.environmentName }}   # Live has the approval check
    strategy:
      runOnce:
        deploy:
          steps:   # the 'drop' artifact is downloaded automatically to $(Pipeline.Workspace)/drop
          - task: AzureCLI@2
            displayName: Deploy API image (new Container Apps revision)
            inputs:
              azureSubscription: ${{ parameters.serviceConnection }}
              scriptType: pscore
              scriptLocation: inlineScript
              inlineScript: |
                az extension add --name containerapp --upgrade --yes --only-show-errors
                $login = az acr show --name $(acrName) --query loginServer -o tsv
                az containerapp update `
                  --resource-group ${{ parameters.resourceGroup }} `
                  --name ${{ parameters.containerApp }} `
                  --image "$login/$(imageRepo):$(imageTag)" `
                  --set-env-vars "App__Version=$(imageTag)" `
                  --revision-suffix "b$(imageTag)" `
                  --only-show-errors | Out-Null

          - task: AzureCLI@2
            displayName: Deploy Function app (zip)
            inputs:
              azureSubscription: ${{ parameters.serviceConnection }}
              scriptType: pscore
              scriptLocation: inlineScript
              inlineScript: |
                az functionapp deployment source config-zip `
                  --resource-group ${{ parameters.resourceGroup }} `
                  --name ${{ parameters.functionApp }} `
                  --src "$(Pipeline.Workspace)/drop/functions.zip"

          - task: AzureCLI@2
            displayName: Smoke test ${{ parameters.environmentName }}
            inputs:
              azureSubscription: ${{ parameters.serviceConnection }}
              scriptType: pscore
              scriptLocation: inlineScript
              inlineScript: |
                $fqdn = az containerapp show --resource-group ${{ parameters.resourceGroup }} --name ${{ parameters.containerApp }} --query properties.configuration.ingress.fqdn -o tsv
                & "$(Pipeline.Workspace)/drop/smoke-test.ps1" -BaseUrl "https://$fqdn" `
                  -ExpectedEnvironment ${{ parameters.environmentName }} -ExpectedVersion $(imageTag)
                if ($LASTEXITCODE -ne 0) { throw 'Smoke tests failed' }
```

**`scripts/smoke-test.ps1`** (the post-deployment tests; also runs by hand against any URL)

```powershell
<#
  Post-deployment smoke test.
  Pipeline: runs after every deployment.  By hand:  ./scripts/smoke-test.ps1 -BaseUrl https://<app>.azurecontainerapps.io
#>
param(
    [Parameter(Mandatory)] [string] $BaseUrl,
    [string] $ExpectedEnvironment,
    [string] $ExpectedVersion,
    [int] $TimeoutSeconds = 300
)
$ErrorActionPreference = 'Stop'
$BaseUrl = $BaseUrl.TrimEnd('/')
$failures = 0

function Check([string] $Name, [bool] $Condition) {
    if ($Condition) { Write-Host "PASS  $Name" -ForegroundColor Green }
    else { Write-Host "FAIL  $Name" -ForegroundColor Red; $script:failures++ }
}

# 1. Wait until the NEW revision is serving and the database answers
#    (scale from zero + serverless SQL resume can take ~60 s)
Write-Host "Waiting for $BaseUrl ..."
$deadline = (Get-Date).AddSeconds($TimeoutSeconds)
$ready = $false
while (-not $ready -and (Get-Date) -lt $deadline) {
    try {
        $info   = Invoke-RestMethod "$BaseUrl/api/info" -TimeoutSec 60
        $health = Invoke-WebRequest "$BaseUrl/health/ready" -TimeoutSec 60 -SkipHttpErrorCheck
        $versionOk = (-not $ExpectedVersion) -or ($info.version -eq $ExpectedVersion)
        $ready = $versionOk -and ($health.StatusCode -eq 200)
    } catch { }
    if (-not $ready) { Start-Sleep -Seconds 10 }
}
Check "API ready (health 200, version '$ExpectedVersion')" $ready
if (-not $ready) { exit 1 }

# 2. Configuration came from App Configuration + Key Vault
if ($ExpectedEnvironment) { Check "Environment is '$ExpectedEnvironment'" ($info.environment -eq $ExpectedEnvironment) }
Check 'Key Vault reference resolved' ($info.supplierApiKeyConfigured -eq $true)

# 3. Read path
$products = @(Invoke-RestMethod "$BaseUrl/api/products")
Check "GET /api/products returns data ($($products.Count) items)" ($products.Count -ge 1)

# 4. Write path: create -> read -> delete (the create also publishes a ProductCreated event)
$body = @{ name = "Smoke test $(Get-Date -Format 'yyyyMMdd-HHmmss')"; description = 'Created by smoke-test.ps1'; price = 1.23; stock = 1 } | ConvertTo-Json
$created = Invoke-RestMethod "$BaseUrl/api/products" -Method Post -Body $body -ContentType 'application/json'
Check "POST /api/products created id $($created.id)" ($created.id -gt 0)
$fetched = Invoke-RestMethod "$BaseUrl/api/products/$($created.id)"
Check 'GET by id returns the new product' ($fetched.name -eq $created.name)
$delete = Invoke-WebRequest "$BaseUrl/api/products/$($created.id)" -Method Delete -SkipHttpErrorCheck
Check 'DELETE returns 204' ($delete.StatusCode -eq 204)

# 5. Validation
$bad = Invoke-WebRequest "$BaseUrl/api/products" -Method Post -Body '{"name":"","price":0,"stock":-1}' -ContentType 'application/json' -SkipHttpErrorCheck
Check 'Invalid product returns 400' ($bad.StatusCode -eq 400)

if ($failures -gt 0) { Write-Host "$failures check(s) failed" -ForegroundColor Red; exit 1 }
Write-Host 'All smoke tests passed.' -ForegroundColor Green
```

Try the smoke test locally against Test before you commit:

```powershell
./scripts/smoke-test.ps1 -BaseUrl <test API URL> -ExpectedEnvironment test
```

Then commit and push:

```powershell
git add .
git commit -m "Phase 5: multi-stage Azure Pipeline with Test and Live"
git push
```

Editor tips: the **Azure Pipelines** extension in VS Code gives YAML IntelliSense. In Visual Studio, YAML files open with schema-less highlighting, which is fine; the pipeline editor in the browser validates the YAML too.

### 5.6 Create and run the pipeline

1. Go to **Pipelines → New pipeline → Azure Repos Git → ProductCatalog → Existing Azure Pipelines YAML file**. Choose branch `main`, path `/pipelines/azure-pipelines.yml`, and click **Continue**.
2. Click **Run** (leave **Use self-hosted agent** ticked, which is the default; untick it only if you requested the hosted agent).
3. The first run pauses with **This pipeline needs permission to access a resource**. Click **View → Permit** for the service connection and each environment. This happens once.
4. Watch the stages: **Build** (\~5 min), **Deploy to test** (\~3 min), then **Deploy to live** waits with **Review**. Open the Test URL yourself, then click **Approve**.

What good looks like:

- The **Tests** tab shows 11 passed.
- Each smoke-test step prints 8 `PASS` lines.
- In **Environments**, both environments show the same build number.
- `/api/info` on both URLs shows `"version": "<that build number>"`.

### 5.7 Optional: protect `main` (10 minutes, good to mention)

Go to **Repos → Branches → main → ⋮ → Branch policies**:

- Require a minimum of 1 reviewer. You can allow requestors to approve their own changes on a solo project.
- Add **Build validation** using this pipeline.

Pull requests then build and test before merge. Only merges to `main` deploy, because of the `condition` in the template.

## Phase 6: Verify the deployed system (1 hour)

By the end of this phase you have seen every part working. These six checks double as your live interview demo. Do them against **Test**: Live works the same way.

Load your names first:

```powershell
. ./scripts/variables.ps1
$rg    = 'rg-prodcat-test'
$app   = 'ca-prodcat-api-test'
$appcs = az appconfig list -g $SharedRg --query [0].name -o tsv
$kv    = az keyvault list -g $rg --query [0].name -o tsv
$sb    = az servicebus namespace list -g $rg --query [0].name -o tsv
$url   = 'https://' + (az containerapp show -g $rg -n $app --query properties.configuration.ingress.fqdn -o tsv)
```

### Check 1: Automated smoke tests

```powershell
./scripts/smoke-test.ps1 -BaseUrl $url -ExpectedEnvironment test
```

Expect 8 `PASS` lines. For manual calls, change `@baseUrl` in `ProductCatalog.Api.http` to the Test URL and send the requests from your editor.

### Check 2: Distributed tracing (OpenTelemetry) and KQL

I**n the portal, open appi-prodcat-test → Logs. Pas**te one query at a time from this file. Also try **Application map**, which draws API → SQL / Service Bus → Function automatically, and **Transaction search** for a POST request.

**`scripts/queries.kql`**

```kusto
// 1. Requests by endpoint: volume, failures, p95 latency (last 24 h)
requests
| where timestamp > ago(24h)
| summarize total = count(), failed = countif(success == false), p95_ms = percentile(duration, 95) by name
| order by total desc

// 2. Dependencies the API calls (SQL, Service Bus, App Configuration, Key Vault)
dependencies
| where timestamp > ago(24h)
| summarize calls = count(), avg_ms = avg(duration), failed = countif(success == false) by type, target
| order by avg_ms desc

// 3. One product creation end to end: API -> SQL -> Service Bus -> Function
let op = toscalar(requests
    | where name has "POST" and url has "/api/products"
    | top 1 by timestamp desc
    | project operation_Id);
union requests, dependencies, traces
| where operation_Id == op
| project timestamp, itemType, cloud_RoleName, name, message, duration, success
| order by timestamp asc

// 4. What the Function did
traces
| where timestamp > ago(1h) and message has "ProductCreated"
| project timestamp, cloud_RoleName, message
| order by timestamp desc

// 5. Exceptions grouped
exceptions
| where timestamp > ago(24h)
| summarize occurrences = count() by type, outerMessage
| order by occurrences desc
```

Container console logs live in the environment's Log Analytics workspace. Open **log-prodcat-test → Logs**:

```kusto
ContainerAppConsoleLogs_CL
| where ContainerAppName_s == "ca-prodcat-api-test"
| project TimeGenerated, RevisionName_s, Log_s
| order by TimeGenerated desc
| take 50
```

The same logs from the CLI:

```powershell
az containerapp logs show -g $rg -n $app --tail 50
az containerapp revision list -g $rg -n $app -o table     # one revision per deployment
```

Telemetry takes 2–5 minutes to appear. If query 3 shows only the API rows, use query 4 for the Function side. Message correlation across Service Bus depends on SDK versions.

### Check 3: Change configuration without redeploying (App Configuration)

```powershell
az appconfig kv set -n $appcs --key Catalog:Banner --value 'Summer sale (changed live in App Configuration)' --label test --auth-mode login --yes
az appconfig kv set -n $appcs --key Catalog:Sentinel --value (Get-Date -Format 'yyyyMMddHHmmss') --label test --auth-mode login --yes
```

Within 5 minutes (the refresh interval), `GET $url/api/info` shows the new banner. No pipeline run and no restart. Live still shows its own banner because it reads the `live` label.

### Check 4: Rotate a secret (Key Vault)

```powershell
az keyvault secret set --vault-name $kv --name SupplierApiKey --value ([guid]::NewGuid().ToString('N')) | Out-Null
az appconfig kv set -n $appcs --key Catalog:Sentinel --value (Get-Date -Format 'yyyyMMddHHmmss') --label test --auth-mode login --yes
```

The App Configuration reference uses the **versionless** secret URI, so the app picks up the new version on the next refresh. Talking point: the app never stores the secret value, only a pointer to it, and RBAC decides who can read it.

### Check 5: Messaging, including the dead-letter queue

Create a product (smoke test or `.http` file), then run KQL query 4. You should see `Processed ProductCreated for product …`.

To see a poison message dead-lettered, first give yourself data-plane rights. Local (SAS) auth is off, so the portal uses your Entra identity.

```powershell
$me = az ad signed-in-user show --query id -o tsv
az role assignment create --assignee $me --role 'Azure Service Bus Data Owner' `
  --scope (az servicebus namespace show -g $rg -n $sb --query id -o tsv)
```

Then in the portal:

1. Open **sb-prodcat-test-… → Queues → product-events → Service Bus Explorer**.
2. Use **Send messages** with the body `{"hello":"world"}`.
3. Wait about 30 seconds, then open the **Dead-letter** tab and **Peek**. The message is there with `DeadLetterReason = InvalidPayload`, set by the Function.

### Check 6: Revisions and rollback

Each deployment created a revision named `ca-prodcat-api-test--b<BuildId>`. To roll back Live:

1. In Azure DevOps, open the pipeline run of the **last good build**.
2. On its **Deploy to live** stage, choose **Rerun stage**.

That redeploys that build's exact image tag, because images are immutable and tagged by build ID. The CLI equivalent:

```powershell
az containerapp update -g rg-prodcat-live -n ca-prodcat-api-live --image <acr>.azurecr.io/productcatalog-api:<good BuildId>
```

For zero-downtime canary releases you would switch to multiple-revision mode and shift traffic gradually (`az containerapp revision set-mode --mode multiple` and `az containerapp ingress traffic set`). Mention it; you don't need to build it.

### Verification checklist (screenshot each one for the README)

- [ ] Pipeline run showing Build → Deploy to test → approval → Deploy to live, all green
- [ ] Tests tab: 11 passed
- [ ] Smoke test log with 8 PASS lines
- [ ] Environments view: Test and Live on the same build
- [ ] `/api/info` for Test and for Live, showing different banners and the same version
- [ ] Application map
- [ ] KQL query 3 result (end-to-end trace)
- [ ] Dead-letter message with `InvalidPayload`
- [ ] Cost Management view showing the monthly cost

## Phase 7: Publish to GitHub for the interview (30 minutes)

Azure Repos stays the source that drives the pipeline. GitHub holds a public copy that interviewers can browse.

### 7.1 Check nothing secret is committed

```powershell
git grep -n -i -E "password=|accountkey|sharedaccesskey|client_secret"
```

This should print nothing. There are no secrets by design: local SQL uses user secrets, and Azure uses managed identities. The ACR, function app and resource names in the YAML are not secrets.

### 7.2 Push a copy

1. On GitHub, create a **public** repository named `productcatalog-azure`. Add **no** README or .gitignore, because the repo must start empty.
2. Push to it:

```powershell
git remote add github https://github.com/<your-user>/productcatalog-azure.git
git push github main
```

From now on, push to both after each change: `git push origin main; git push github main`. In Visual Studio, the **Git Changes → Push** dropdown lets you pick the remote.

### 7.3 Screenshots and status badge

1. Save the checklist screenshots from phase 6 in `docs/images/`.
2. In Azure DevOps, open your pipeline → **⋮** → **Status badge** and copy the Markdown. Paste it at the top of the README.

### 7.4 README.md (replace the placeholders, keep it short)

```markdown
# ProductCatalog: ASP.NET Core on Azure (Test + Live)

<status badge markdown here>

A .NET 10 minimal API with Azure SQL, containerised and deployed by an Azure DevOps
multi-stage pipeline to two Azure Container Apps environments, with an approval gate before Live.

## Architecture
![Application map](docs/images/application-map.png)

- **Hosting:** Azure Container Apps (scale to zero), image built by ACR Tasks
- **Data:** Azure SQL Database (free offer, serverless), EF Core migrations
- **Messaging:** Service Bus queue -> Azure Function (isolated worker, Flex Consumption), dead-lettering
- **Config & secrets:** App Configuration (labels per environment, dynamic refresh) + Key Vault references
- **Identity:** one user-assigned managed identity per environment, no passwords or keys anywhere
- **Observability:** OpenTelemetry -> Application Insights, KQL in `scripts/queries.kql`
- **IaC:** Bicep (`infra/`), provisioning scripts (`scripts/`)
- **CI/CD:** `pipelines/azure-pipelines.yml`: build + 11 tests -> Test -> approval -> Live, smoke tests after each deploy

## Run locally
1. `docker start productcatalog-sql` (or LocalDB)
2. `dotnet run --project src/ProductCatalog.Api` and open http://localhost:5080/api/info
3. `dotnet test`

## Cost
About US$5-6/month for both environments, by design: scale to zero, SQL free offer, Free/Basic tiers.

## Screenshots
| Pipeline | Environments | Trace |
|---|---|---|
| ![](docs/images/pipeline.png) | ![](docs/images/environments.png) | ![](docs/images/trace.png) |
```

Commit and push to both remotes. **Don't put the live URLs in the public README.** Open them during the interview instead: a public URL invites traffic, and traffic costs money.

## Phase 8: Interview talking points (1 hour to rehearse)

Interviewers want three things: what you built, why you chose each piece, and what you would change at scale. Rehearse the 2-minute walkthrough out loud. Then use the table to answer follow-ups in two or three sentences each.

### The 2-minute walkthrough

1. **What it is.** "ProductCatalog is a .NET 10 minimal API on Azure SQL. It runs in two environments, Test and Live, on Azure Container Apps, and an Azure DevOps multi-stage pipeline deploys it."
2. **The flow.** "A push to main runs build and 11 tests. Then ACR Tasks builds the image once, tagged with the build ID. The pipeline deploys it to Test and runs smoke tests. It waits for my approval, then deploys *the same image* to Live and runs the same smoke tests."
3. **Security.** "There are no secrets anywhere. Each environment has a user-assigned managed identity for ACR, SQL, Service Bus, App Configuration and Key Vault. SQL is Entra-only. The pipeline signs in to Azure with workload identity federation, so it has no client secret either."
4. **Events.** "Creating a product publishes a ProductCreated message to a Service Bus queue. An isolated-worker Azure Function on Flex Consumption processes it. Bad messages go to the dead-letter queue."
5. **Operations.** "OpenTelemetry sends traces to Application Insights, and I can follow one request from the API through SQL and Service Bus to the Function with KQL. Settings live in App Configuration with labels per environment, and they refresh without a redeploy."
6. **Cost.** "Both environments cost about five dollars a month, by design. Containers scale to zero, SQL uses the free offer with auto-pause, and everything else is on the Free or Basic tier."

### Likely questions

| Question | Your answer |
| --- | --- |
| Why Container Apps and not App Service or AKS? | Container Apps gives managed Kubernetes features (revisions, KEDA scaling, scale to zero) without running a cluster. App Service has no scale to zero, so it costs \~US$13 per environment all month. AKS is for teams that need full Kubernetes control and pay for nodes 24/7. For one API, Container Apps is the right size. |
| Why build the image once? | What I tested in Test is byte-for-byte what reaches Live. Rebuilding per environment can pull different base images or packages. Tags are the build ID, so rollback means redeploying an older tag. |
| How does the app authenticate to Azure? | `DefaultAzureCredential`. In Azure it uses the managed identity named by `AZURE_CLIENT_ID`; on my laptop it uses my `az login`. The same code runs in both places, and access is granted with Azure RBAC roles in Bicep. |
| Why is the managed identity the SQL admin? | My personal Microsoft account can't be the Entra admin of Azure SQL, so for the demo the app identity is the admin and runs migrations. In production an Entra **group** is admin and the app gets only the data roles (script below). Migrations then run from the pipeline with a separate identity. |
| Why doesn't the pipeline deploy the Bicep? | The service connection is Contributor, which can't create role assignments, and my templates create them. Options: grant the pipeline identity *Role Based Access Control Administrator* with a condition limiting which roles it can assign, add a `what-if` step, and gate infrastructure changes with their own approval. I kept infrastructure changes manual and reviewed. |
| Migrations at startup: is that OK? | Fine for a single-replica demo. At scale, two replicas could race, and the app shouldn't hold DDL rights. I'd generate an **EF migration bundle** (`dotnet ef migrations bundle`) in the build and run it as a pipeline step before the deploy. |
| What if Service Bus is down when a product is created? | The product is saved and the failure is logged, so the event is lost. The fix is the **transactional outbox**: write the event to an Outbox table in the same SQL transaction, and have a background worker publish it. |
| Service Bus vs Event Grid vs Event Hubs? | **Service Bus**: business messages that must not be lost (ordering, sessions, dead-lettering, transactions). **Event Grid**: lightweight notifications that something happened, push delivery, filters, retries. **Event Hubs**: high-volume telemetry streams. A ProductCreated *command to process* fits Service Bus. |
| Queue vs topic? | A queue has one consumer group. A topic with subscriptions fans out to many: email, search index, analytics. Topics need the Standard tier, so I'd move up when a second consumer appears. |
| How do you handle poison messages and retries? | `maxDeliveryCount` is 5, and the Function dead-letters invalid payloads immediately with a reason. Handlers must be **idempotent**, because Service Bus delivers at least once. `MessageId` lets you detect duplicates. |
| Functions hosting plans? | Flex Consumption: scale to zero, fast scaling, VNet support; the default now. Premium: always-warm instances. Dedicated: runs on an App Service plan. I used the isolated worker model because the in-process model doesn't support .NET 10. |
| How does scaling work? | Container Apps uses KEDA. My HTTP rule adds a replica per 20 concurrent requests, from 0 up to 2. A queue worker would use the `azure-servicebus` KEDA scaler on queue length instead. |
| App Configuration vs Key Vault? | App Configuration holds settings and feature flags, with labels per environment and dynamic refresh through a sentinel key. Key Vault holds secrets, with RBAC, auditing and versioning. App Configuration stores only a *reference* to the Key Vault secret, and the app resolves it with its own identity. |
| How do you troubleshoot a failing deployment? | Smoke-test output first. Then `az containerapp revision list` (is the new revision healthy?), `az containerapp logs show`, then KQL on `ContainerAppConsoleLogs_CL` and Application Insights `exceptions`. `/health/live` vs `/health/ready` tells me whether the process or a dependency is the problem. |
| What did you use each tool for? | **VS Code**: Bicep authoring with validation, YAML IntelliSense, REST Client, Azure extensions. **Visual Studio**: debugging, Test Explorer, Manage User Secrets, the Functions project template. **Azure CLI**: everything repeatable. **Azure DevOps**: Repos, Pipelines, Environments with approvals, test results. |
| What would you add next? | Private networking (VNet, private endpoints for SQL, Key Vault and Service Bus). API Management or Front Door in front. Canary releases with revision traffic splitting. Infrastructure in the pipeline with `what-if`. Load testing. An AI feature: semantic product search with embeddings in Cosmos DB or Azure SQL vector columns, the AI-200 vector topics. |

### Production SQL access script (for the "least privilege" question)

Run this as the Entra admin group in the portal's **Query editor**:

```sql
-- App identity: data access only
CREATE USER [id-prodcat-live] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [id-prodcat-live];
ALTER ROLE db_datawriter ADD MEMBER [id-prodcat-live];

-- Pipeline identity: runs the EF migration bundle
CREATE USER [sc-prodcat-azure] FROM EXTERNAL PROVIDER;
ALTER ROLE db_ddladmin ADD MEMBER [sc-prodcat-azure];
ALTER ROLE db_datareader ADD MEMBER [sc-prodcat-azure];
ALTER ROLE db_datawriter ADD MEMBER [sc-prodcat-azure];
```

## Troubleshooting, ongoing cost and cleanup

### If you get stuck

| Symptom | Cause | Fix |
| --- | --- | --- |
| `MissingSubscriptionRegistration` | Resource provider not registered | Rerun the provider loop in 0.5 and wait 2 minutes |
| `dotnet ef`: "Connection string 'CatalogDb' is missing" | User secret not set, or the environment isn't Development | Redo 2.2, then `$env:ASPNETCORE_ENVIRONMENT='Development'` and retry |
| `NU1202` package not compatible with net10.0 | A newer major package version was picked | Re-add the package with `--version '10.0.*'` |
| Docker SQL container stops straight away | Password not complex enough, or Rosetta off on Mac | `docker logs productcatalog-sql`; keep the password from 2.1 |
| `az acr build` fails with `TasksOperationsNotAllowed` | ACR Tasks is disabled for some subscription types | Build locally: `az acr login -n <acr>`, then `docker build -f src/ProductCatalog.Api/Dockerfile -t <acr>.azurecr.io/productcatalog-api:initial .` and `docker push <same tag>`. In the pipeline, replace `az acr build` with `az acr login -n $(acrName)` plus `docker build` / `docker push` (Docker is installed on `ubuntu-latest`) |
| App Configuration: limit reached for the `free` SKU | You already have a Free store in this subscription | Delete the old one, or point `appConfigName` at it and skip creating it in `shared.bicep` |
| `Forbidden` / 403 from Key Vault or App Configuration in a script | New role assignment not active yet | Wait 2–5 minutes and rerun the script (it's idempotent) |
| `/health/ready` Unhealthy, logs show `Login failed for user '<token-identified principal>'` | SQL admin or `AZURE_CLIENT_ID` mismatch | Rerun `provision-env.ps1`, then `az containerapp revision restart` on the active revision |
| First request after idle times out (504) | Cold start plus SQL resuming from auto-pause | Expected. Retry after 60 seconds; the smoke test already waits up to 5 minutes |
| Revision fails with an `unauthorized` image pull | AcrPull not yet active for the identity | Wait 5 minutes, then rerun the pipeline's Deploy stage |
| "No hosted parallelism has been purchased or granted" | Pipeline is using the Microsoft-hosted agent without a free grant | Run with Use self-hosted agent ticked (5.3 option B) |
| "This pipeline needs permission to access a resource" | First use of the service connection or an environment | Click **View → Permit** |
| Self-hosted agent: `pwsh` not found | PowerShell 7 installed after the agent | Install PowerShell 7, then restart `run.cmd` |
| `az functionapp create` rejects `--runtime-version 10.0` | Old Azure CLI | `az upgrade`, then `az functionapp list-flexconsumption-runtimes --location $Location --runtime dotnet-isolated` |
| Function never logs `Processed ProductCreated` | App settings or identity missing, or empty zip | Rerun `provision-env.ps1`; check the Function app **App files** contain `ProductCatalog.Functions.dll`; run KQL query 4 |
| Recreating an environment: "vault name already in use" | Key Vault soft delete keeps the name for 7 days | `az keyvault purge --name <kv name>` |

### Keeping running costs minimal over time

- Check **Cost Management → Cost analysis**, grouped by resource, once a month. Expect ACR Basic (\~US$5) and a few cents for everything else.
- Each free-offer database shows **Free monthly vCore amount** remaining on its Overview page. Normal demo traffic uses a small fraction.
- Disconnect SQL tools when finished. An open connection stops auto-pause and burns free vCore seconds.
- Between interview cycles, cut cost further: delete `rg-prodcat-live` (`./scripts/provision-env.ps1 -Environment live` brings it back in \~10 minutes), or switch to option B in the cost section and delete ACR.

### Cleanup (when you're completely done)

This permanently deletes everything. Run it yourself when you are sure.

```powershell
az group delete --name rg-prodcat-live   --yes --no-wait
az group delete --name rg-prodcat-test   --yes --no-wait
az group delete --name rg-prodcat-shared --yes --no-wait
# Free the Key Vault names for reuse (otherwise held for 7 days)
az keyvault list-deleted --query "[?starts_with(name,'kv-prodcat')].name" -o tsv | ForEach-Object { az keyvault purge --name $_ }
```

Also delete the `sc-prodcat-azure` service connection in Azure DevOps, which removes its app registration. Then remove the self-hosted agent with `.\config.cmd remove`.

### Sources

- [Study guide for Exam AI-200: Developing AI Cloud Solutions on Azure](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200)
- [Azure SQL Database free offer](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer)
- [Billing in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/billing)
- [Azure Functions Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)
- [Microsoft Entra guest users and Azure SQL admins](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-guest-users)
