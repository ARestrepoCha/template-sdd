# Referencia — Piezas transversales

Piezas que la feature **usa pero no crea**. La herramienta no ve el repo: aquí está su código para escribir algo que compile.

- Si la ficha del repo ([../templates/repo-context.md](../templates/repo-context.md)) dice que la pieza existe, úsala tal cual. No la reescribas.
- Si dice que falta, la fase 0 de las tareas la crea con el código de esta página o de su [receta](../recipes/README.md).
- Si el repo la tiene con otro nombre o firma, **manda el repo**. Los nombres que se reemplazan están en [../recipes/README.md](../recipes/README.md) sección 3.

## 1. Domain

### `Domain/Common/AuditableBaseEntity.cs` — Código completo

Guarda tres fechas por operación. El interceptor, el header del dispositivo y la migración para adoptarla están en [../recipes/audit-and-device.md](../recipes/audit-and-device.md).

```csharp
namespace Domain.Common;

/// <summary>
/// Base entity with identity, tenant and audit fields.
/// Audit values and the tenant are set by the infrastructure when saving
/// (see <c>AuditableEntityInterceptor</c>); the domain never changes them.
/// </summary>
/// <remarks>
/// Each operation (creation and last modification, which includes the soft delete) keeps three dates:
/// <list type="bullet">
/// <item><c>…Date</c>: server time in UTC.</item>
/// <item><c>…LocalDate</c>: the same instant in the local time of the tenant, without offset.</item>
/// <item><c>…DeviceDate</c>: time of the device that sent the request (header <c>X-Device-Timestamp</c>), with its offset.</item>
/// </list>
/// </remarks>
public abstract class AuditableBaseEntity
{
    public int Id { get; protected set; }

    public int TenantId { get; private set; }

    public string? Audit_CreationUser { get; private set; }

    public DateTime? Audit_CreationDate { get; private set; }

    public DateTime? Audit_CreationLocalDate { get; private set; }

    public DateTimeOffset? Audit_CreationDeviceDate { get; private set; }

    public string? Audit_LastModificationUser { get; private set; }

    public DateTime? Audit_LastModificationDate { get; private set; }

    public DateTime? Audit_LastModificationLocalDate { get; private set; }

    public DateTimeOffset? Audit_LastModificationDeviceDate { get; private set; }

    /// <summary>
    /// Soft delete flag. A delete is an update of the row: who deleted it and when are kept in
    /// <see cref="Audit_LastModificationUser"/> and <see cref="Audit_LastModificationDate"/>.
    /// </summary>
    public bool Audit_Deleted { get; private set; }
}
```

### `Domain/Common/CatalogEntity.cs` — Código completo

```csharp
namespace Domain.Common;

/// <summary>
/// Global catalog value (shared by all tenants). It has no tenant or audit fields, so the tenant/soft-delete global
/// filter does not apply. Values are seeded by hand inside the migrations with fixed Ids.
/// </summary>
public abstract class CatalogEntity
{
    public const int CODEMAXLENGTH = 50;
    public const int NAMEMAXLENGTH = 100;
    public const int DESCRIPTIONMAXLENGTH = 250;

    public int Id { get; protected set; }
    public string Code { get; protected set; } = string.Empty;
    public string Name { get; protected set; } = string.Empty;
    public string? Description { get; protected set; }
    public bool IsActive { get; protected set; }
}
```

### `Domain/Common/DomainException.cs` — Código completo

```csharp
namespace Domain.Common;

/// <summary>Violation of a domain business rule. The API translates it to 422 (Unprocessable Entity).</summary>
/// <param name="message">User-facing message (taken from the resource files).</param>
/// <param name="code">Stable error code returned to the client in the <c>code</c> field.</param>
public class DomainException( string message, string code = DomainException.DefaultCode ) : Exception( message )
{
    public const string DefaultCode = "BUSINESS_RULE_VIOLATION";

    public string Code { get; } = code;
}
```

