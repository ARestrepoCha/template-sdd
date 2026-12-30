# Receta — Cache con HybridCache

Para lecturas frecuentes que cambian poco (catálogos, parámetros). Dos niveles: memoria local y, si existe `ConnectionStrings:Redis`, Redis.

No se usa para datos que alimentan una escritura (constitution C-03) ni para algo que el usuario debe ver actualizado al instante sin invalidación.

## 1. Paquetes y configuración

| Paquete | Versión verificada | Licencia | Proyecto |
|---|---|---|---|
| `Microsoft.Extensions.Caching.Hybrid` | 10.10.0 | MIT | Infrastructure |
| `Microsoft.Extensions.Caching.StackExchangeRedis` | 10.0.10 | MIT | Infrastructure |

```json
"Caching": {
  "Enabled": true,
  "KeyPrefix": "sample",
  "ExpirationMinutes": 60,
  "LocalExpirationMinutes": 5
}
```

`KeyPrefix` es único por servicio: Redis puede ser compartido. Secreto opcional: `ConnectionStrings:Redis`.

## 2. Piezas

`Application/Abstractions/Caching/ICacheService.cs`:

```csharp
namespace Application.Abstractions.Caching;

/// <summary>
/// Read cache (cache-aside). Keys and tags are scoped by tenant automatically.
/// Commands invalidate by tag after the changes are committed.
/// </summary>
public interface ICacheService
{
    Task<T> GetOrCreateAsync<T>(
        string key,
        Func<CancellationToken, Task<T>> factory,
        IReadOnlyCollection<string> tags,
        CancellationToken cancellationToken = default );

    Task RemoveByTagsAsync( IReadOnlyCollection<string> tags, CancellationToken cancellationToken = default );
}
```

`Infrastructure/Caching/CachingOptions.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace Infrastructure.Caching;

/// <summary>
/// Cache settings. Section <c>Caching</c> of the appsettings.
/// Redis is used as second level only if the connection string <c>ConnectionStrings:Redis</c> exists;
/// without it the cache works in memory only (useful for local development).
/// </summary>
public sealed class CachingOptions
{
    public const string SectionName = "Caching";

    public bool Enabled { get; set; } = true;

    /// <summary>Key prefix that separates the data of each microservice in a shared Redis.</summary>
    [Required]
    public string KeyPrefix { get; set; } = "sample";

    [Range( 1, 10080 )]
    public int ExpirationMinutes { get; set; } = 60;

    [Range( 1, 1440 )]
    public int LocalExpirationMinutes { get; set; } = 5;
}
```

`Infrastructure/Caching/HybridCacheService.cs`:

```csharp
using Application.Abstractions.Caching;
using Application.Abstractions.Tenancy;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Caching.Hybrid;
using Microsoft.Extensions.Options;

namespace Infrastructure.Caching;

/// <summary>
/// <see cref="ICacheService"/> over HybridCache (local memory + Redis).
/// Adds the service prefix and the tenant to keys and tags, and honors the header
/// <c>X-Cache: N</c>, which skips the cache read but still writes it.
/// </summary>
internal sealed class HybridCacheService(
    HybridCache cache,
    ITenantContext tenantContext,
    IHttpContextAccessor httpContextAccessor,
    IOptions<CachingOptions> options ) : ICacheService
{
    public const string BypassHeader = "X-Cache";

    private readonly CachingOptions _options = options.Value;

    public async Task<T> GetOrCreateAsync<T>(
        string key,
        Func<CancellationToken, Task<T>> factory,
        IReadOnlyCollection<string> tags,
        CancellationToken cancellationToken = default )
    {
        if (!_options.Enabled)
            return await factory( cancellationToken ).ConfigureAwait( false );

        HybridCacheEntryOptions entryOptions = new()
        {
            Expiration = TimeSpan.FromMinutes( _options.ExpirationMinutes ),
            LocalCacheExpiration = TimeSpan.FromMinutes( _options.LocalExpirationMinutes ),
            Flags = IsBypassRequested()
                ? HybridCacheEntryFlags.DisableLocalCacheRead | HybridCacheEntryFlags.DisableDistributedCacheRead
                : HybridCacheEntryFlags.None,
        };

        return await cache.GetOrCreateAsync(
            Scoped( key ),
            factory,
            static async ( state, token ) => await state( token ).ConfigureAwait( false ),
            entryOptions,
            tags.Select( Scoped ).ToArray(),
            cancellationToken ).ConfigureAwait( false );
    }

    public async Task RemoveByTagsAsync( IReadOnlyCollection<string> tags, CancellationToken cancellationToken = default )
    {
        if (!_options.Enabled || tags.Count == 0)
            return;

        await cache.RemoveByTagAsync( tags.Select( Scoped ).ToArray(), cancellationToken ).ConfigureAwait( false );
    }

    private string Scoped( string value ) => $"{_options.KeyPrefix}:{tenantContext.TenantCode}:{value}";

    private bool IsBypassRequested() =>
        string.Equals(
            httpContextAccessor.HttpContext?.Request.Headers[BypassHeader].FirstOrDefault(),
            "N",
            StringComparison.OrdinalIgnoreCase );
}
```

