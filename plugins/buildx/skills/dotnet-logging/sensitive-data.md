# Sensitive Data in Logs

Logs are retained, exported, sampled, and read by people without access to the source data. Treat every property, scope value, template, and authored exception message as **public to operators**.

## Catalog — never log in clear

| Class | Items | Allowed form |
|---|---|---|
| Payment card (PCI DSS) | PAN / card number | first 6 + last 4 (`411111******1111`) or last 4 only (`****1111`) |
| | CVV/CVC, PIN / NIP, full magnetic track, PIN block | **never**, in any form (not masked, not hashed) |
| | Expiry date | never (drop) |
| Credentials | Passwords, API keys, client secrets, bearer/refresh tokens, cookies, SAS tokens, signing keys, connection strings, `Authorization` header | never; log the *name* of the credential or its key id at most |
| Personal data | Full name, national ids (tax id, population registry id, passport, SSN), email, phone, postal address, birth date, IP address when tied to a person, geolocation | HMAC/hash for correlation, or masked (`j***@d***.com`, `******4321`) |
| Financial | Bank account number, IBAN/CLABE, balances tied to a person | last 4 or HMAC |
| Payloads | Full request/response bodies, uploaded file contents, DTOs, entities, JSON documents, SQL text with parameters, query strings with tokens | never whole; log ids, counts, sizes, status codes, field *names* that failed validation |

Additional rules:

- **Never log whole objects** (`{Request}`, `{Customer}`, `{Entity}`) — `ToString()`/serialization exposes every field added later. Log explicit primitive ids.
- URLs: log route template or path without query string.
- Exceptions: messages you author contain ids, never values; when wrapping a third-party exception whose message may include data (e.g., SQL constraint text with values, HTTP client exception with URL+token), log a sanitized exception or a code.
- Scopes are logged too — the same rules apply.
- Test data in logs follows the same policy (production code is the code under test).

## Traceability without exposure

| Need | Technique |
|---|---|
| Correlate events about the same card | PAN first 6 + last 4 (BIN + last 4 is the PCI-permitted display form), or HMAC of the PAN |
| Correlate events about the same person / account | `HMACSHA256(key, value)` truncated, stable per environment; key from Key Vault/config, rotated per deployment ring |
| Find a record in the system of record | Log the internal surrogate id (GUID/long), not the natural key |
| Prove a value was present | Log length / presence flag (`{HasEmail}`) |

Plain unsalted SHA-256 of low-entropy values (phone, national id, PAN) is reversible by brute force — use **HMAC with a secret key**, never a bare hash.

## Option A — native redaction (`Microsoft.Extensions.Compliance.Redaction` + `Microsoft.Extensions.Telemetry`)

Source: https://learn.microsoft.com/en-us/dotnet/core/extensions/data-redaction, https://learn.microsoft.com/en-us/dotnet/core/extensions/data-classification, https://learn.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator § Redacting.

Packages (dotnet/extensions release train — pin all to the same version):

| Package | Role |
|---|---|
| `Microsoft.Extensions.Compliance.Abstractions` | `DataClassification`, `DataClassificationSet`, `DataClassificationAttribute`, `Redactor` |
| `Microsoft.Extensions.Compliance.Redaction` | `AddRedaction`, `ErasingRedactor` (default fallback), `HmacRedactor` (experimental, `EXTEXP0002`) |
| `Microsoft.Extensions.Telemetry.Abstractions` | Extended `[LoggerMessage]` generator: classification attributes on parameters, `[LogProperties]`, `[LogPropertyIgnore]`, `[TagProvider]` |
| `Microsoft.Extensions.Telemetry` | Extended logger: `ILoggingBuilder.EnableRedaction()` (also enrichment) |

Compatibility (verified on NuGet 2026-12-01, latest stable 11.0.1): targets `net8.0`, `net9.0`, `net10.0` (+ `netstandard2.0` / `net462`, not officially supported on .NET Framework). Use on **.NET 8+**. On net8/net9 it pulls `Microsoft.Extensions.Logging.Configuration` / `ObjectPool` of the matching major. Re-check versions when bumping.

1. Taxonomy + attributes (one shared file per solution, e.g. `Company.Product.Constants/Logging/DataTaxonomy.cs`):