### `Domain/Abstractions/IUnitOfWork.cs` — Firma

```csharp
public interface IUnitOfWork
{
    Task<int> SaveChangesAsync( CancellationToken cancellationToken = default );
}
```

## 2. Application

### Mensajería — `Application/Abstractions/Messaging/` — Firma

Dispatcher propio (no MediatR). Behaviors de logging y validación en `Application/Behaviors/`: todo request pasa por su validador antes del handler.

```csharp
public interface IRequest<TResponse> { }
public interface ICommand : IRequest<Unit> { }
public interface ICommand<TResponse> : IRequest<TResponse> { }
public interface IQuery<TResponse> : IRequest<TResponse> { }

public interface IRequestHandler<in TRequest, TResponse> where TRequest : IRequest<TResponse>
{
    Task<TResponse> Handle( TRequest request, CancellationToken cancellationToken );
}
public interface ICommandHandler<in TCommand> : IRequestHandler<TCommand, Unit> where TCommand : ICommand { }
public interface ICommandHandler<in TCommand, TResponse> : IRequestHandler<TCommand, TResponse> where TCommand : ICommand<TResponse> { }
public interface IQueryHandler<in TQuery, TResponse> : IRequestHandler<TQuery, TResponse> where TQuery : IQuery<TResponse> { }

public interface ISender
{
    Task<TResponse> Send<TResponse>( IRequest<TResponse> request, CancellationToken cancellationToken = default );
}
```

### Usuario actual y roles — `Application/Abstractions/Authentication/`

`ICurrentUser.cs` — Firma:

```csharp
public interface ICurrentUser
{
    bool IsAuthenticated { get; }
    int UserId { get; }          // Claim nameid: Id of the user in the identity service.
    string? Email { get; }
    string? Role { get; }        // Claim role. One role per user.
}
```

`AppRoles.cs` — Código completo (agrega las constantes que la feature necesite, con el valor exacto del claim):

```csharp
namespace Application.Abstractions.Authentication;

/// <summary>Role values as they come in the <c>role</c> claim of the token.</summary>
public static class AppRoles
{
    public const string ROLEA = "Role A";
    public const string ROLEB = "Role B";
}
```

### Tenant y hora local — `Application/Abstractions/Tenancy/`

`ITenantContext` y `TenantTimeExtensions` — Código completo en [../recipes/tenancy.md](../recipes/tenancy.md). Lo que usa una feature:

```csharp
int id = tenant.TenantId;                               // Never assigned by a handler.
DateTime now = tenant.LocalNow( timeProvider );         // Local time of the tenant, without offset.
DateTime local = tenant.ToLocalTime( dateTimeOffset );  // Instant sent by the client, in local time.
```

### Dispositivo — `Application/Abstractions/Device/IDeviceContext.cs`

Lo lee solo el interceptor. Un handler no lo usa: la hora del dispositivo no decide reglas de negocio.

### Cache, archivos, API externa, bloqueo

Una receta por capacidad: [../recipes/README.md](../recipes/README.md).

### Excepciones — `Application/Exceptions/`

`ErrorCodes.cs` — Código completo. Estas constantes ya existen en PascalCase en los repos: conservan su nombre.

```csharp
namespace Application.Exceptions;

/// <summary>
/// Generic error codes returned in the <c>code</c> field of every ProblemDetails.
/// Features define their own specific codes (for example <c>Domain.Tickets.TicketErrorCodes</c>).
/// They are part of the API contract: do not rename them.
/// </summary>
public static class ErrorCodes
{
    public const string ValidationError = "VALIDATION_ERROR";
    public const string BadRequest = "BAD_REQUEST";
    public const string DeviceTimestampInvalid = "DEVICE_TIMESTAMP_INVALID";
    public const string Unauthorized = "UNAUTHORIZED";
    public const string Forbidden = "FORBIDDEN";
    public const string NotFound = "NOT_FOUND";
    public const string Conflict = "CONFLICT";
    public const string BusinessRuleViolation = Domain.Common.DomainException.DefaultCode;
    public const string ExternalServiceError = "EXTERNAL_SERVICE_ERROR";
    public const string InternalError = "INTERNAL_ERROR";
}
```