Registro, con `public const string REDISCONNECTIONNAME = "Redis";`:

```csharp
private static IServiceCollection AddCaching( this IServiceCollection services, IConfiguration configuration )
{
    services.AddOptions<CachingOptions>()
        .Bind( configuration.GetSection( CachingOptions.SectionName ) )
        .ValidateDataAnnotations()
        .ValidateOnStart();

    // With Redis configured, HybridCache uses it as second level; without Redis, local memory only.
    string? redisConnection = configuration.GetConnectionString( REDISCONNECTIONNAME );
    if (!string.IsNullOrWhiteSpace( redisConnection ))
        services.AddStackExchangeRedisCache( options => options.Configuration = redisConnection );

    services.AddHybridCache();
    services.AddScoped<ICacheService, HybridCacheService>();

    return services;
}
```

La firma de `GetOrCreateAsync` puede variar: algún repo recibe además una expiración por entrada. Si la pieza ya existe, manda la firma del repo.

## 3. Uso en una query

`Application/Features/Tickets/TicketCategoriesCache.cs`:

```csharp
namespace Application.Features.Tickets;

/// <summary>Key and tag of the cached categories. The cache service adds the service prefix and the tenant.</summary>
public static class TicketCategoriesCache
{
    public const string KEY = "ticket-categories:active";

    public const string TAG = "ticket-categories";
}
```

Handler:

```csharp
using Application.Abstractions.Caching;
using Application.Abstractions.Messaging;

namespace Application.Features.Tickets.Queries.GetTicketCategories;

/// <summary>Active categories, ordered by name. Cached: they change only with a migration.</summary>
public sealed record GetTicketCategoriesQuery : IQuery<IReadOnlyList<TicketCategoryDto>>;

internal sealed class GetTicketCategoriesQueryHandler( ITicketReadService readService, ICacheService cache )
    : IQueryHandler<GetTicketCategoriesQuery, IReadOnlyList<TicketCategoryDto>>
{
    public Task<IReadOnlyList<TicketCategoryDto>> Handle( GetTicketCategoriesQuery request, CancellationToken cancellationToken ) =>
        cache.GetOrCreateAsync(
            TicketCategoriesCache.KEY,
            readService.GetActiveCategoriesAsync,
            [TicketCategoriesCache.TAG],
            cancellationToken );
}
```

La llave MUST incluir todo lo que cambia el resultado: usuario, filtros, página. El tenant lo agrega el servicio.

## 4. Invalidación

El command que cambia el dato invalida por etiqueta, **después** de guardar:

```csharp
await unitOfWork.SaveChangesAsync( cancellationToken ).ConfigureAwait( false );
await cache.RemoveByTagsAsync( [TicketCategoriesCache.TAG], cancellationToken ).ConfigureAwait( false );
```

La invalidación no vacía al instante la memoria local de **otras** instancias: allí el dato viejo puede durar hasta `LocalExpirationMinutes`. Si la spec no lo tolera, no se usa cache.

## 5. Tests

```csharp
/// <summary>Cache that stores nothing and records the invalidated tags.</summary>
internal sealed class FakeCacheService : ICacheService
{
    public List<string> RemovedTags { get; } = [];

    public Task<T> GetOrCreateAsync<T>( string key, Func<CancellationToken, Task<T>> factory, IReadOnlyCollection<string> tags, CancellationToken cancellationToken = default ) =>
        factory( cancellationToken );

    public Task RemoveByTagsAsync( IReadOnlyCollection<string> tags, CancellationToken cancellationToken = default )
    {
        RemovedTags.AddRange( tags );
        return Task.CompletedTask;
    }
}
```

El test del command comprueba que `RemovedTags` contiene la etiqueta, y que está vacía si el guardado falla.

## 6. Checklist

- [ ] La spec dice cuánto puede tardar en verse un cambio.
- [ ] Cada command que cambia el dato invalida la etiqueta.
- [ ] El header `X-Cache: N` devuelve el dato fresco.
