# Logging Review Checklist

For `dotnet-developer` (self-check before handback) and `dotnet-reviewer` (second pass). Scope = changed files + immediate neighbours; a full-repo run is an audit. Hits in pre-existing code untouched by the slice are structural debt, not slice findings.

## Checklist

| # | Check | Rule |
|---|---|---|
| 1 | No app-written log storage: no inserts into log tables, no `DbSet` of log entities, no log files, no file/DB sinks | SKILL.md rule 1 |
| 2 | No `Console.WriteLine` / `Debug.WriteLine` / `Trace.WriteLine` used as logging (CLI stdout data is fine) | rule 1 |
| 3 | No custom log service (`ILogService`, `LogHelper`, `*Bitacora*`, `FileLogger`) and no stub left behind in DI | rule 1, [sinks-and-migration.md](sinks-and-migration.md) |
| 4 | New/changed log calls are `[LoggerMessage]` methods — no `.LogInformation(`/`.LogWarning(`/`.LogError(`/`.LogDebug(`/`.LogTrace(`/`.LogCritical(`/`.Log(` extension calls, no `LoggerMessage.Define` | rule 2 |
| 5 | Every message has an explicit `EventId` inside its area range; no duplicates across the solution | rule 3 |
| 6 | Templates are constant, English, PascalCase placeholders; no `$"`, `+`, `string.Format` | rule 4 |
| 7 | Exceptions passed as parameter; no `ex.Message`/`ex.ToString()`/`{Exception}` in templates; no log-and-rethrow | rule 5 |
| 8 | Levels follow the guide; no per-item `Information` inside loops | rule 6 |
| 9 | Costly args guarded by `IsEnabled`; `SkipEnabledCheck = true` only where all call sites are guarded | rule 7 |
| 10 | Correlation ids in a scope at the unit-of-work boundary; `IncludeScopes` on | rule 8 |
| 11 | No sensitive field names in templates/scopes; no whole objects logged; PAN masked 6+4/last 4; ids HMAC'd | rule 9, [sensitive-data.md](sensitive-data.md) |
| 12 | `appsettings` levels per environment; prod `Database.Command=Warning`; no `EnableSensitiveDataLogging` outside dev | rule 10 |
| 13 | Build has zero CA1848 / CA2254 / CA1727 / CA2017 / SYSLIB1006 / SYSLIB1013 / SYSLIB1015 warnings | [loggermessage-patterns.md](loggermessage-patterns.md) |

## Grep patterns (ripgrep, run from repo root)

```bash
# 1–3  app-written storage and ad-hoc output
rg -n --type cs 'File\.(Append(AllText|AllLines|Text)|WriteAllText|WriteAllLines)|new StreamWriter\(|FileStream\(.*\.(log|txt)'
rg -n --type cs -i 'insert\s+into\s+\[?\w*(log|bitacora|trace|error)\w*' 
rg -n --type cs -i 'DbSet<\w*(Log|Bitacora)\w*>|class \w*(Log|Bitacora)(Entry|Entity|Record)\b'
rg -n -i 'WriteTo\.File|RollingFile|FileTarget|RollingFileAppender|"path"\s*:\s*".*\.log"' --glob '*.{cs,json,config,xml}'
rg -n --type cs 'Console\.(Write|WriteLine)\(|Debug\.WriteLine\(|Trace\.(WriteLine|TraceError|TraceInformation)\('
rg -n --type cs -i 'I\w*Log(ger)?Service\b|\bLogHelper\b|Bitacora\w*|FileLogger\b'

# 4  direct extension calls / legacy Define (new code)
rg -n --type cs '\.Log(Trace|Debug|Information|Warning|Error|Critical)\(|\.Log\(LogLevel\.|LoggerMessage\.Define\b'

# 5  LoggerMessage without explicit EventId; duplicate EventIds
rg -n --type cs '\[LoggerMessage\((?![^)]*EventId)' --pcre2
rg -o --no-filename --type cs 'EventId\s*=\s*\d+' | sort | uniq -d

# 6  interpolation / concatenation in templates or log args
rg -n --type cs '(Log\w*|BeginScope)\(\s*\$"|(Log\w*|BeginScope)\([^;]*"\s*\+|Message\s*=\s*\$"'

# 7  exception text in templates
rg -n --type cs '\{(Exception|Ex|Error|ErrorMessage|StackTrace)\}|ex\.Message|ex\.ToString\(\)|\.StackTrace'

# 11 sensitive names in templates / scopes / log params
rg -n --type cs -i '\{(pan|card(number)?|cvv|cvc|cvv2|pin|nip|expir\w*|password|pwd|secret|token|apikey|connectionstring|authorization|email|phone|rfc|curp|ssn|taxid|address|account(number)?|clabe|iban|body|payload|request|response)\}'
rg -n --type cs -i 'Log\w*\([^)]*\b(JsonSerializer\.Serialize|request|response|dto|entity)\b'

# 12 config
rg -n -i 'EnableSensitiveDataLogging|Database\.Command"\s*:\s*"(Information|Debug|Trace)"' --glob '*.{cs,json}'
```

Interpretation:

- Every hit is examined, not auto-fixed: `File.WriteAllText` that writes a **business export** is fine; `Console.WriteLine` in a CLI's result output is fine; `.LogInformation(` inside a generated file (`*.g.cs`) is not a hit.
- `.LogX(` calls in legacy code untouched by the slice are structural debt; in lines the slice added/changed they are slice findings (clean-as-you-touch per `dotnet-conventions`).
- A sensitive-name hit is resolved by masking/HMAC (and renaming the placeholder to `{MaskedCardNumber}` / `{CustomerHash}`) or by removing the value.

## Finding format (reviewer)

`Rule: logging-<check>` (e.g. `logging-no-app-storage`, `logging-loggermessage-only`, `logging-sensitive-data`), `Where: path:line`, one row per rule per file. Sensitive data in clear on a production path (PAN, CVV, PIN, secret, token, connection string) is a security defect — raise it at the highest severity the reviewer's catalog allows for secret leaks.