`ApplicationExceptions.cs` — Firma (constructores) y HTTP de cada una (constitution C-05):

| Excepción | Constructor | HTTP |
|---|---|---|
| `ValidationException` | `( IReadOnlyDictionary<string, string[]> errors )` — la lanza el behavior de validación | 400 |
| `BadRequestException` | `( string message, string code = ErrorCodes.BadRequest )` | 400 |
| `UnauthorizedException` | `()` o `( string message, string code = ... )` | 401 |
| `ForbiddenException` | `()` (mensaje genérico `ApplicationMessages.Forbidden`) o `( string message, string code = ... )` | 403 |
| `NotFoundException` | `( string message, string code = ErrorCodes.NotFound )` | 404 |
| `ConflictException` | `( string message, string code = ErrorCodes.Conflict )` | 409 |
| `BusinessRuleException` | `( string message, string code = ErrorCodes.BusinessRuleViolation )` — regla que comprueba el handler porque necesita la base o la hora | 422 |
| `DomainException` (Domain) | `( string message, string code = DomainException.DefaultCode )` | 422 |
| `ExternalServiceException` | `( string message, Exception? innerException = null )` | 502 |
| `OperationFailedException` | `( string message, string code, Exception innerException )` | 500 |

Todas, menos `DomainException`, heredan de `AppException( string message, string code, Exception? innerException = null )`, con `Code` y `Extensions`. El mensaje siempre sale de un `.resx`.

Si faltan, `Application/Exceptions/ApplicationExceptions.cs` completo:

```csharp
using Application.Resources;

namespace Application.Exceptions;

// Application exceptions. The API translates them to ProblemDetails (RFC 9457) with the HTTP status noted on each one.
// Domain business rules use Domain.Common.DomainException (422).
// The message is user-facing: always take it from a resource file (ApplicationMessages or DomainMessages).

/// <summary>
/// Base class of the application exceptions: user-facing message, stable error <see cref="Code"/> and optional
/// <see cref="Extensions"/> that the API adds to the ProblemDetails (for example extra data of a 409).
/// </summary>
public abstract class AppException( string message, string code, Exception? innerException = null )
    : Exception( message, innerException )
{
    public string Code { get; } = code;

    /// <summary>Extra members added to the ProblemDetails. Keys in camelCase.</summary>
    public IDictionary<string, object?> Extensions { get; } = new Dictionary<string, object?>( StringComparer.Ordinal );
}

/// <summary>400: the request fails the input validation.</summary>
/// <remarks>
/// <see cref="Exception.Message"/> and <see cref="AppException.Code"/> come from the first failed rule, so the client
/// can show a single message; <see cref="Errors"/> keeps every failure by property.
/// </remarks>
public sealed class ValidationException( IReadOnlyDictionary<string, string[]> errors, string message, string code )
    : AppException( message, code )
{
    public ValidationException( IReadOnlyDictionary<string, string[]> errors )
        : this( errors, ApplicationMessages.ValidationFailed, ErrorCodes.ValidationError )
    {
    }

    public IReadOnlyDictionary<string, string[]> Errors { get; } = errors;
}

/// <summary>400: the request is invalid for a reason other than field validation.</summary>
public sealed class BadRequestException( string message, string code = ErrorCodes.BadRequest ) : AppException( message, code )
{
}

/// <summary>401: there is no valid authenticated user.</summary>
public sealed class UnauthorizedException( string message, string code = ErrorCodes.Unauthorized ) : AppException( message, code )
{
    public UnauthorizedException()
        : this( ApplicationMessages.Unauthorized )
    {
    }
}

/// <summary>403: the user is authenticated but has no permission.</summary>
public sealed class ForbiddenException( string message, string code = ErrorCodes.Forbidden ) : AppException( message, code )
{
    public ForbiddenException()
        : this( ApplicationMessages.Forbidden )
    {
    }
}

/// <summary>404: the resource does not exist or does not belong to the user.</summary>
public sealed class NotFoundException( string message, string code = ErrorCodes.NotFound ) : AppException( message, code )
{
}

/// <summary>409: the change conflicts with the current state (for example, a duplicate).</summary>
public sealed class ConflictException( string message, string code = ErrorCodes.Conflict ) : AppException( message, code )
{
}

/// <summary>
/// 422: a business rule checked by a use case (it needs the database or the current time) fails. Unlike
/// <c>Domain.Common.DomainException</c>, it can carry <see cref="AppException.Extensions"/> (for example the list of
/// dates that already passed).
/// </summary>
public sealed class BusinessRuleException( string message, string code = ErrorCodes.BusinessRuleViolation ) : AppException( message, code )
{
}

/// <summary>
/// 502: an external service answered with an error or an invalid response.
/// The message is technical (it is logged, never shown): the API answers with a generic message.
/// </summary>
public sealed class ExternalServiceException( string message, Exception? innerException = null )
    : AppException( message, ErrorCodes.ExternalServiceError, innerException )
{
}

/// <summary>
/// 500 with a feature-specific message and code (for example <c>TICKET_CREATE_FAILED</c>). It wraps an unexpected
/// error of a use case whose contract defines what the user must see when it fails. The inner exception is logged.
/// </summary>
public sealed class OperationFailedException( string message, string code, Exception innerException )
    : AppException( message, code, innerException )
{
}
```

