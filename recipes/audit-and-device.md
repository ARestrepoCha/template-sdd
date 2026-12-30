# Receta — Auditoría con tres fechas y hora del dispositivo

**Norma** (constitution C-07): toda entidad auditable guarda tres fechas por operación, y toda escritura exige el header `X-Device-Timestamp`.

| Columna | Qué guarda | Tipo SQL |
|---|---|---|
| `Audit_CreationDate`, `Audit_LastModificationDate` | Hora del servidor en UTC | `datetime2` |
| `Audit_CreationLocalDate`, `Audit_LastModificationLocalDate` | El mismo instante en hora local del tenant, sin offset | `datetime2` |
| `Audit_CreationDeviceDate`, `Audit_LastModificationDeviceDate` | Hora que envió el dispositivo, con su offset | `datetimeoffset` |
| `Audit_CreationUser`, `Audit_LastModificationUser` | Email o Id del usuario | `nvarchar(100)` |
| `Audit_Deleted` | Borrado lógico. Quién y cuándo borró queda en las columnas de modificación | `bit` |

## 1. Impacto si el repo no la tiene

Agregarla cambia más que la feature. El plan MUST decirlo y el usuario MUST aprobarlo:

- **Contrato**: el filtro es global. Todos los `POST`, `PUT`, `PATCH` y `DELETE` existentes responden 400 `DEVICE_TIMESTAMP_INVALID` si el cliente no envía el header. El front y cualquier otro consumidor deben enviarlo **antes** del despliegue.
- **Base de datos**: todas las tablas auditables existentes reciben cuatro columnas nuevas, en una **migración propia** y anterior a la de la feature (sección 5).
- Si el repo ya tiene columnas `Audit_DeletedUser` y `Audit_DeletedDate`, no se borran dentro de una feature: es una decisión aparte.

## 2. Domain y Application

`Domain/Common/AuditableBaseEntity.cs`:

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

`Application/Abstractions/Device/IDeviceContext.cs`:

```csharp
namespace Application.Abstractions.Device;

/// <summary>
/// Data of the device (phone or browser) that sends the current request. The infrastructure stores the device
/// timestamp next to the server dates of the audit, so the time the user saw can be compared with the server time.
/// </summary>
public interface IDeviceContext
{
    /// <summary>
    /// Header with the device timestamp. Required on POST, PUT, PATCH and DELETE. ISO 8601 with offset, for example
    /// <c>2026-12-16T10:30:00-05:00</c> or <c>2026-12-16T15:30:00.123Z</c>.
    /// </summary>
    const string TimestampHeader = "X-Device-Timestamp";

    /// <summary>
    /// Device timestamp of the request, with the offset the device sent. Null when there is no HTTP request or the
    /// header was not sent. Throws <c>BadRequestException</c> (<c>DEVICE_TIMESTAMP_INVALID</c>) when the header is
    /// not ISO 8601 with offset.
    /// </summary>
    DateTimeOffset? Timestamp { get; }
}
```

En `Application/Exceptions/ErrorCodes.cs`:

```csharp
public const string DeviceTimestampInvalid = "DEVICE_TIMESTAMP_INVALID";
```

En `Application/Resources/ApplicationMessages.resx`:

```xml
<data name="DeviceTimestampRequired" xml:space="preserve">
  <value>El header '{0}' es obligatorio.</value>
</data>
<data name="DeviceTimestampInvalid" xml:space="preserve">
  <value>El header '{0}' debe ser una fecha ISO 8601 con zona horaria, por ejemplo 2026-12-16T10:30:00-05:00.</value>
</data>
```

## 3. Infrastructure

`Infrastructure/Device/DeviceContext.cs`:

