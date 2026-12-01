---
name: dotnet-logging
description: Team logging policy for .NET 8+/10 — high-performance, structured, safe. Only `ILogger<T>` → console/OpenTelemetry (no app-written log tables or files); `[LoggerMessage]` source generator with per-area EventId ranges, PascalCase templates, no interpolation, scopes, `Exception` parameter; level guide + per-environment `Logging:LogLevel`; sensitive-data catalog with traceable masking (PAN 6+4, HMAC ids) via `Microsoft.Extensions.Compliance.Redaction` or helpers; legacy migration; review checklist.
when_to_use: |
  - Keywords: ILogger, LoggerMessage, EventId, SkipEnabledCheck, IsEnabled, BeginScope, log level, Logging:LogLevel, LogInformation, CA1848, CA2254, log table, file logger, File.AppendAllText, Serilog/NLog file sink, redaction, EnableRedaction, HmacRedactor, DataClassification, LogProperties, PII, PAN masking.
  - Tasks: add logging to new code; convert `LogX(...)`/`$"..."` calls to `[LoggerMessage]`; assign EventIds; pick a level; tune levels per category/environment; replace app-written log tables/files or a custom log service with `ILogger`; mask card numbers/identifiers; wire redaction; review a PR for logging violations.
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
2. **`[LoggerMessage]` source generator is the only call shape in new code.** No `logger.LogInformation(...)`/`LogError(...)` extension calls, no `LoggerMessage.Define` (legacy, ≤ 6 args). Static `internal static partial class XxxLog` per area, or instance `partial` methods on the type that owns `ILogger`.
3. **Stable, unique `EventId` per message**, allocated from a per-area range (registry in [loggermessage-patterns.md](loggermessage-patterns.md)). Never reuse, never renumber, never `0` for new messages.
4. **Constant structured templates** with PascalCase placeholders (`{OrderId}`, `{ElapsedMs}`). Never `$"..."`, `+`, `string.Format`, or `ToString()` in a template or argument built for the message (CA2254).
5. **Exceptions are the `Exception` parameter**, never `{Message}`/`ex.Message`/`ex.ToString()` in the template. One log per failure, at the boundary that decides (see `dotnet-conventions` § try-catch-must-do-work).
6. **Level by meaning** (table below). Per-item detail in loops is `Debug`/`Trace`, never `Information`.
7. **Expensive arguments are guarded**: `if (logger.IsEnabled(level))` around the computation + `SkipEnabledCheck = true` on that message.
8. **Correlation via scopes, not via repeated parameters**: `BeginScope` with a constant template for batch/operation/message ids; W3C `TraceId`/`SpanId` come free from `Activity`.
9. **No sensitive data** in templates, properties, scopes, or exception messages you author. Catalog + masking in [sensitive-data.md](sensitive-data.md). Never log whole DTOs / entities / JSON payloads / request or response bodies.
10. **Configuration decides verbosity**, never code: `Logging:LogLevel` per category and per environment; production `Default=Information`, framework noise `Warning`.

## Level guide (summary)

| Level | Use for | Example |
|---|---|---|
| `Trace` | Step-by-step internals, per-element values (non-sensitive), only for local diagnosis | Parsed field N of record M |
| `Debug` | Per-item progress inside loops, branch decisions, cache hit/miss | Item {ItemId} processed in {ElapsedMs} ms |
| `Information` | Start/end of a unit of work (request handled, batch, job run, message consumed), lifecycle | Batch {BatchId} completed: {Processed} ok, {Failed} failed in {ElapsedMs} ms |
| `Warning` | Retries, degradation, fallback used, unexpected-but-handled input, approaching limits | Retry {Attempt}/{MaxAttempts} calling {Dependency} after {DelayMs} ms |
| `Error` | A unit of work failed (with `Exception`); the process keeps serving | Batch {BatchId} failed |
| `Critical` | Loss of service / data-integrity risk / process cannot continue | Cannot reach {Dependency}; service stopping |

Full guide + `appsettings` per environment → [levels-and-configuration.md](levels-and-configuration.md).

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

    [LoggerMessage(EventId = 3090, Level = LogLevel.Error,
        Message = "Settlement batch {BatchId} failed")]
    public static partial void BatchFailed(ILogger logger, Exception exception, Guid batchId);
}

using (logger.BeginScope("BatchId:{BatchId}", batchId))
{
    SettlementLog.BatchStarted(logger, batchId, items.Count);
    // ...
}
```

## Sub-index

| Topic | File | Load when |
|---|---|---|
| Allowed outputs, host wiring boundary, migrating DB/file loggers and custom log services to `ILogger` | [sinks-and-migration.md](sinks-and-migration.md) | Touching code that writes logs to a table/file, a custom `ILogService`/`LogHelper`, Serilog/NLog sinks, or `Program.cs` logging setup. |
| `[LoggerMessage]` forms, constraints, EventId range registry, templates, `SkipEnabledCheck`, `IsEnabled`, scopes, exceptions, dynamic level, analyzers | [loggermessage-patterns.md](loggermessage-patterns.md) | Writing or converting any log call. |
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
