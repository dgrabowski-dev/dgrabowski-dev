# Two applications, one database: migrating without a big-bang cutover

*How to run a new .NET app beside a legacy one on the same production database, move users across one module at a time, and keep the old app working until the end.*

Code: [webforms-to-blazor-migration](https://github.com/dgrabowski-dev/webforms-to-blazor-migration) (a fictional gym CRM).

## Why not a rewrite and a switch-over weekend?

A big-bang cutover means months with no user feedback, a data migration that must be perfect on the first try, and a rollback plan nobody believes. Running both apps on one database lets each module move when it is ready, and moving back is a configuration change.

The cost is that two applications now share a schema, and the old one cannot be changed much. Most of the decisions below come from that.

## 1. New tables in their own schema

The legacy app owns `dbo`. The new app creates everything it adds in a separate schema (`app`), through EF Core migrations, with its own migrations history table:

```csharp
options.UseSqlServer(connectionString, sql => sql.MigrationsHistoryTable("__EFMigrationsHistory", "app"));
modelBuilder.HasDefaultSchema("app");
```

- EF Core never generates a migration that touches a legacy table. Legacy tables are mapped with `ExcludeFromMigrations()`.
- A DBA can see at a glance what belongs to which app.
- Permissions can be split: the legacy login does not need rights on `app`.

## 2. Read legacy tables as they are

The new app maps legacy tables without changing them, including their odd names and nullable columns. Any change to a legacy table must keep the legacy app working, so it is rare, additive only (a nullable column), and reviewed as a change to both apps.

This means some improvements wait. In the sample, a `rowversion` column for optimistic concurrency would need a legacy change, so "last write wins" is written down as a known limitation instead.

## 3. A switch per module, in the database

Which app owns each module is a row in a table the two apps both read:

| Module | Owner |
|---|---|
| Members | Modern |
| Classes | Legacy |

When a module moves, the legacy page redirects to its new equivalent, and the new app's navigation shows it. Moving back is an `UPDATE`. Because the switch lives in the shared database, both apps agree on it without a deployment.

## 4. Prove behaviour is the same

"Same behaviour" needs tests, not a demo:

- **Parity tests** run the same operation through the legacy stored procedure and the new EF Core code against a real database, and compare the rows.
- **Legacy defects are recorded**, not silently copied. Where the old behaviour is a bug (the session-state overwrite in [write-up 1](01-session-state-data-loss.md)), the new app fixes it by design, and the migration README lists it as a deliberate change.

## 5. Things that bite

- **Two caches.** If the legacy app caches reference data, a change made in the new app is not seen until the cache expires. Find every cache in the legacy app early.
- **Triggers and stored procedures** in `dbo` run for writes from both apps. Read them all before writing to a legacy table from the new code.
- **Authentication** often has to be shared or bridged before anything else can move.
- **Deleting the legacy app** is its own project: remove the switch rows, drop legacy-only tables, move the schema. Plan it, or it never happens.

## What I took from it

Incremental migration is slower to set up and much safer to run. The constraint that the old app must keep working is useful: it forces small steps, each of which can be shipped and reversed.