```csharp
using Application.Abstractions.Device;
using Application.Exceptions;
using Application.Resources;
using Microsoft.AspNetCore.Http;
using System.Globalization;

namespace Infrastructure.Device;

/// <summary>
/// Reads the device timestamp from the <see cref="IDeviceContext.TimestampHeader"/> header.
/// It is parsed once per request (scoped) and only when something needs it.
/// </summary>
internal sealed class DeviceContext( IHttpContextAccessor httpContextAccessor ) : IDeviceContext
{
    /// <summary>
    /// ISO 8601 with a required offset: <c>±hh:mm</c> or <c>Z</c>. Fractions of a second are optional. A value without
    /// offset is rejected because it does not say which instant the device meant.
    /// </summary>
    private static readonly string[] Formats =
    [
        "yyyy-MM-dd'T'HH:mm:ss.FFFFFFFzzz",
        "yyyy-MM-dd'T'HH:mm:ss.FFFFFFF'Z'",
    ];

    private readonly Lazy<DateTimeOffset?> _timestamp = new( () => Resolve( httpContextAccessor ) );

    public DateTimeOffset? Timestamp => _timestamp.Value;

    internal static bool TryParse( string? value, out DateTimeOffset timestamp ) =>
        DateTimeOffset.TryParseExact( value?.Trim(), Formats, CultureInfo.InvariantCulture, DateTimeStyles.AssumeUniversal, out timestamp );

    private static DateTimeOffset? Resolve( IHttpContextAccessor httpContextAccessor )
    {
        string? value = httpContextAccessor.HttpContext?.Request.Headers[IDeviceContext.TimestampHeader].FirstOrDefault();

        if (string.IsNullOrWhiteSpace( value ))
            return null;

        if (!TryParse( value, out DateTimeOffset timestamp ))
        {
            throw new BadRequestException(
                string.Format( CultureInfo.CurrentCulture, ApplicationMessages.DeviceTimestampInvalid, IDeviceContext.TimestampHeader ),
                ErrorCodes.DeviceTimestampInvalid );
        }

        return timestamp;
    }
}
```

`Infrastructure/Persistence/Interceptors/AuditableEntityInterceptor.cs`:

```csharp
using Application.Abstractions.Authentication;
using Application.Abstractions.Device;
using Application.Abstractions.Tenancy;
using Domain.Common;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.ChangeTracking;
using Microsoft.EntityFrameworkCore.Diagnostics;

namespace Infrastructure.Persistence.Interceptors;

/// <summary>
/// Before saving:
/// <list type="bullet">
/// <item>Inserts: sets the tenant of the request and the creation data.</item>
/// <item>Updates: sets the modification data and prevents changing the tenant.</item>
/// <item>Deletes: turns the physical delete into a soft delete (<c>Audit_Deleted</c> plus the modification data).</item>
/// </list>
/// This way no handler has to remember to fill the audit fields or the tenant. Each operation stores the server time
/// in UTC (<c>…Date</c>) and in the tenant local time (<c>…LocalDate</c>), and the device time (<c>…DeviceDate</c>).
/// </summary>
internal sealed class AuditableEntityInterceptor(
    ICurrentUser currentUser,
    ITenantContext tenantContext,
    IDeviceContext deviceContext,
    TimeProvider timeProvider ) : SaveChangesInterceptor
{
    private const string SystemUser = "system";

    public override InterceptionResult<int> SavingChanges( DbContextEventData eventData, InterceptionResult<int> result )
    {
        ApplyAuditRules( eventData.Context );
        return base.SavingChanges( eventData, result );
    }

    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData,
        InterceptionResult<int> result,
        CancellationToken cancellationToken = default )
    {
        ApplyAuditRules( eventData.Context );
        return base.SavingChangesAsync( eventData, result, cancellationToken );
    }

    internal void ApplyAuditRules( DbContext? context )
    {
        if (context is null)
            return;

        // Detect first the children removed from a collection so they are also marked as deleted.
        context.ChangeTracker.DetectChanges();

        List<EntityEntry<AuditableBaseEntity>> entries = context.ChangeTracker.Entries<AuditableBaseEntity>()
            .Where( entry => entry.State is EntityState.Added or EntityState.Modified or EntityState.Deleted )
            .ToList();

        // Without changes the device header is not even read.
        if (entries.Count == 0)
            return;

        DateTimeOffset instant = timeProvider.GetUtcNow();
        DateTime now = instant.UtcDateTime;
        DateTime localNow = tenantContext.ToLocalTime( instant );
        DateTimeOffset? deviceNow = deviceContext.Timestamp;
        string user = ResolveUser();

        foreach (EntityEntry<AuditableBaseEntity> entry in entries)
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Property( entity => entity.TenantId ).CurrentValue = tenantContext.TenantId;
                    entry.Property( entity => entity.Audit_CreationUser ).CurrentValue = user;
                    entry.Property( entity => entity.Audit_CreationDate ).CurrentValue = now;
                    entry.Property( entity => entity.Audit_CreationLocalDate ).CurrentValue = localNow;
                    entry.Property( entity => entity.Audit_CreationDeviceDate ).CurrentValue = deviceNow;
                    break;

                case EntityState.Modified:
                    entry.Property( entity => entity.TenantId ).IsModified = false;
                    SetModification( entry, user, now, localNow, deviceNow );
                    break;

                case EntityState.Deleted:
                    entry.State = EntityState.Modified;
                    entry.Property( entity => entity.TenantId ).IsModified = false;
                    entry.Property( entity => entity.Audit_Deleted ).CurrentValue = true;
                    // A delete is an update of the row: who and when go to the modification columns.
                    SetModification( entry, user, now, localNow, deviceNow );
                    break;
            }
        }
    }

    private static void SetModification( EntityEntry<AuditableBaseEntity> entry, string user, DateTime now, DateTime localNow, DateTimeOffset? deviceNow )
    {
        entry.Property( entity => entity.Audit_LastModificationUser ).CurrentValue = user;
        entry.Property( entity => entity.Audit_LastModificationDate ).CurrentValue = now;
        entry.Property( entity => entity.Audit_LastModificationLocalDate ).CurrentValue = localNow;
        entry.Property( entity => entity.Audit_LastModificationDeviceDate ).CurrentValue = deviceNow;
    }

    private string ResolveUser()
    {
        if (!currentUser.IsAuthenticated)
            return SystemUser;

        return currentUser.Email ?? currentUser.UserId.ToString( System.Globalization.CultureInfo.InvariantCulture );
    }
}
```

