# Receta — Base de datos: esquema, conexiones, contextos y migraciones al arrancar

**Norma** (constitution C-08): la base puede ser compartida. Cada servicio tiene su **esquema** y su **tabla de historial**.

## 1. Paquetes

| Paquete | Versión verificada | Licencia | Proyecto |
|---|---|---|---|
| `Microsoft.EntityFrameworkCore.SqlServer` | 10.0.10 | MIT | Infrastructure |
| `Microsoft.EntityFrameworkCore.Tools` | 10.0.10 | MIT | API |
| `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore` | 10.0.10 | MIT | Infrastructure |

## 2. Esquema y tabla de historial

`Infrastructure/Persistence/SqlServerSetup.cs`:

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Infrastructure;

namespace Infrastructure.Persistence;

/// <summary>
/// SQL Server settings shared by the runtime contexts, the startup migrator and the EF design-time tools,
/// so all of them write the migration history to the same table.
/// </summary>
internal static class SqlServerSetup
{
    /// <summary>
    /// Migration history of this microservice. The database is shared by every microservice: with the default
    /// table (__EFMigrationsHistory) each service would see the migrations of the others as unknown.
    /// </summary>
    public const string MigrationsHistoryTable = "__EFMigrationsHistory_Sample";

    /// <summary>
    /// Schema of the migration history. Set on purpose: without it EF puts the history in the default schema of the
    /// model (<see cref="Schema"/>), and the migrations already applied in dbo would look pending.
    /// </summary>
    public const string MigrationsHistorySchema = "dbo";

    /// <summary>
    /// Schema of every table of this microservice (default schema of the model). The database is shared, so the
    /// schema says which service owns each table. A new table needs nothing: it inherits this schema.
    /// </summary>
    public const string Schema = "sample";

    public static DbContextOptionsBuilder<TContext> UseSampleSqlServer<TContext>( this DbContextOptionsBuilder<TContext> options, string connectionString )
        where TContext : DbContext
    {
        ArgumentNullException.ThrowIfNull( options );
        options.UseSqlServer( connectionString, Configure );
        return options;
    }

    public static DbContextOptionsBuilder UseSampleSqlServer( this DbContextOptionsBuilder options, string connectionString )
    {
        ArgumentNullException.ThrowIfNull( options );
        return options.UseSqlServer( connectionString, Configure );
    }

    private static void Configure( SqlServerDbContextOptionsBuilder sqlServer ) =>
        sqlServer
            .MigrationsHistoryTable( MigrationsHistoryTable, MigrationsHistorySchema );
}
```

- El modelo toma el esquema con `HasDefaultSchema( SqlServerSetup.Schema )`: ninguna configuración escribe `schema`.
- Si el repo **no** tiene esquema y ya tiene tablas en `dbo`, adoptarlo mueve tablas. Es una migración propia, aprobada por el usuario. MUST NOT mezclarse con una feature.

## 3. Cadenas de conexión

`Infrastructure/Persistence/DatabaseConnection.cs`:

```csharp
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.Configuration;

namespace Infrastructure.Persistence;

/// <summary>
/// Resolves the SQL Server connection strings of the microservice. The connection strings are secrets (Key Vault);
/// the section <c>Database</c> holds the per-environment settings that are not secret.
/// </summary>
/// <remarks>
/// Two environments can share the server and the secret and use different databases: the one that sets
/// <c>Database:Catalog</c> replaces the <c>Initial Catalog</c> of the secret. Without that key the connection string is
/// used as it is.
/// </remarks>
public static class DatabaseConnection
{
    public const string SECTIONNAME = "Database";

    /// <summary>Database that replaces the <c>Initial Catalog</c> of the connection strings. Empty: not replaced.</summary>
    public const string CATALOGKEY = SECTIONNAME + ":Catalog";

    /// <summary>When true, the API applies the pending migrations on start (see <see cref="DatabaseMigrator"/>).</summary>
    public const string APPLYMIGRATIONSONSTARTUPKEY = SECTIONNAME + ":ApplyMigrationsOnStartup";

