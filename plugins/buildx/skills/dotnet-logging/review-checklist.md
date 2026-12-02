# Logging Review Checklist

For `dotnet-developer` (self-check before handback) and `dotnet-reviewer` (second pass). Scope = changed files + immediate neighbours; a full-repo run is an audit. Hits in pre-existing code untouched by the slice are structural debt, not slice findings.

## Checklist

| # | Check | Rule |
|---|---|---|
| 1 | No app-written log storage: no inserts into log tables, no `DbSet` of log entities, no log files, no file/DB sinks | SKILL.md rule 1 |
| 2 | No `Console.WriteLine` / `Debug.WriteLine` / `Trace.WriteLine` used as logging (CLI stdout data is fine) | rule 1 |
| 3 | No custom log service (`ILogService`, `LogHelper`, `*Bitacora*`, `FileLogger`) and no stub left behind in DI | rule 1, [sinks-and-migration.md](sinks-and-migration.md) |
| 4 | New/changed non-exception log calls are `[LoggerMessage]` methods — no `.LogInformation(`/`.LogWarning(`/`.LogDebug(`/`.LogTrace(`/`.Log(` extension calls, no `LoggerMessage.Define`. Allowed: `.LogError(ex, …)` / `.LogCritical(ex, …)` (optionally `(eventId, ex, …)`) with the `Exception` first | rule 2 |
| 5 | Every message has an explicit `EventId` inside its area range; no duplicates across the solution | rule 3 |
| 6 | Templates are constant, English, PascalCase placeholders; no `$"`, `+`, `string.Format` | rule 4 |
| 7 | Exceptions logged with `LogError`/`LogCritical`, `Exception` first, explicit `EventId` recommended, constant template; no `LogError("...")` without the exception; no `ex.Message`/`ex.ToString()`/`{Exception}` in templates or arguments; CA1848 suppressed narrowly at the call site with justification | rule 5 |
| 7a | Exception logged once, in the top layer (global handler / middleware, message or job loop); no log-and-rethrow in inner layers | rules 5, 11 |
| 7b | Every `catch` runs real logic (compensate, retry, translate with inner, release lease/lock/message, clean up) stated in a comment; no empty catch; no swallow-and-return `false`/`0`/`null`/empty/`Success = false`; no `throw ex;`; no `catch (Exception)` turned into success | rule 11 |
| 8 | Levels follow the guide; no per-item `Information` inside loops | rule 6 |
| 9 | Costly args guarded by `IsEnabled`; `SkipEnabledCheck = true` only where all call sites are guarded | rule 7 |
| 10 | Correlation ids in a scope at the unit-of-work boundary; `IncludeScopes` on | rule 8 |
| 11 | No sensitive field names in templates/scopes; no whole objects logged; PAN masked 6+4/last 4; ids HMAC'd | rule 9, [sensitive-data.md](sensitive-data.md) |
| 12 | `appsettings` levels per environment; prod `Database.Command=Warning`; no `EnableSensitiveDataLogging` outside dev | rule 10 |
| 13 | Build has zero CA1848 / CA2254 / CA1727 / CA2017 / SYSLIB1006 / SYSLIB1013 / SYSLIB1015 warnings (CA1848 silenced only by narrow, justified suppressions on exception calls) | [loggermessage-patterns.md](loggermessage-patterns.md) |

## Grep patterns (ripgrep, run from repo root)

