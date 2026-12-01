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

Naming: class `{Area}Log`, `internal static partial`, one file `{Area}Log.cs` next to the area's code. Method names are verbs in past tense or state: `BatchStarted`, `ItemSkipped`, `DependencyRetrying`, `BatchFailed`.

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

```csharp
[LoggerMessage(EventId = 3090, Level = LogLevel.Error, Message = "Settlement batch {BatchId} failed")]
public static partial void BatchFailed(ILogger logger, Exception exception, Guid batchId);
```

- Exception is the parameter → sinks get type, message, stack, inner chain as structured fields.
- Log once, where the failure is decided (global handler or the catch that compensates). No log-and-rethrow.
- Exception messages you author must not contain sensitive data (they travel with the log).

## Dynamic level

Omit `Level` and take a `LogLevel` parameter when the same event's severity depends on runtime state (e.g. retry `Attempt < Max` → Warning, final → Error). Prefer two distinct events when the meaning differs.

## Analyzers to keep on (warnings as errors per `dotnet-conventions` zero-warnings)

| Id | Meaning |
|---|---|
| CA1848 | Use `LoggerMessage` delegates instead of `LoggerExtensions` calls |
| CA2254 | Template must be a static expression |
| CA1727 | Use PascalCase for named placeholders |
| CA2017 | Parameter count mismatch with template |
| SYSLIB1006 | Duplicate EventId in the same class |
| SYSLIB1015 | Parameter not referenced by the template |
| SYSLIB1013 | Exception placeholder redundant |

Set `dotnet_diagnostic.CA1848.severity = warning` (and CA2254, CA1727) in `.editorconfig` if not already raised.