    /// <summary>Primary connection string with the catalog of the environment. Throws when it is not configured.</summary>
    public static string Primary( IConfiguration configuration ) =>
        Optional( configuration, DependencyInjection.DATABASECONNECTIONNAME )
            ?? throw new InvalidOperationException( $"Missing connection string 'ConnectionStrings:{DependencyInjection.DATABASECONNECTIONNAME}'." );

    /// <summary>Read replica with the catalog of the environment; the primary one when there is no replica (for example, locally).</summary>
    public static string ReadOnly( IConfiguration configuration ) =>
        Optional( configuration, DependencyInjection.READONLYDATABASECONNECTIONNAME ) ?? Primary( configuration );

    /// <summary>The connection string with <paramref name="catalog"/> as <c>Initial Catalog</c>; unchanged when the catalog is empty.</summary>
    internal static string WithCatalog( string connectionString, string? catalog ) =>
        string.IsNullOrWhiteSpace( catalog )
            ? connectionString
            : new SqlConnectionStringBuilder( connectionString ) { InitialCatalog = catalog.Trim() }.ConnectionString;

    // appsettings.json declares the keys with empty values: empty counts as not configured.
    private static string? Optional( IConfiguration configuration, string name )
    {
        string? configured = configuration.GetConnectionString( name );

        return string.IsNullOrWhiteSpace( configured ) ? null : WithCatalog( configured, configuration[CATALOGKEY] );
    }
}
```

| Llave | Tipo | Uso |
|---|---|---|
| `ConnectionStrings:MainDb` | Secreto | Base principal. Obligatoria |
| `ConnectionStrings:MainDbReadOnly` | Secreto | Réplica de lectura. Vacía: se usa la principal |
| `Database:Catalog` | Configuración | Reemplaza el `Initial Catalog` del secreto en ese ambiente |
| `Database:ApplyMigrationsOnStartup` | Configuración | `false` por defecto |

En `appsettings.json` las cadenas van vacías.

## 4. Contextos

`Infrastructure/Persistence/Contexts/AppDbContext.cs` (modelo común):

```csharp
using Application.Abstractions.Tenancy;
using Domain.Common;
using Domain.Tickets;
using Microsoft.EntityFrameworkCore;
using System.Reflection;

namespace Infrastructure.Persistence.Contexts;

/// <summary>
/// Model shared by the write and the read contexts. Both inherit from here, so they always have
/// the same tables, configurations and global filters.
/// </summary>
/// <remarks>
/// EF discovers entities through the DbSets and the navigations: every new DbSet, navigation or
/// configuration adds its table to the next migration. Tables are created per user story.
/// </remarks>
public abstract class AppDbContext( DbContextOptions options, ITenantContext tenantContext ) : DbContext( options )
{
    public DbSet<Ticket> Tickets => Set<Ticket>();

    public DbSet<TicketNote> TicketNotes => Set<TicketNote>();

    public DbSet<TicketCategory> TicketCategories => Set<TicketCategory>();

    public DbSet<TicketStatus> TicketStatuses => Set<TicketStatus>();

    /// <summary>
    /// Tenant used by the global filter. EF evaluates it on every query with the current context instance.
    /// </summary>
    internal int CurrentTenantId => tenantContext.TenantId;

    protected override void OnModelCreating( ModelBuilder modelBuilder )
    {
        // Every table of this microservice lives in its own schema (see SqlServerSetup.Schema).
        modelBuilder.HasDefaultSchema( SqlServerSetup.Schema );

        modelBuilder.ApplyConfigurationsFromAssembly( typeof( AppDbContext ).Assembly );

        MethodInfo applyFilter = typeof( AppDbContext )
            .GetMethod( nameof( ApplyTenantAndSoftDeleteFilter ), BindingFlags.Instance | BindingFlags.NonPublic )!;

        // Global catalogs (CatalogEntity) have no tenant: the filter only applies to auditable entities.
        foreach (var entityType in modelBuilder.Model.GetEntityTypes()
                     .Where( type => typeof( AuditableBaseEntity ).IsAssignableFrom( type.ClrType ) ))
        {
            applyFilter.MakeGenericMethod( entityType.ClrType ).Invoke( this, [modelBuilder] );
        }
    }