Registro en `Infrastructure/DependencyInjection.cs`:

```csharp
services.AddScoped<IDeviceContext, DeviceContext>();
services.AddScoped<AuditableEntityInterceptor>();
```

El interceptor se agrega solo al contexto de escritura (ver [database.md](database.md)).

## 4. API

`API/Filters/DeviceTimestampFilter.cs`:

```csharp
using Application.Abstractions.Device;
using Application.Exceptions;
using Application.Resources;
using Microsoft.AspNetCore.Mvc.Filters;
using System.Globalization;

namespace API.Filters;

/// <summary>
/// Requires the <see cref="IDeviceContext.TimestampHeader"/> header on every request that changes data (POST, PUT,
/// PATCH and DELETE), without exceptions. It runs before the handler, so nothing is stored without the device time. Registered for every controller in <c>Program.cs</c>.
/// </summary>
public sealed class DeviceTimestampFilter( IDeviceContext deviceContext ) : IActionFilter
{
    public static bool AppliesTo( string method ) =>
        HttpMethods.IsPost( method ) || HttpMethods.IsPut( method ) || HttpMethods.IsPatch( method ) || HttpMethods.IsDelete( method );

    public void OnActionExecuting( ActionExecutingContext context )
    {
        ArgumentNullException.ThrowIfNull( context );

        if (!AppliesTo( context.HttpContext.Request.Method ))
            return;

        // An invalid value throws inside the device context; a missing one is null.
        if (deviceContext.Timestamp is null)
        {
            throw new BadRequestException(
                string.Format( CultureInfo.CurrentCulture, ApplicationMessages.DeviceTimestampRequired, IDeviceContext.TimestampHeader ),
                ErrorCodes.DeviceTimestampInvalid );
        }
    }

    public void OnActionExecuted( ActionExecutedContext context )
    {
    }
}
```

