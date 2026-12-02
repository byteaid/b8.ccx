# Log Levels and Configuration

## Goal: the log tells the story

Every event states clearly **what happened, on which entity** (ids), with the **correlation ids** of its unit of work (scope), and — at start/end — **counts and duration**. At the default level (`Information`) an operator must be able to reconstruct the history of any unit of work (started → outcome) and the **cause** of any failure (the Error event carries the exception, logged once at the top layer). If answering "what happened to batch X?" needs `Debug` enabled or the source code, the Information events are insufficient.

## Decision guide

Ask in order; first "yes" wins.

1. Is the service unable to keep doing its job, or is data integrity at risk (cannot reach a mandatory dependency at startup, corrupted state, host stopping)? → **Critical**
2. Did a unit of work (request, message, batch, job run, file) fail and will not complete? → **Error** via `LogError(eventId, exception, …)` at the top layer (user-input validation rejections are never Error)
3. Did something go wrong but was handled — retry, fallback, degraded mode, skipped invalid record, timeout recovered, quota near limit, config default applied? → **Warning**
4. Is it the start or end of a unit of work, a lifecycle event (started, stopping), or a once-per-run summary? → **Information**
5. Is it per-item progress, a branch decision, cache hit/miss, external-call timing per item? → **Debug**
6. Is it step-by-step internals useful only while debugging one case? → **Trace**

| Level | Volume budget (prod) | Examples |
|---|---|---|
| Critical | ~0 | `Database {Database} unreachable at startup; host stopping` |
| Error | per failed unit | `Payment batch {BatchId} failed` (+ exception) |
| Warning | low, actionable | `Retry {Attempt}/{MaxAttempts} for {Dependency} in {DelayMs} ms`; `Record {RecordNumber} skipped: {Reason}` (reason is an enum/code, not raw input) |
| Information | O(units of work), never O(items) | `Batch {BatchId} started with {ItemCount} items`; `Batch {BatchId} completed: {Succeeded} ok, {Failed} failed in {ElapsedMs} ms` |
| Debug | O(items), off in prod | `Item {ItemId} applied in {ElapsedMs} ms` |
| Trace | unbounded, local only | `Field {FieldName} parsed at offset {Offset}` |

Rules:

- **Loops:** one Information at start + one summary at end (counts, durations, failures). Per-element lines are Debug/Trace. Failures per element: count them; log Warning per element only when the count is small and each one is actionable, otherwise one Warning with the count + Debug per element.
- **Validation of user input** that is rejected normally (400 / validation error code) is never Error and not Warning; it is Debug (or nothing). Repeated bad input from a dependency is Warning.
- **Expected cancellation** (`OperationCanceledException` from host shutdown/client abort) is Debug/Information, not Error.
- **No Error without an `Exception` or an error code property.** No Information that says "error".
- **Health/heartbeat** logs are not used; health is a probe/metric.

## Configuration

Levels are set in configuration, never hard-coded (`SetMinimumLevel` only as a last-resort default in libraries' samples). Category = `ILogger<T>` full type name; prefix matching applies (`Company.Product.Settlement` covers its sub-namespaces). Most specific category wins; provider-specific sections (`Logging:Console:LogLevel`) override the generic one for that provider.

`appsettings.json` (production baseline):

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning",
      "System.Net.Http.HttpClient": "Warning",
      "Azure.Core": "Warning",
      "Azure.Identity": "Warning"
    },
    "Console": {
      "FormatterName": "json",
      "FormatterOptions": { "IncludeScopes": true, "UseUtcTimestamp": true }
    },
    "OpenTelemetry": {
      "IncludeScopes": true,
      "IncludeFormattedMessage": true
    }
  }
}
```

`appsettings.Development.json` (local only):

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.AspNetCore": "Information",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    },
    "Console": { "FormatterName": "simple", "FormatterOptions": { "IncludeScopes": true, "SingleLine": true } }
  }
}
```

Environment rules:

| Environment | `Default` | Notes |
|---|---|---|
| Development | `Debug` | EF SQL text (`Database.Command=Information`) allowed locally only. |
| Test / QA / Staging | `Information` | Raise a single category to `Debug` temporarily for an investigation, via env var, then revert. |
| Production | `Information` | `Microsoft.EntityFrameworkCore.Database.Command=Warning` always (SQL text + parameters may hold sensitive data and is high volume). Never `Debug`/`Trace` as a standing setting. |

- Per-environment override without redeploy: env vars `Logging__LogLevel__Company.Product.Settlement=Debug` (double underscore). Container Apps / App Service app settings use the same keys.
- Never enable `EnableSensitiveDataLogging()` (EF Core) outside local development.
- The OTel/Application Insights pipeline applies its own filter: categories filtered out by `Logging:LogLevel` never reach it; sampling and ingestion caps are host concerns (`azure-application-insights`).
- Library code never reads or sets levels; it only emits.
