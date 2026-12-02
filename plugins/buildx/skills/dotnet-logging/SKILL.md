---
name: dotnet-logging
description: Team logging policy for .NET 8+/10 — high-performance, structured, safe. Only `ILogger<T>` → console/OpenTelemetry (no app-written log tables or files); `[LoggerMessage]` source generator with per-area EventId ranges, PascalCase templates, no interpolation, scopes; exceptions via `LogError`/`LogCritical(eventId, exception, …)` logged once at the top layer; catch blocks only with real logic (never masking errors); level guide + per-environment `Logging:LogLevel`; sensitive-data catalog with traceable masking (PAN 6+4, HMAC ids) via `Microsoft.Extensions.Compliance.Redaction` or helpers; legacy migration; review checklist.
when_to_use: |
  - Keywords: ILogger, LoggerMessage, EventId, SkipEnabledCheck, IsEnabled, BeginScope, log level, Logging:LogLevel, LogInformation, LogError, LogCritical, CA1848, CA2254, try/catch, catch block, throw ex, log table, file logger, File.AppendAllText, Serilog/NLog file sink, redaction, EnableRedaction, HmacRedactor, DataClassification, LogProperties, PII, PAN masking.
  - Tasks: add logging to new code; convert `LogX(...)`/`$"..."` calls to `[LoggerMessage]`; assign EventIds; pick a level; tune levels per category/environment; replace app-written log tables/files or a custom log service with `ILogger`; mask card numbers/identifiers; wire redaction; review a PR for logging violations or catch blocks that mask errors.
  - NOT for: OTel/App Insights exporter wiring (`dotnet-diagnostics`), provider basics (`dotnet-extensions`).
allowed-tools: Bash, Edit, Glob, Grep, PowerShell, Read, Write
user-invocable: false
paths: ["**/*.cs", "**/*.csproj", "**/appsettings*.json", "**/Program.cs"]
---

# .NET Logging Policy — High-Performance, Structured, Safe

Normative policy + recipes. Applies to every .NET 8+ app/library the team writes or touches. Runtime wiring of exporters lives in `dotnet-diagnostics`; this skill decides **what** is logged, **how** it is called, and **where it may go**.

## Mental model

- Code emits **events** through `ILogger<T>`; the **host** routes them (console, OTel → Application Insights / OTLP collector). The app never owns storage of its logs.
- An event = `EventId` + level + constant template + typed properties + optional `Exception` + ambient scopes. Backends query properties, not formatted text.
- Cost is paid on the hot path: the source generator removes boxing, template parsing, and `object[]` allocation, and short-circuits disabled levels.
- A log line is **telemetry, not a data store**: it is sampled, retained for days, readable by operators — it never carries secrets or raw personal data.

## Non-negotiable rules