### Paginación — `Application/Common/Pagination/`

Código completo y uso en [../recipes/pagination-and-search.md](../recipes/pagination-and-search.md). Una query paginada hereda de `PagedQuery<TItem>` y responde `PagedResult<TItem>`; su validador usa `ValidPage()` y `ValidPageSize()`.

## 3. Infrastructure

### `ConfigureAuditableEntity` y `ConfigureCatalogEntity` — Código completo

`Infrastructure/Persistence/Configurations/AuditableEntityConfiguration.cs`:

```csharp
using Domain.Common;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace Infrastructure.Persistence.Configurations;

/// <summary>
/// Common configuration of the base entities. Each <c>IEntityTypeConfiguration</c> calls
/// <c>builder.ConfigureAuditableEntity()</c> or <c>builder.ConfigureCatalogEntity()</c>.
/// </summary>
internal static class AuditableEntityConfiguration
{
    public const int AUDITUSERMAXLENGTH = 100;

    /// <summary>Identity, tenant and audit columns.</summary>
    public static void ConfigureAuditableEntity<TEntity>( this EntityTypeBuilder<TEntity> builder )
        where TEntity : AuditableBaseEntity
    {
        builder.HasKey( entity => entity.Id );

        builder.Property( entity => entity.TenantId ).IsRequired();
        builder.Property( entity => entity.Audit_CreationUser ).HasMaxLength( AUDITUSERMAXLENGTH );
        builder.Property( entity => entity.Audit_LastModificationUser ).HasMaxLength( AUDITUSERMAXLENGTH );
        builder.Property( entity => entity.Audit_Deleted ).HasDefaultValue( false );
    }

    /// <summary>
    /// Global catalog columns. The Id is not an identity: the seed sets fixed Ids that the code uses as constants.
    /// </summary>
    public static void ConfigureCatalogEntity<TEntity>( this EntityTypeBuilder<TEntity> builder )
        where TEntity : CatalogEntity
    {
        builder.HasKey( entity => entity.Id );
        builder.Property( entity => entity.Id ).ValueGeneratedNever();

        builder.Property( entity => entity.Code ).HasMaxLength( CatalogEntity.CODEMAXLENGTH ).IsRequired();
        builder.Property( entity => entity.Name ).HasMaxLength( CatalogEntity.NAMEMAXLENGTH ).IsRequired();
        builder.Property( entity => entity.Description ).HasMaxLength( CatalogEntity.DESCRIPTIONMAXLENGTH );
        builder.Property( entity => entity.IsActive ).IsRequired();

        builder.HasIndex( entity => entity.Code ).IsUnique();
    }
}
```