`API/Transformers/DeviceTimestampTransformer.cs` (documenta el header en OpenAPI):

```csharp
using API.Filters;
using API.Resources;
using Application.Abstractions.Device;
using Microsoft.AspNetCore.OpenApi;
using Microsoft.OpenApi;

namespace API.Transformers;

/// <summary>
/// Documents the required <see cref="IDeviceContext.TimestampHeader"/> header on the operations that change data
/// (the same ones checked by <see cref="DeviceTimestampFilter"/>).
/// </summary>
public sealed class DeviceTimestampTransformer : IOpenApiOperationTransformer
{
    public Task TransformAsync(
        OpenApiOperation operation,
        OpenApiOperationTransformerContext context,
        CancellationToken cancellationToken )
    {
        string? method = context.Description.HttpMethod;

        if (method is null || !DeviceTimestampFilter.AppliesTo( method ))
            return Task.CompletedTask;

        operation.Parameters ??= [];
        operation.Parameters.Add( new OpenApiParameter
        {
            Name = IDeviceContext.TimestampHeader,
            In = ParameterLocation.Header,
            Required = true,
            Schema = new OpenApiSchema
            {
                Type = JsonSchemaType.String,
                Format = "date-time",
            },
            Description = ApiMessages.DeviceTimestampHeaderDescription,
        } );

        return Task.CompletedTask;
    }
}
```

En `API/Resources/ApiMessages.resx`:

```xml
<data name="DeviceTimestampHeaderDescription" xml:space="preserve">
  <value>Fecha y hora del dispositivo al momento de la operación, en ISO 8601 con offset (por ejemplo 2026-12-16T10:30:00-05:00).</value>
</data>
```

En `API/Program.cs`:

```csharp
builder.Services.AddControllers( options =>
    // POST, PUT, PATCH and DELETE require the device timestamp (stored in the audit columns).
    options.Filters.Add<DeviceTimestampFilter>() );

builder.Services.AddOpenApi( "v1", options => options.AddOperationTransformer<DeviceTimestampTransformer>() );
```

Si `AddControllers` o `AddOpenApi` ya existen, se agrega solo la línea del filtro o del transformer dentro de la llamada existente.

## 5. Migración para tablas que ya existen

Una migración `AddDeviceAudit`, con este bloque **por cada tabla auditable** (la lista sale de la ficha del repo):

```csharp
migrationBuilder.AddColumn<DateTime>(
    name: "Audit_CreationLocalDate", schema: "sample", table: "Tickets", type: "datetime2", nullable: true);
migrationBuilder.AddColumn<DateTimeOffset>(
    name: "Audit_CreationDeviceDate", schema: "sample", table: "Tickets", type: "datetimeoffset", nullable: true);
migrationBuilder.AddColumn<DateTime>(
    name: "Audit_LastModificationLocalDate", schema: "sample", table: "Tickets", type: "datetime2", nullable: true);
migrationBuilder.AddColumn<DateTimeOffset>(
    name: "Audit_LastModificationDeviceDate", schema: "sample", table: "Tickets", type: "datetimeoffset", nullable: true);
```

`Down` elimina las cuatro columnas con `DropColumn`. Las filas anteriores quedan en `NULL`: no se inventa una hora de dispositivo. Entrega y verificación: [migrations.md](migrations.md).

## 6. Tests

`FakeDeviceContext` está en [../reference/cross-cutting.md](../reference/cross-cutting.md) sección 4.

