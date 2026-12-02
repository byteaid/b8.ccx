# `[LoggerMessage]` Patterns

Source: https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/high-performance-logging and https://learn.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator (.NET 6+; primary-ctor logger .NET 9+).

## Why

Versus `logger.LogInformation(template, args)`: no boxing of value types, template parsed once at compile time (not per call), no `params object?[]` allocation, `IsEnabled` short-circuit generated for you, compile-time validation of template ↔ parameters and duplicate EventIds. `LoggerMessage.Define` is legacy (max 6 args, no dynamic level) — only for .NET Framework / Core 3.1; migrate it when touched.

## Forms

| Form | When | Shape |
|---|---|---|
| Static per area (default) | Shared by several types of an area; libraries | `internal static partial class XxxLog { [LoggerMessage(...)] public static partial void M(ILogger logger, ...); }` |
| Static extension | Fluent call sites (`logger.M(...)`) | first param `this ILogger logger` |
| Instance | Messages used by exactly one type that already holds `ILogger` | `public sealed partial class Svc(ILogger<Svc> logger) { [LoggerMessage(...)] private partial void M(...); }` — logger from a field, or primary-ctor param (.NET 9+); field wins if both exist |

Naming: class `{Area}Log`, `internal static partial`, one file `{Area}Log.cs` next to the area's code. Method names are verbs in past tense or state: `BatchStarted`, `ItemSkipped`, `DependencyRetrying`, `BatchCompleted`.

## Constraints (generator-enforced)

- `partial`, returns `void`; method and parameter names must not start with `_`.
- No `params` / `scoped` / `out` parameters, no `ref struct` parameter types, no `allows ref struct` generic constraint.
- Static methods must take `ILogger`.
- First `ILogger`, first `LogLevel`, first `Exception` parameters are special; later ones are ordinary template values.
- Template ↔ parameter matching is **case-insensitive** and order-independent: parameter `orderId` fills `{OrderId}`.
- Parameter without a placeholder → `SYSLIB1015` (kept in state only). Do not rely on this — every value worth logging appears in the template.
- Do not put `{Exception}`/`{Ex}` in the template for the exception parameter — it is implicit.

## EventId policy

- Every message has an explicit, **unique and stable** `EventId` (+ the method name becomes `EventName` automatically; set `EventName` only to keep a name stable across a rename).
- Allocate a **range of 100 per area**; record it in a header comment on the `XxxLog` class and in one registry file per solution (`docs/` or `src/.../Logging/EventIds.md`, or a `LogEventIds` constants class if the team prefers code).
- Inside a range: `x00–x49` normal flow (Information/Debug/Trace), `x50–x79` Warning, `x80–x99` Error/Critical. Example registry:

| Range | Area |
|---|---|
| 1000–1099 | Host / startup / configuration |
| 2000–2099 | Ingestion |
| 3000–3099 | Settlement |
| 4000–4099 | External dependency X adapter |
| 9000–9099 | Unhandled / global handler |

- Never renumber a published EventId (alerts and queries key on it). Retired ids are not reused.

## Templates

- Constant string literal; English; sentence without trailing period; PascalCase placeholders describing the value, units in the name (`{ElapsedMs}`, `{SizeBytes}`).
- Same concept = same placeholder name everywhere (`{BatchId}` is never `{LoteId}`/`{Batch}` elsewhere) — backends aggregate by property name.
- Format specifiers allowed: `{Amount:F2}`, `{When:O}`. Escape literal braces with `{{ }}`.
- Pass **primitives / ids**, not objects. A complex object is formatted with `ToString()` and may leak data; `[LogProperties]` only on dedicated log-shaped records with classified members ([sensitive-data.md](sensitive-data.md)).
- Forbidden: `$"..."`, `+`, `string.Format`, `string.Concat`, `.ToString()` building the message (CA2254); non-English text.

## `IsEnabled` and `SkipEnabledCheck`

Generated code already calls `logger.IsEnabled(level)` before formatting. Guard explicitly only when **computing an argument** is expensive (serialization of a summary, LINQ aggregation, hashing):

```csharp
[LoggerMessage(EventId = 2010, Level = LogLevel.Debug, SkipEnabledCheck = true,
    Message = "Ingestion chunk {ChunkIndex} summary {Summary}")]
public static partial void ChunkSummary(ILogger logger, int chunkIndex, string summary);

if (logger.IsEnabled(LogLevel.Debug))
{
    IngestionLog.ChunkSummary(logger, i, BuildSummary(chunk));   // BuildSummary is costly
}
```

`SkipEnabledCheck = true` removes the generated duplicate check — use it **only** when every call site is guarded; otherwise leave the default (`false`).

## Scopes

- Use `BeginScope` for ambient correlation that applies to every event inside a unit of work: batch id, file id, message id, tenant-neutral operation id. Constant template, PascalCase:

```csharp
using IDisposable? scope = logger.BeginScope("BatchId:{BatchId} FileId:{FileId}", batchId, fileId);
```

- Hot paths: prefer a cached `LoggerMessage.DefineScope<T>` delegate or a `Dictionary<string, object>` / `KeyValuePair` list state — avoid re-parsing templates per item. One scope per unit of work, not per item.
- Enable `IncludeScopes` on the console formatter and OTel logger options, otherwise scopes are dropped.
- Do not duplicate `TraceId`/`SpanId` manually — the logging infrastructure adds them from `Activity.Current`.

## Exceptions