### Contextos — Firma

```csharp
// Model shared by both contexts: DbSets, configurations (ApplyConfigurationsFromAssembly) and the global filter
// (tenant + soft delete) for every AuditableBaseEntity. Catalogs have no filter.
public abstract class AppDbContext( DbContextOptions options, ITenantContext tenantContext ) : DbContext( options ) { }

// Write context with change tracking. Owner of the migrations. Implements IUnitOfWork.
// SaveChangesAsync translates a unique index violation (SQL 2601/2627) to ConflictException.
public sealed class DbContextCommands( DbContextOptions<DbContextCommands> options, ITenantContext tenantContext )
    : AppDbContext( options, tenantContext ), IUnitOfWork { }

// Read-only context (NoTracking, may point to a replica). Used only by the read services.
public sealed class DbContextQuery( DbContextOptions<DbContextQuery> options, ITenantContext tenantContext )
    : AppDbContext( options, tenantContext ) { }
```

### `ToPagedResultAsync` — Firma

`Infrastructure/Persistence/Queries/PaginationExtensions.cs`:

```csharp
/// <summary>Counts the query and reads one page. The query must already be ordered by a unique key.</summary>
public static Task<PagedResult<T>> ToPagedResultAsync<T>( this IQueryable<T> query, int page, int pageSize, CancellationToken cancellationToken = default );
```

### Esquema, tabla de historial y conexiones

`SqlServerSetup`, `DatabaseConnection`, los contextos completos y su registro están en [../recipes/database.md](../recipes/database.md).

## 4. Tests — `UnitTests/Fakes/Fakes.cs` — Código completo

Incluye `FakeCacheService`: si el repo no tiene cache, se omite.

```csharp
using Application.Abstractions.Authentication;
using Application.Abstractions.Caching;
using Application.Abstractions.Device;
using Application.Abstractions.Tenancy;
using Domain.Abstractions;

namespace UnitTests.Fakes;

internal sealed class FakeCurrentUser( int userId = TestData.USERID, string? role = AppRoles.ROLEA ) : ICurrentUser
{
    public bool IsAuthenticated => true;

    public int UserId { get; } = userId;

    public string? Email => "user@example.test";

    public string? Role { get; } = role;
}

/// <summary>Tenant with a fixed time zone (UTC-5).</summary>
internal sealed class FakeTenantContext( int tenantId = 1 ) : ITenantContext
{
    public int TenantId { get; } = tenantId;

    public string TenantCode => "T1";

    public TimeZoneInfo TimeZone { get; } = TimeZoneInfo.CreateCustomTimeZone( "Test", TimeSpan.FromHours( -5 ), "Test", "Test" );
}

internal sealed class FakeDeviceContext( DateTimeOffset? timestamp = null ) : IDeviceContext
{
    public DateTimeOffset? Timestamp { get; } = timestamp;
}

internal sealed class FixedTimeProvider( DateTimeOffset now ) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => now.ToUniversalTime();
}

internal sealed class FakeUnitOfWork : IUnitOfWork
{
    public int SaveCount { get; private set; }

    /// <summary>Runs on save, for example to simulate a failure or a concurrent request.</summary>
    public Action? OnSave { get; set; }

    public Task<int> SaveChangesAsync( CancellationToken cancellationToken = default )
    {
        SaveCount++;
        OnSave?.Invoke();
        return Task.FromResult( 1 );
    }
}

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

Para que los tests vean las clases internas, `Application.csproj` e `Infrastructure.csproj` llevan `<InternalsVisibleTo Include="UnitTests" />`.