1. **No app-written log storage.** Zero log tables (no `INSERT` into `Log*`/`Bitacora*`/`Audit*`-as-log tables, no `DbSet<LogEntry>`), zero log files (`File.AppendAllText`, `StreamWriter`, `File.WriteAllText` for diagnostics, Serilog/NLog/log4net file sinks/targets). Output is `ILogger<T>` → console + OpenTelemetry only. Business audit trails that are a functional requirement are domain data, not logging — they need a documented requirement, not a logger.
2. **`[LoggerMessage]` source generator is the only call shape for every non-exception log in new code.** No `logger.LogInformation(...)`/`LogWarning(...)`/`LogDebug(...)` extension calls, no `LoggerMessage.Define` (legacy, ≤ 6 args). Static `internal static partial class XxxLog` per area, or instance `partial` methods on the type that owns `ILogger`. **Sole exception:** logging an `Exception` uses the `LogError`/`LogCritical` overload of rule 5.
3. **Stable, unique `EventId` per message**, allocated from a per-area range (registry in [loggermessage-patterns.md](loggermessage-patterns.md)). Never reuse, never renumber, never `0` for new messages.
4. **Constant structured templates** with PascalCase placeholders (`{OrderId}`, `{ElapsedMs}`). Never `$"..."`, `+`, `string.Format`, or `ToString()` in a template or argument built for the message (CA2254).
5. **Exceptions are logged with `ILogger.LogError` / `LogCritical`, the `Exception` as first argument** (after the optional `EventId`): `logger.LogError(exception, "Settlement batch {BatchId} failed", batchId)` — type, message, stack and inner chain travel as the log's exception. Explicit `EventId` recommended via `LogError(EventId, Exception, string, params object[])`. Constant template, PascalCase placeholders, no interpolation; never `ex.Message`/`ex.ToString()` in the template or as an argument. Logged **once**, at the top layer (rule 11). CA1848 on these calls: narrow suppression at the call site with a justification (exception paths are rare; the allocation is accepted) — [loggermessage-patterns.md](loggermessage-patterns.md) § Exceptions.
6. **Level by meaning** (table below). Per-item detail in loops is `Debug`/`Trace`, never `Information`.
7. **Expensive arguments are guarded**: `if (logger.IsEnabled(level))` around the computation + `SkipEnabledCheck = true` on that message.
8. **Correlation via scopes, not via repeated parameters**: `BeginScope` with a constant template for batch/operation/message ids; W3C `TraceId`/`SpanId` come free from `Activity`.
9. **No sensitive data** in templates, properties, scopes, or exception messages you author. Catalog + masking in [sensitive-data.md](sensitive-data.md). Never log whole DTOs / entities / JSON payloads / request or response bodies.
10. **Configuration decides verbosity**, never code: `Logging:LogLevel` per category and per environment; production `Default=Information`, framework noise `Warning`.
11. **A `catch` never masks an error.** In inner layers a `catch` exists **only** if it runs real logic — compensate/rollback, retry, translate to a domain/business exception or error code (original kept as `InnerException`), release a lease/lock or abandon a message, clean up resources — stated in a short comment on the catch. Otherwise there is no catch: the exception bubbles to the top layer (global exception handler / middleware in APIs, the message or job loop in workers), the **only** place that logs it, once, per rule 5. Forbidden: empty catch; catch that only logs and rethrows; catch that swallows and returns a failure-ish value (`false`, `0`, `null`, empty list, a response object with `Success = false`) hiding the cause; `throw ex;` (use `throw;` or wrap with inner); `catch (Exception)` that turns an error into success. Expected cancellation: see [levels-and-configuration.md](levels-and-configuration.md). Before/after in [loggermessage-patterns.md](loggermessage-patterns.md) § Catch blocks; same principle as `dotnet-conventions` § try-catch-must-do-work.

## Level guide (summary)

| Level | Use for | Example |
|---|---|---|
| `Trace` | Step-by-step internals, per-element values (non-sensitive), only for local diagnosis | Parsed field N of record M |
| `Debug` | Per-item progress inside loops, branch decisions, cache hit/miss | Item {ItemId} processed in {ElapsedMs} ms |
| `Information` | Start/end of a unit of work (request handled, batch, job run, message consumed), lifecycle | Batch {BatchId} completed: {Processed} ok, {Failed} failed in {ElapsedMs} ms |
| `Warning` | Retries, degradation, fallback used, unexpected-but-handled input, approaching limits | Retry {Attempt}/{MaxAttempts} calling {Dependency} after {DelayMs} ms |
| `Error` | A unit of work failed (`LogError(eventId, exception, …)`); the process keeps serving. Rejected user input is not Error | Batch {BatchId} failed |
| `Critical` | Loss of service / data-integrity risk / process cannot continue | Cannot reach {Dependency}; service stopping |

At `Information` an operator reconstructs every unit of work and the cause of any failure: what happened, on which entity, correlation ids, counts, duration. Full guide + `appsettings` per environment → [levels-and-configuration.md](levels-and-configuration.md).

## Canonical shape (copy this)