```bash
# 1–3  app-written storage and ad-hoc output
rg -n --type cs 'File\.(Append(AllText|AllLines|Text)|WriteAllText|WriteAllLines)|new StreamWriter\(|FileStream\(.*\.(log|txt)'
rg -n --type cs -i 'insert\s+into\s+\[?\w*(log|bitacora|trace|error)\w*' 
rg -n --type cs -i 'DbSet<\w*(Log|Bitacora)\w*>|class \w*(Log|Bitacora)(Entry|Entity|Record)\b'
rg -n -i 'WriteTo\.File|RollingFile|FileTarget|RollingFileAppender|"path"\s*:\s*".*\.log"' --glob '*.{cs,json,config,xml}'
rg -n --type cs 'Console\.(Write|WriteLine)\(|Debug\.WriteLine\(|Trace\.(WriteLine|TraceError|TraceInformation)\('
rg -n --type cs -i 'I\w*Log(ger)?Service\b|\bLogHelper\b|Bitacora\w*|FileLogger\b'

# 4  direct extension calls / legacy Define (new code) — LogError/LogCritical are checked under 7
rg -n --type cs '\.Log(Trace|Debug|Information|Warning)\(|\.Log\(LogLevel\.|LoggerMessage\.Define\b'

# 5  LoggerMessage without explicit EventId; duplicate EventIds
rg -n --type cs '\[LoggerMessage\((?![^)]*EventId)' --pcre2
rg -o --no-filename --type cs 'EventId\s*=\s*\d+' | sort | uniq -d

# 6  interpolation / concatenation in templates or log args
rg -n --type cs '(Log\w*|BeginScope)\(\s*\$"|(Log\w*|BeginScope)\([^;]*"\s*\+|Message\s*=\s*\$"'

# 7  exception text in templates / args; LogError/LogCritical whose first argument is a string literal (exception missing)
rg -n --type cs '\{(Exception|Ex|Error|ErrorMessage|StackTrace)\}|ex\.Message|ex\.ToString\(\)|\.StackTrace'
rg -nU --type cs '\.Log(Error|Critical)\(\s*\$?@?"'
rg -n --type cs '\.Log\w*\([^;]*\b\w+\.(Message|ToString\(\))'

# 7a–7b catch blocks (best-effort, multiline): empty catch; throw ex;
#       catch returning a failure-ish value; catch that only logs and rethrows
rg -nU --type cs 'catch\s*(\([^)]*\)\s*)?(when\s*\([^)]*\)\s*)?\{\s*\}'
rg -n --type cs '\bthrow\s+[a-z_]\w*\s*;'
rg -nU --type cs --pcre2 'catch\b[^{]*\{(?:"[^"\n]*"|(?!\bthrow\b)[^{}"])*?\breturn\s+(false|null|0|default|string\.Empty|""|\[\]|Array\.Empty|Enumerable\.Empty|new\s+List<|new\s+\w*(Response|Result)\b)'
rg -nU --type cs --pcre2 'catch\b[^{]*\{\s*(?:\w*[Ll]og\w*\.\w+\((?:"[^"\n]*"|[^;"])*\);\s*)+throw\s*;\s*\}'

# 11 sensitive names in templates / scopes / log params
rg -n --type cs -i '\{(pan|card(number)?|cvv|cvc|cvv2|pin|nip|expir\w*|password|pwd|secret|token|apikey|connectionstring|authorization|email|phone|rfc|curp|ssn|taxid|address|account(number)?|clabe|iban|body|payload|request|response)\}'
rg -n --type cs -i 'Log\w*\([^)]*\b(JsonSerializer\.Serialize|request|response|dto|entity)\b'

# 12 config
rg -n -i 'EnableSensitiveDataLogging|Database\.Command"\s*:\s*"(Information|Debug|Trace)"' --glob '*.{cs,json}'
```

Interpretation:

- Every hit is examined, not auto-fixed: `File.WriteAllText` that writes a **business export** is fine; `Console.WriteLine` in a CLI's result output is fine; `.LogInformation(` inside a generated file (`*.g.cs`) is not a hit.
- `.LogX(` calls in legacy code untouched by the slice are structural debt; in lines the slice added/changed they are slice findings (clean-as-you-touch per `dotnet-conventions`).
- Catch patterns are heuristics: they miss nested braces and catches split oddly, and `throw someVar;` may be a freshly built exception. Inspect every hit, and read every `catch` in the changed lines regardless of grep — the question is always "what real logic does this catch run?". A `catch` with a comment naming compensate / retry / translate / release / clean-up that actually does it is fine; a top-layer catch that logs with `LogError(ex, …)` and maps to a response is fine.
- `.LogError(` / `.LogCritical(` hits are fine when the `Exception` is the first argument (after an optional `EventId`) and the call has a narrow CA1848 suppression.
- A sensitive-name hit is resolved by masking/HMAC (and renaming the placeholder to `{MaskedCardNumber}` / `{CustomerHash}`) or by removing the value.

## Finding format (reviewer)

`Rule: logging-<check>` (e.g. `logging-no-app-storage`, `logging-loggermessage-only`, `logging-sensitive-data`, `logging-exception-overload` — exception missing / not first / `ex.Message` in text / logged more than once), or `Rule: catch-masks-error` (empty catch, log-and-rethrow, swallow-and-return failure value, `throw ex;`, error turned into success), `Where: path:line`, one row per rule per file. Sensitive data in clear on a production path (PAN, CVV, PIN, secret, token, connection string) is a security defect — raise it at the highest severity the reviewer's catalog allows for secret leaks.
