# Receta — Multi-tenant y hora local

Cada request trabaja sobre un tenant, que llega en el header `X-Tenant`. El tenant define el filtro de datos y la zona horaria.

## 1. Piezas

`Application/Abstractions/Tenancy/ITenantContext.cs`:

```csharp
namespace Application.Abstractions.Tenancy;

/// <summary>
/// Tenant of the current request. The infrastructure uses it to filter and stamp the data,
/// to scope the cache and to convert dates to the local time of the tenant.
/// </summary>
public interface ITenantContext
{
    int TenantId { get; }

    string TenantCode { get; }

    TimeZoneInfo TimeZone { get; }
}
```

`Application/Abstractions/Tenancy/TenantTimeExtensions.cs`:

```csharp
namespace Application.Abstractions.Tenancy;

/// <summary>
/// Conversions to the local time of the tenant. Business dates (for example a due date) are stored as
/// tenant local time without offset; audit dates stay in UTC.
/// </summary>
public static class TenantTimeExtensions
{
    /// <summary>Converts an instant (with offset) to the tenant local time.</summary>
    public static DateTime ToLocalTime( this ITenantContext tenant, DateTimeOffset instant )
    {
        ArgumentNullException.ThrowIfNull( tenant );
        return TimeZoneInfo.ConvertTime( instant, tenant.TimeZone ).DateTime;
    }

    /// <summary>Current server time in the tenant local time.</summary>
    public static DateTime LocalNow( this ITenantContext tenant, TimeProvider timeProvider )
    {
        ArgumentNullException.ThrowIfNull( timeProvider );
        return tenant.ToLocalTime( timeProvider.GetUtcNow() );
    }
}
```

`Infrastructure/Tenancy/TenancyOptions.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace Infrastructure.Tenancy;

/// <summary>
/// Tenant settings. Section <c>Tenancy</c> of the appsettings.
/// </summary>
public sealed class TenancyOptions
{
    public const string SectionName = "Tenancy";

    /// <summary>HTTP header with the tenant code (for example, "T1").</summary>
    [Required]
    public string HeaderName { get; set; } = "X-Tenant";

    /// <summary>Tenant used when the request does not send the header. Empty = the header is required.</summary>
    public string? DefaultTenant { get; set; }

    [MinLength( 1 )]
    public Dictionary<string, TenantDefinition> Tenants { get; set; } = new( StringComparer.OrdinalIgnoreCase );
}

public sealed class TenantDefinition
{
    [Range( 1, int.MaxValue )]
    public int Id { get; set; }

    /// <summary>IANA time zone (for example, "Etc/UTC").</summary>
    [Required]
    public string TimeZone { get; set; } = string.Empty;
}
```

`Infrastructure/Tenancy/TenantContext.cs` (`NoTenantContext` es para las migraciones):

```csharp
using Application.Abstractions.Tenancy;
using Application.Exceptions;
using Application.Resources;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Options;
using System.Globalization;

namespace Infrastructure.Tenancy;

/// <summary>
/// Resolves the tenant of the request from a single header (<see cref="TenancyOptions.HeaderName"/>).
/// It is resolved once per request (scoped) and only when something needs it.
/// </summary>
/// <remarks>
/// TODO(tenant): the header is controlled by the client. When the token carries the tenant, take it from the token.
/// </remarks>
internal sealed class TenantContext( IHttpContextAccessor httpContextAccessor, IOptions<TenancyOptions> options ) : ITenantContext
{
    private readonly Lazy<ResolvedTenant> _tenant = new( () => Resolve( httpContextAccessor, options.Value ) );

    public int TenantId => _tenant.Value.Id;

    public string TenantCode => _tenant.Value.Code;

    public TimeZoneInfo TimeZone => _tenant.Value.TimeZone;

    private static ResolvedTenant Resolve( IHttpContextAccessor httpContextAccessor, TenancyOptions options )
    {
        string? code = httpContextAccessor.HttpContext?.Request.Headers[options.HeaderName].FirstOrDefault();

        if (string.IsNullOrWhiteSpace( code ))
            code = options.DefaultTenant;

        if (string.IsNullOrWhiteSpace( code ))
            throw new BadRequestException( string.Format( CultureInfo.CurrentCulture, ApplicationMessages.TenantHeaderRequired, options.HeaderName ) );

        if (!options.Tenants.TryGetValue( code, out TenantDefinition? definition ))
            throw new BadRequestException( string.Format( CultureInfo.CurrentCulture, ApplicationMessages.TenantNotFound, code ) );

        return new ResolvedTenant(
            definition.Id,
            options.Tenants.Keys.First( key => string.Equals( key, code, StringComparison.OrdinalIgnoreCase ) ),
            TimeZoneInfo.FindSystemTimeZoneById( definition.TimeZone ) );
    }

    private sealed record ResolvedTenant( int Id, string Code, TimeZoneInfo TimeZone );
}

/// <summary>
/// Empty tenant for processes without an HTTP request (migrations and EF design-time tools).
/// </summary>
internal sealed class NoTenantContext : ITenantContext
{
    public int TenantId => 0;

    public string TenantCode => string.Empty;

    public TimeZoneInfo TimeZone => TimeZoneInfo.Utc;
}
```

Registro en `Infrastructure/DependencyInjection.cs`:

```csharp
services.AddOptions<TenancyOptions>()
    .Bind( configuration.GetSection( TenancyOptions.SectionName ) )
    .ValidateDataAnnotations()
    .ValidateOnStart();

services.AddScoped<ITenantContext, TenantContext>();
```

Mensajes en `ApplicationMessages.resx`:

```xml
<data name="TenantHeaderRequired" xml:space="preserve">
  <value>El header '{0}' es obligatorio.</value>
</data>
<data name="TenantNotFound" xml:space="preserve">
  <value>El tenant '{0}' no existe.</value>
</data>
```

## 2. Configuración

```json
"Tenancy": {
  "HeaderName": "X-Tenant",
  "DefaultTenant": "T1",
  "Tenants": {
    "T1": { "Id": 1, "TimeZone": "Etc/UTC" }
  }
}
```

`TimeZone` es una zona IANA. Los Ids no cambian nunca: están guardados en cada fila.

## 3. Uso

- `TenantId` y el filtro los aplican el interceptor y el contexto. Un handler nunca los escribe.
- "Hoy" es `tenant.LocalNow( timeProvider ).Date`, no la fecha UTC.
- Un instante que llega como `DateTimeOffset` se guarda con `tenant.ToLocalTime( instant )`.
- Un proceso sin request (tarea en segundo plano) no tiene tenant: la spec debe decir cómo lo obtiene.

## 4. Checklist

- [ ] Un registro de un tenant no se ve desde otro (test con `ToQueryString()`).
- [ ] Hay un caso cerca de medianoche, donde la fecha local y la UTC son distintas.