```csharp
internal static partial class SettlementLog   // area: Settlement, EventId range 3000–3099
{
    [LoggerMessage(EventId = 3000, Level = LogLevel.Information,
        Message = "Settlement batch {BatchId} started with {ItemCount} items")]
    public static partial void BatchStarted(ILogger logger, Guid batchId, int itemCount);

    [LoggerMessage(EventId = 3001, Level = LogLevel.Debug,
        Message = "Settlement item {ItemId} applied in {ElapsedMs} ms")]
    public static partial void ItemApplied(ILogger logger, long itemId, double elapsedMs);

    // Exception events: EventId only; logged through the LogError overload (rule 5).
    public static readonly EventId BatchFailed = new(3090, nameof(BatchFailed));
}

// Top layer (job loop / global handler). Inner layers have no catch (rule 11).
using (logger.BeginScope("BatchId:{BatchId}", batchId))
{
    try
    {
        SettlementLog.BatchStarted(logger, batchId, items.Count);
        await settlement.ApplyAsync(batchId, items, ct);
    }
    catch (Exception exception) when (exception is not OperationCanceledException)
    {
#pragma warning disable CA1848 // Exception path: LogError overload, Exception first (rule 5)
        logger.LogError(SettlementLog.BatchFailed, exception, "Settlement batch {BatchId} failed", batchId);
#pragma warning restore CA1848
    }
}
```

## Sub-index

| Topic | File | Load when |
|---|---|---|
| Allowed outputs, host wiring boundary, migrating DB/file loggers and custom log services to `ILogger` | [sinks-and-migration.md](sinks-and-migration.md) | Touching code that writes logs to a table/file, a custom `ILogService`/`LogHelper`, Serilog/NLog sinks, or `Program.cs` logging setup. |
| `[LoggerMessage]` forms, constraints, EventId range registry, templates, `SkipEnabledCheck`, `IsEnabled`, scopes, exception overload + CA1848, catch blocks (before/after), dynamic level, analyzers | [loggermessage-patterns.md](loggermessage-patterns.md) | Writing or converting any log call. |
| Level decision guide, loop rules, `Logging:LogLevel` per category and per environment | [levels-and-configuration.md](levels-and-configuration.md) | Choosing a level; editing `appsettings*.json` logging sections. |
| Sensitive-data catalog, masking helpers (PAN 6+4 / last 4, HMAC ids), `Microsoft.Extensions.Compliance.Redaction` + `Microsoft.Extensions.Telemetry` (taxonomy, attributes, `EnableRedaction`, `HmacRedactor`, `ErasingRedactor`, `[LogProperties]`), TFM/version matrix | [sensitive-data.md](sensitive-data.md) | Any log that touches customer, payment, identity, credential, or payload data. |
| Review checklist + ripgrep patterns for forbidden logging | [review-checklist.md](review-checklist.md) | Reviewing a PR or auditing a codebase (dotnet-developer self-check, dotnet-reviewer pass). |

## Cross-references

- Public docs (High-performance logging): https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/high-performance-logging
- Public docs (`[LoggerMessage]` source generator): https://learn.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator
- Public docs (Logging overview, filtering, scopes): https://learn.microsoft.com/en-us/dotnet/core/extensions/logging
- Public docs (Data redaction): https://learn.microsoft.com/en-us/dotnet/core/extensions/data-redaction
- Public docs (Data classification): https://learn.microsoft.com/en-us/dotnet/core/extensions/data-classification
- Related skill: `dotnet-diagnostics` — OTel logs/traces/metrics wiring, OTLP env vars, `Activity` correlation.
- Related skill: `dotnet-extensions` — `ILogger` provider catalogue, generic host.
- Related skill: `dotnet-conventions` — `try-catch-must-do-work`, `exceptions-logged-not-leaked`, `no-hardcoded-secrets`, `english-only` (log messages are English).
- Related skill: `azure-application-insights` (plugin `azdx`) — Azure Monitor distro, sampling, cost.