```csharp
using Microsoft.Extensions.Compliance.Classification;

public static class DataTaxonomy
{
    public const string Name = "CompanyData";
    public static DataClassification Secret       => new(Name, nameof(Secret));       // erased
    public static DataClassification PersonalData => new(Name, nameof(PersonalData)); // HMAC
    public static DataClassification CardNumber   => new(Name, nameof(CardNumber));   // 6+4 mask
}

public sealed class SecretAttribute()       : DataClassificationAttribute(DataTaxonomy.Secret);
public sealed class PersonalDataAttribute() : DataClassificationAttribute(DataTaxonomy.PersonalData);
public sealed class CardNumberAttribute()   : DataClassificationAttribute(DataTaxonomy.CardNumber);
```

2. Annotate `[LoggerMessage]` parameters:

```csharp
[LoggerMessage(EventId = 5000, Level = LogLevel.Information,
    Message = "Authorization requested for card {CardNumber} by customer {CustomerEmail}")]
public static partial void AuthorizationRequested(ILogger logger,
    [CardNumber] string cardNumber, [PersonalData] string customerEmail);
```

3. Wire redaction:

```csharp
builder.Logging.EnableRedaction();
builder.Services.AddRedaction(r =>
{
    r.SetRedactor<ErasingRedactor>(DataTaxonomy.Secret);
    r.SetRedactor<CardNumberRedactor>(DataTaxonomy.CardNumber);
#pragma warning disable EXTEXP0002 // HmacRedactor is experimental
    r.SetHmacRedactor(builder.Configuration.GetSection("Logging:HmacRedactor"), DataTaxonomy.PersonalData);
#pragma warning restore EXTEXP0002
    r.SetFallbackRedactor<ErasingRedactor>();   // unknown classification → erased (default)
});
```

- `HmacRedactorOptions.Key`: base64, ≥ 44 chars, secret (Key Vault / secret config, never in git — `no-hardcoded-secrets`), distinct per deployment, rotated. `KeyId` is appended to every redacted value; different `KeyId` = values not correlatable.
- `DataClassificationSet(a, b)` matches only data classified with **both** (logical AND).
- Custom mask redactor:

```csharp
public sealed class CardNumberRedactor : Redactor
{
    public override int GetRedactedLength(ReadOnlySpan<char> input) => input.Length;

    public override int Redact(ReadOnlySpan<char> source, Span<char> destination)
    {
        int keepHead = source.Length >= 13 ? 6 : 0;
        int keepTail = Math.Min(4, source.Length);
        for (int i = 0; i < source.Length; i++)
        {
            destination[i] = i < keepHead || i >= source.Length - keepTail ? source[i] : '*';
        }
        return source.Length;
    }
}
```

- `[LogProperties]` on a parameter logs the members of a **dedicated log-shaped record** (never a DTO/entity); classify each sensitive member with the taxonomy attributes and exclude others with `[LogPropertyIgnore]`.
- Redaction is applied at write time in the extended logger — unclassified parameters pass through in clear. Classification is a review item, not a safety net.

## Option B — mask helpers (no extra packages)

For small services or when the extended logger is not adopted. Mask **before** calling the log method; the parameter name says it is masked.

```csharp
internal static class LogMask
{
    public static string CardNumber(ReadOnlySpan<char> pan)          // 6 + 4
    {
        if (pan.Length < 13) return new string('*', pan.Length);
        return string.Create(pan.Length, pan.ToString(), static (span, p) =>
        {
            for (int i = 0; i < span.Length; i++)
                span[i] = i < 6 || i >= p.Length - 4 ? p[i] : '*';
        });
    }

    public static string Last4(ReadOnlySpan<char> value) =>
        value.Length <= 4 ? new string('*', value.Length) : string.Concat("****", value[^4..]);
}

public sealed class LogHasher(IOptions<LogHashOptions> options)   // DI singleton; key from secret config
{
    private readonly byte[] _key = Convert.FromBase64String(options.Value.Key);

    public string Hash(string value)
    {
        Span<byte> mac = stackalloc byte[32];
        HMACSHA256.HashData(_key, Encoding.UTF8.GetBytes(value), mac);
        return Convert.ToHexString(mac[..8]);   // 16 hex chars: enough to correlate, not to reverse
    }
}

PaymentLog.AuthorizationRequested(logger, LogMask.CardNumber(pan), hasher.Hash(email));
// template: "Authorization requested for card {MaskedCardNumber} by customer {CustomerHash}"
```

## Decision

| Situation | Choose |
|---|---|
| New service on .NET 8+, several sensitive fields, multiple teams | Option A (central policy, attributes reviewed in PR) |
| Small service / few sensitive fields / extended logger not wanted | Option B |
| Value is CVV, PIN, full track, password, token, connection string | Neither — **do not pass it to the logger at all** |