    /// <summary>
    /// Global filter: only non-deleted rows of the tenant of the request.
    /// To query outside these filters use <c>IgnoreQueryFilters()</c> explicitly.
    /// </summary>
    private void ApplyTenantAndSoftDeleteFilter<TEntity>( ModelBuilder modelBuilder )
        where TEntity : AuditableBaseEntity
    {
        modelBuilder.Entity<TEntity>()
            .HasQueryFilter( entity => !entity.Audit_Deleted && entity.TenantId == CurrentTenantId );
    }
}
```

`Infrastructure/Persistence/Contexts/DbContextCommands.cs`:

```csharp
using Application.Abstractions.Tenancy;
using Application.Exceptions;
using Application.Resources;
using Domain.Abstractions;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;

namespace Infrastructure.Persistence.Contexts;

/// <summary>
/// Write context with change tracking. It is the only owner of the migrations and implements
/// <see cref="IUnitOfWork"/>: one SaveChanges per use case, in a single transaction.
/// </summary>
public sealed class DbContextCommands( DbContextOptions<DbContextCommands> options, ITenantContext tenantContext )
    : AppDbContext( options, tenantContext ), IUnitOfWork
{
    private const int UNIQUEINDEXVIOLATION = 2601;
    private const int UNIQUECONSTRAINTVIOLATION = 2627;

    public override async Task<int> SaveChangesAsync( CancellationToken cancellationToken = default )
    {
        try
        {
            return await base.SaveChangesAsync( cancellationToken ).ConfigureAwait( false );
        }
        catch (DbUpdateException exception) when (exception.InnerException is SqlException { Number: UNIQUEINDEXVIOLATION or UNIQUECONSTRAINTVIOLATION })
        {
            // Backs up the uniqueness checks of the handlers against concurrent requests.
            // Handlers that need a specific message catch this exception and throw their own.
            throw new ConflictException( ApplicationMessages.DuplicateRecord );
        }
    }
}
```

`Infrastructure/Persistence/Contexts/DbContextQuery.cs`:

```csharp
using Application.Abstractions.Tenancy;
using Microsoft.EntityFrameworkCore;

namespace Infrastructure.Persistence.Contexts;

/// <summary>
/// Read-only context (NoTracking). It can point to a read replica
/// (<c>ConnectionStrings:MainDbReadOnly</c>). Only the read services of the queries use it;
/// it is never used to read data that will be modified afterwards.
/// </summary>
public sealed class DbContextQuery( DbContextOptions<DbContextQuery> options, ITenantContext tenantContext )
    : AppDbContext( options, tenantContext )
{
    public override int SaveChanges( bool acceptAllChangesOnSuccess ) =>
        throw new InvalidOperationException( "DbContextQuery is read-only." );

    public override Task<int> SaveChangesAsync( bool acceptAllChangesOnSuccess, CancellationToken cancellationToken = default ) =>
        throw new InvalidOperationException( "DbContextQuery is read-only." );
}
```

Registro en `Infrastructure/DependencyInjection.cs`:

```csharp
private static IServiceCollection AddPersistence( this IServiceCollection services, IConfiguration configuration )
{
    // Both with the catalog of the environment (Database:Catalog). Without a read replica the queries use the primary.
    string connection = DatabaseConnection.Primary( configuration );
    string readOnlyConnection = DatabaseConnection.ReadOnly( configuration );

    services.AddScoped<AuditableEntityInterceptor>();

    services.AddDbContext<DbContextCommands>( ( serviceProvider, options ) =>
        options.UseSampleSqlServer( connection )
               .AddInterceptors( serviceProvider.GetRequiredService<AuditableEntityInterceptor>() ) );

    services.AddDbContext<DbContextQuery>( options =>
        options.UseSampleSqlServer( readOnlyConnection )
               .UseQueryTrackingBehavior( QueryTrackingBehavior.NoTracking ) );

    services.AddScoped<IUnitOfWork>( serviceProvider => serviceProvider.GetRequiredService<DbContextCommands>() );

    services.AddScoped<IResourceLock, SqlResourceLock>();
    services.AddScoped<ITicketRepository, TicketRepository>();
    services.AddScoped<ITicketReadService, TicketReadService>();

    services.AddHealthChecks()
        .AddDbContextCheck<DbContextCommands>( "database", tags: ["ready"] );

    return services;
}
```

## 5. Migraciones al arrancar (opcional, apagadas por defecto)

Se usan solo en los ambientes donde nadie puede correr `dotnet ef database update`.

`Infrastructure/Persistence/DatabaseMigrator.cs`:

```csharp
using Infrastructure.Persistence.Contexts;
using Infrastructure.Tenancy;
using Microsoft.EntityFrameworkCore;