```csharp
using API.Filters;
using Application.Exceptions;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Abstractions;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Routing;
using UnitTests.Fakes;

namespace UnitTests.Api;

/// <summary>
/// The device timestamp is required on the requests that change data and ignored on the reads.
/// </summary>
[TestClass]
public sealed class DeviceTimestampFilterTests
{
    private static readonly DateTimeOffset DeviceNow = new( 2026, 12, 16, 10, 30, 0, TimeSpan.FromHours( -5 ) );

    [TestMethod]
    [DataRow( "POST" )]
    [DataRow( "PUT" )]
    [DataRow( "PATCH" )]
    [DataRow( "DELETE" )]
    public void WriteWithoutTheHeader_Returns400WithItsCode( string method )
    {
        DeviceTimestampFilter filter = new( new FakeDeviceContext() );

        BadRequestException exception = Assert.ThrowsExactly<BadRequestException>( () => filter.OnActionExecuting( NewContext( method ) ) );

        Assert.AreEqual( ErrorCodes.DeviceTimestampInvalid, exception.Code );
    }

    [TestMethod]
    [DataRow( "POST" )]
    [DataRow( "DELETE" )]
    public void WriteWithTheHeader_Continues( string method )
    {
        DeviceTimestampFilter filter = new( new FakeDeviceContext( DeviceNow ) );

        filter.OnActionExecuting( NewContext( method ) );
    }

    [TestMethod]
    [DataRow( "GET" )]
    [DataRow( "HEAD" )]
    [DataRow( "OPTIONS" )]
    public void ReadWithoutTheHeader_Continues( string method )
    {
        DeviceTimestampFilter filter = new( new FakeDeviceContext() );

        filter.OnActionExecuting( NewContext( method ) );
    }

    private static ActionExecutingContext NewContext( string method )
    {
        DefaultHttpContext httpContext = new();
        httpContext.Request.Method = method;

        return new ActionExecutingContext(
            new ActionContext( httpContext, new RouteData(), new ActionDescriptor() ),
            [],
            new Dictionary<string, object?>(),
            controller: new object() );
    }
}
```

```csharp
using Domain.Tickets;
using Infrastructure.Persistence.Contexts;
using Infrastructure.Persistence.Interceptors;
using Microsoft.EntityFrameworkCore;
using UnitTests.Fakes;

namespace UnitTests.Infrastructure;

[TestClass]
public sealed class AuditTests
{
    private const string FAKECONNECTION = "Server=unused;Database=unused;TrustServerCertificate=True";

    [TestMethod]
    public void ApplyAuditRules_Insert_StoresTheThreeDates()
    {
        DateTimeOffset serverNow = new( 2026, 3, 10, 13, 0, 0, TimeSpan.Zero );
        DateTimeOffset deviceNow = new( 2026, 3, 10, 7, 58, 0, TimeSpan.FromHours( -5 ) );

        FakeTenantContext tenant = new( tenantId: 2 );
        AuditableEntityInterceptor interceptor = new(
            new FakeCurrentUser(), tenant, new FakeDeviceContext( deviceNow ), new FixedTimeProvider( serverNow ) );

        using DbContextCommands context = new(
            new DbContextOptionsBuilder<DbContextCommands>().UseSqlServer( FAKECONNECTION ).Options, tenant );

        Ticket ticket = TestData.NewTicket();
        context.TicketCategories.Attach( ticket.TicketCategory );
        context.TicketStatuses.Attach( ticket.TicketStatus );
        context.Tickets.Add( ticket );

        interceptor.ApplyAuditRules( context );

        Assert.AreEqual( 2, ticket.TenantId );
        Assert.AreEqual( serverNow.UtcDateTime, ticket.Audit_CreationDate );
        Assert.AreEqual( new DateTime( 2026, 3, 10, 8, 0, 0, DateTimeKind.Unspecified ), ticket.Audit_CreationLocalDate );
        Assert.AreEqual( deviceNow, ticket.Audit_CreationDeviceDate );
        Assert.AreEqual( EntityState.Unchanged, context.Entry( ticket.TicketCategory ).State, "A catalog is never inserted." );
    }
}
```

## 7. Checklist

- [ ] El usuario aprobó el cambio de contrato y sabe qué clientes deben enviar el header.
- [ ] `API/API.http`: cada escritura envía `X-Device-Timestamp`.
- [ ] Ningún handler ni entidad asigna columnas `Audit_*`.
- [ ] Una lectura (`GET`) funciona sin el header.
- [ ] La hora del dispositivo solo se guarda: nunca decide una regla de negocio. Las reglas usan `TimeProvider`.