Exceptions are the one case logged through the `ILogger` extension overloads whose **first argument (after `EventId`) is the `Exception`** — not through `[LoggerMessage]`:

```csharp
// Minimal
logger.LogError(exception, "Settlement batch {BatchId} failed", batchId);

// Recommended: explicit EventId — LogError(EventId, Exception, string, params object[])
internal static partial class SettlementLog   // range 3000–3099; x80–x99 = Error/Critical
{
    public static readonly EventId BatchFailed = new(3090, nameof(BatchFailed));
    public static readonly EventId LedgerCorrupted = new(3099, nameof(LedgerCorrupted));
}

#pragma warning disable CA1848 // Exception path: LogError overload, Exception first (team rule)
logger.LogError(SettlementLog.BatchFailed, exception, "Settlement batch {BatchId} failed", batchId);
#pragma warning restore CA1848
```

- `Exception` first → sinks record type, message, stack and inner chain as the log's exception (structured fields, not text).
- Template: constant, English, PascalCase placeholders, describes the failed unit of work and its ids. Never `$"..."`, never `ex.Message` / `ex.ToString()` / `{Exception}` in the template or as an argument; never `LogError("...")` without the exception.
- `LogCritical` with the same shape when the process cannot continue or data integrity is at risk.
- Exception `EventId`s come from the area range (`x80–x99`) and are declared once as `static readonly EventId` next to the area's `[LoggerMessage]` methods.
- Log **once**, in the top layer (global exception handler / middleware, message or job loop) — see § Catch blocks. No log-and-rethrow.
- Exception messages you author must not contain sensitive data (they travel with the log).

**CA1848 on these calls.** Exception paths are rare; the `params object[]` allocation and boxing are accepted. Preferred: narrow suppression at the call site (`#pragma warning disable/restore CA1848` around the single call, or `[SuppressMessage("Performance", "CA1848", Justification = "Exception path: LogError overload, Exception first")]` on the handler method) — the analyzer keeps guarding every other call. Allowed if the team prefers: project-level `<NoWarn>$(NoWarn);CA1848</NoWarn>` scoped to CA1848 only — then rule 2 is enforced by review (grep pattern 4) instead of the compiler. Never broaden the suppression to CA2254 / CA1727 / CA2017.

## Catch blocks

A `catch` in an inner layer exists only to **do something**; logging is not something. Allowed reasons (state it in a one-line comment on the catch):

| Reason | Shape |
|---|---|
| Compensate / rollback | undo the partial work, then `throw;` |
| Retry | bounded retry with Warning per attempt; final failure rethrows |
| Translate | `throw new DomainException(ErrorCode.X, ..., exception);` — original kept as inner |
| Release | release a lease/lock, abandon/dead-letter a message, then `throw;` |
| Clean up | dispose/delete temporary resources (prefer `using` / `finally`) |

Everything else has no catch: the exception reaches the top layer, which logs it once (§ Exceptions) and maps it to the response / message outcome.

Forbidden: empty `catch { }`; catch that only logs then rethrows; catch that swallows and returns `false` / `0` / `null` / empty list / `new Response { Success = false }` hiding the cause; `throw ex;` (resets the stack — use `throw;` or wrap with inner); `catch (Exception)` that reports success. Expected cancellation (`OperationCanceledException` on shutdown) follows [levels-and-configuration.md](levels-and-configuration.md).

```csharp
// BEFORE — masks the error
public async Task<bool> SaveAsync(Order order, CancellationToken ct)
{
    try
    {
        await _repository.SaveAsync(order, ct);
        return true;
    }
    catch (Exception ex)
    {
        _logger.LogError("Error saving order: " + ex.Message);   // text only, no stack, no exception
        return false;                                            // caller cannot tell why
    }
}

// AFTER — inner layer: no catch; the top layer logs it once
public Task SaveAsync(Order order, CancellationToken ct) => _repository.SaveAsync(order, ct);

// AFTER — a catch that does real work: translate, keep the original as inner
catch (DbUpdateConcurrencyException exception)   // Translate: concurrency conflict → domain error code
{
    throw new DomainException(ErrorCode.OrderConcurrencyConflict, "Order was modified concurrently", exception);
}

// Top layer (worker loop / exception handler middleware)
catch (Exception exception) when (exception is not OperationCanceledException)
{
#pragma warning disable CA1848 // Exception path: LogError overload, Exception first (team rule)
    logger.LogError(OrderLog.SaveFailed, exception, "Order {OrderId} save failed", orderId);
#pragma warning restore CA1848
}
```

## Dynamic level

Omit `Level` and take a `LogLevel` parameter when the same event's severity depends on runtime state (e.g. retry `Attempt < Max` → Warning, final → Error). Prefer two distinct events when the meaning differs.

## Analyzers to keep on (warnings as errors per `dotnet-conventions` zero-warnings)

| Id | Meaning |
|---|---|
| CA1848 | Use `LoggerMessage` delegates instead of `LoggerExtensions` calls (suppressed only on exception `LogError`/`LogCritical` calls — § Exceptions) |
| CA2254 | Template must be a static expression |
| CA1727 | Use PascalCase for named placeholders |
| CA2017 | Parameter count mismatch with template |
| SYSLIB1006 | Duplicate EventId in the same class |
| SYSLIB1015 | Parameter not referenced by the template |
| SYSLIB1013 | Exception placeholder redundant |

Set `dotnet_diagnostic.CA1848.severity = warning` (and CA2254, CA1727) in `.editorconfig` if not already raised.