namespace Infrastructure.Persistence;

/// <summary>
/// Applies the pending migrations. Used by the API on start when <c>Database:ApplyMigrationsOnStartup</c> is true.
/// Otherwise they are applied by hand with <c>dotnet ef database update</c>.
/// </summary>
public static class DatabaseMigrator
{
    public static async Task MigrateAsync( string connectionString, CancellationToken cancellationToken = default )
    {
        await using DbContextCommands context = CreateContext( connectionString );
        await context.Database.MigrateAsync( cancellationToken ).ConfigureAwait( false );
    }

    internal static DbContextCommands CreateContext( string connectionString )
    {
        DbContextOptions<DbContextCommands> options = new DbContextOptionsBuilder<DbContextCommands>()
            .UseSampleSqlServer( connectionString )
            .Options;

        return new DbContextCommands( options, new NoTenantContext() );
    }
}
```

`API/Extensions/DatabaseMigrationExtension.cs`:

```csharp
using Infrastructure.Persistence;

namespace API.Extensions;

public static partial class DatabaseMigrationExtension
{
    /// <summary>
    /// Applies the pending migrations before the API starts listening, only when
    /// <c>Database:ApplyMigrationsOnStartup</c> is true. Otherwise they are applied by hand
    /// (<c>dotnet ef database update</c>).
    /// </summary>
    /// <remarks>
    /// A failure stops the start on purpose: an API running against an outdated schema fails later in any endpoint and
    /// hides the cause. EF Core takes a migration lock in SQL Server, so two instances starting together do not collide.
    /// The database user needs DDL permissions on the catalog, and the catalog must already exist.
    /// </remarks>
    public static async Task ApplyDatabaseMigrationsIfEnabledAsync( this WebApplication app )
    {
        ArgumentNullException.ThrowIfNull( app );

        if (!app.Configuration.GetValue<bool>( DatabaseConnection.APPLYMIGRATIONSONSTARTUPKEY ))
            return;

        ILogger logger = app.Services.GetRequiredService<ILoggerFactory>().CreateLogger( typeof( DatabaseMigrationExtension ) );

        try
        {
            LogStarting( logger );
            await DatabaseMigrator.MigrateAsync( DatabaseConnection.Primary( app.Configuration ), app.Lifetime.ApplicationStopping ).ConfigureAwait( false );
            LogCompleted( logger );
        }
        catch (Exception exception)
        {
            LogFailed( logger, exception );
            throw;
        }
    }

    [LoggerMessage( Level = LogLevel.Information, Message = "Applying database migrations on start" )]
    private static partial void LogStarting( ILogger logger );

    [LoggerMessage( Level = LogLevel.Information, Message = "Database migrations applied" )]
    private static partial void LogCompleted( ILogger logger );

    [LoggerMessage( Level = LogLevel.Critical, Message = "Applying the database migrations failed: the API does not start" )]
    private static partial void LogFailed( ILogger logger, Exception exception );
}
```

En `API/Program.cs`, después de `builder.Build()`:

```csharp
// Only where Database:ApplyMigrationsOnStartup is true. A failure stops the start.
await app.ApplyDatabaseMigrationsIfEnabledAsync();
```

- La bandera MUST ser `false` en `appsettings.json`. Encenderla en un ambiente es decisión del usuario.
- El usuario de la base necesita permisos DDL, y la base debe existir.

## 6. Checklist

- [ ] Ningún `appsettings*.json` tiene una cadena de conexión real.
- [ ] `dotnet ef migrations script` muestra las tablas en el esquema del servicio.
- [ ] La tabla de historial es la propia, no `__EFMigrationsHistory`.
