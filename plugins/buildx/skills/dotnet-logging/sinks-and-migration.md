# Allowed Outputs and Legacy Migration

## Allowed outputs

| Output | Status | Owner |
|---|---|---|
| `ILogger<T>` → Console provider (`SimpleConsole` local, `JsonConsole` in containers) | Allowed | App `Program.cs` / ServiceDefaults |
| `ILogger<T>` → OpenTelemetry logs (`builder.Logging.AddOpenTelemetry(...)`) → OTLP exporter or Azure Monitor distro | Allowed | Host decides exporter (env `OTEL_EXPORTER_OTLP_ENDPOINT`, `APPLICATIONINSIGHTS_CONNECTION_STRING`) — see `dotnet-diagnostics`, `azure-application-insights` |
| Debug / EventSource providers (default host) | Allowed (dev diagnostics) | Framework |
| App-written DB table for logs (`INSERT INTO Log...`, `DbSet<LogEntry>`, stored proc `sp_InsertLog`) | **Forbidden** | — |
| App-written log file (`File.AppendAllText`, `StreamWriter`, `File.WriteAllText(".log")`, rolling-file sinks: Serilog `WriteTo.File`, NLog `FileTarget`, log4net `RollingFileAppender`) | **Forbidden** | — |
| `Console.WriteLine` / `Debug.WriteLine` / `Trace.WriteLine` as logging | **Forbidden** (no level, no structure, no category). Allowed only for CLI **program output** (stdout as data). | — |
| Email / chat / webhook "alert" sent from a catch block | **Forbidden** — alerting is a backend rule on logs/metrics | Ops (alert rules) |

Rationale: storage, retention, sampling, access control, and alerting belong to the platform. App-written logs bypass all four, grow unbounded, leak sensitive data to places without access control, and add latency + failure modes (a DB outage now also breaks logging).

Local developer file capture of test runs is the job of the test harness (`dotnet-testing` / `dotnet-aspire` § file logging) — not of the production app.

## Host wiring boundary

```csharp
// Program.cs — app owns only this:
builder.Logging.ClearProviders();
builder.Logging.AddConsole();                 // or AddJsonConsole() in containers
builder.Logging.AddOpenTelemetry(o =>
{
    o.IncludeScopes = true;                   // scopes → attributes
    o.IncludeFormattedMessage = true;
});
// Exporter (OTLP / Azure Monitor) is added by ServiceDefaults / the host, gated on env config.
```

- Aspire projects: ServiceDefaults already wires OTel logging — do not add a second pipeline.
- Libraries: depend only on `Microsoft.Extensions.Logging.Abstractions`; take `ILogger<T>` via constructor; never configure providers.
- No third-party logging framework is introduced for new code (first-party only, `dotnet-conventions`). Existing Serilog/NLog in a legacy app may remain as an `ILogger` provider **only** with console/OTel sinks; file and DB sinks are removed.

## Migration recipe — app writes logs to a table or file

1. **Inventory.** Grep with the patterns in [review-checklist.md](review-checklist.md) § Grep patterns. List every write site, the custom service behind it (`ILogService`, `LogHelper`, `BitacoraService`, `ErrorLogger`, `FileLogger`), and what each call records.
2. **Classify each call site.**
   - Diagnostic (errors, progress, timings) → becomes an `ILogger` event.
   - Functional audit required by the business (who approved what, regulatory trail) → NOT logging. Keep it as domain data behind its own port with an explicit requirement; do not route it through `ILogger`, do not keep it in a "log" service. Escalate if no requirement documents it.
   - Noise (log-and-rethrow, "entering method X") → delete.
3. **Design events per area.** One `XxxLog` partial class per area with an EventId range (see [loggermessage-patterns.md](loggermessage-patterns.md)). Map useful columns of the old row to **properties**: `Module`/`Process` → category (`ILogger<T>`) or scope; `Operation`/`Step` → template text + EventId; ids (batch, file, transaction) → properties or scope; `Duration` → `{ElapsedMs}`; `ErrorMessage`/`StackTrace` columns → the `Exception` argument of `LogError(eventId, exception, …)` at the top layer; free-text `Detail` → split into typed properties; sensitive columns → masked or dropped ([sensitive-data.md](sensitive-data.md)).
4. **Replace call sites** with the generated methods; pick levels from [levels-and-configuration.md](levels-and-configuration.md). A legacy `try { } catch (ex) { _log.Insert(ex); throw; }` becomes no catch at all (the top layer logs it once with `LogError(eventId, exception, …)`), or a catch that does real work (compensate, translate with inner, release) and rethrows — SKILL.md rule 11. Catches that swallow and return `false`/`null` are removed the same way.
5. **Remove the custom log service entirely**: delete the interface, implementation, DI registration (`AddScoped<ILogService, ...>`), options, connection string / file path settings, and the folder-creation code. **No stubs**: no `NullLogService`, no no-op implementation kept "for compatibility", no `[Obsolete]` wrapper delegating to `ILogger`. Callers take `ILogger<T>` directly.
6. **Data layer.** Remove the entity / `DbSet` / mapping / repository for the log table. Dropping the physical table and its historical data is a separate, explicit DBA decision — surface it, never drop in the same change.
7. **Config.** Delete `LogPath`, `LogDirectory`, `EnableDbLog`, file-sink sections. Add `Logging:LogLevel` per [levels-and-configuration.md](levels-and-configuration.md).
8. **Verify.** Build with zero warnings (CA1848/CA2254/SYSLIB1xxx), run the flow, confirm events in the console / Aspire dashboard with the expected EventIds and properties, and re-run the grep checklist: zero hits.

### Before / after

```csharp
// BEFORE — forbidden
await _db.ExecuteAsync("INSERT INTO ProcessLog(Process, Message, Date) VALUES (@p, @m, @d)",
    new { p = "Reconciliation", m = $"File {fileName} loaded with {rows} rows", d = DateTime.Now });
File.AppendAllText(@"C:\logs\recon.txt", $"{DateTime.Now} ERROR {ex}\n");

// AFTER
internal static partial class ReconciliationLog   // range 2000–2099
{
    [LoggerMessage(EventId = 2000, Level = LogLevel.Information,
        Message = "Reconciliation file {FileName} loaded with {RowCount} rows")]
    public static partial void FileLoaded(ILogger logger, string fileName, int rowCount);

    public static readonly EventId FileFailed = new(2090, nameof(FileFailed));   // exception event
}

ReconciliationLog.FileLoaded(_logger, fileName, rows);

// Failure: no catch in the loader; the job loop (top layer) logs it once
catch (Exception exception) when (exception is not OperationCanceledException)
{
#pragma warning disable CA1848 // Exception path: LogError overload, Exception first (team rule)
    _logger.LogError(ReconciliationLog.FileFailed, exception, "Reconciliation file {FileName} failed", fileName);
#pragma warning restore CA1848
}
```

File names are safe only when they carry no personal data; otherwise log a masked or hashed form.
