# Hi, I'm Dawid

I'm a software engineer working in **C# and .NET**: ASP.NET Core, Blazor, EF Core, SQL Server and AWS. I like taking a system that works badly and making it work well: legacy migrations, data that has to be right, and services that have to keep running.

I built each repository below from scratch, with made-up or public data. Each one has a README that says what it proves, tests at more than one level, CI, and a **Known limitations** section, because I think knowing where a design stops is part of the design.

## Flagship projects

| Project | What it shows |
|---|---|
| [**webforms-to-blazor-migration**](https://github.com/dgrabowski-dev/webforms-to-blazor-migration) | A Web Forms app and its Blazor replacement running side by side on one SQL Server database: new tables in their own schema, a per-module cutover switch, parity tests against the legacy stored procedures. |
| [**multi-tenant-saas-starter**](https://github.com/dgrabowski-dev/multi-tenant-saas-starter) | Shared tables, schema per tenant or database per tenant, chosen per tenant; query filters, a SaveChanges guard and SQL Server row-level security; measured provisioning cost of each mode. |
| [**event-driven-orders-aws**](https://github.com/dgrabowski-dev/event-driven-orders-aws) | API → SQS → Lambda → DynamoDB order processing in C#: idempotency, leases with fencing tokens, fault injection with Polly, OpenTelemetry, infrastructure in C# CDK. Runs locally without an AWS account. |

## More projects

| Project | What it shows |
|---|---|
| [**api-security-showcase**](https://github.com/dgrabowski-dev/api-security-showcase) | OAuth 2.0 client credentials with OpenIddict, hardened JWT validation, scope and resource-owner policies, and a YARP gateway with rate limits, each protection backed by a test. |
| [**energy-analytics-api**](https://github.com/dgrabowski-dev/energy-analytics-api) | A reporting API over a synthetic portfolio of sites and a public dataset, with measured SQL Server performance work: naive vs set-based vs columnstore vs cache. |
| [**distributed-rate-limiter**](https://github.com/dgrabowski-dev/distributed-rate-limiter) | A Redis-backed rate limiter for ASP.NET Core: GCRA in one atomic Lua script, one shared limit across instances, a fallback when Redis is down, a k6 load test in CI. |

## NuGet packages

Three packages on nuget.org, each covering a different layer of a .NET service: getting outside data in safely, catching query mistakes at compile time, and keeping a background service healthy once it runs.

| Package | Layer | What it shows |
|---|---|---|
| [**PriceListImporter**](https://github.com/dgrabowski-dev/price-list-importer) | Defensive data ingestion | Imports messy supplier price lists from CSV and Excel: column detection, price parsing, streaming for large files, size limits and zip-bomb protection for uploads. Public API tracked and validated between releases. |
| [**EfCoreQueryAnalyzers**](https://github.com/dgrabowski-dev/ef-core-query-analyzers) | Compile-time static analysis | Roslyn analyzers with code fixes for EF Core mistakes: queries in loops, filtering after `ToList()`, synchronous queries in async code. |
| [**WorkerServiceTemplate.ProductionReady**](https://github.com/dgrabowski-dev/worker-service-template) | Runtime operational readiness | A `dotnet new` template for background workers: graceful drain on shutdown, a liveness check that catches hung loops, retries, timeouts and dead-lettering, Serilog and OpenTelemetry. |

## Writing

- [The save that edited the wrong record: session state in Web Forms](writing/01-session-state-data-loss.md)
- [Two applications, one database: migrating without a big-bang cutover](writing/02-two-apps-one-database.md)
- [Getting secrets out of a legacy .NET Framework app](writing/03-secrets-out-of-a-legacy-app.md)

## Toolbox

**C#**, .NET 10, ASP.NET Core, Blazor, EF Core, Web Forms · **SQL Server**, T-SQL, DynamoDB · **AWS** (Lambda, SQS, DynamoDB, CDK), Docker, GitHub Actions · xUnit, Testcontainers, WebApplicationFactory · OpenTelemetry, Serilog

📫 [LinkedIn](https://www.linkedin.com/in/dgrabowskiuk)
