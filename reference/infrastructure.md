# Referencia — Infrastructure

Archivos 16 a 22 del blueprint. Ver la feature de ejemplo en [README.md](README.md).

## 16. Configuraciones EF — `Infrastructure/Persistence/Configurations/`

Agregado:

```csharp
using Domain.Tickets;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace Infrastructure.Persistence.Configurations;

internal sealed class TicketConfiguration : IEntityTypeConfiguration<Ticket>
{
    public const string CLIENTREQUESTINDEXNAME = "UX_Tickets_CreatedBy_ClientRequestId";

    public void Configure( EntityTypeBuilder<Ticket> builder )
    {
        builder.ToTable( "Tickets" );
        builder.ConfigureAuditableEntity();

        builder.Property( ticket => ticket.Title ).HasMaxLength( Ticket.TITLEMAXLENGTH ).IsRequired();
        builder.Property( ticket => ticket.Description ).HasMaxLength( Ticket.DESCRIPTIONMAXLENGTH ).IsRequired();

        // CreatedByUserId and AssignedToUserId are external references: no FK and no navigation.
        // Idempotent retries: one ticket per (creator, ClientRequestId). Soft-deleted rows do not count.
        builder.HasIndex( ticket => new { ticket.CreatedByUserId, ticket.ClientRequestId } )
            .IsUnique()
            .HasFilter( "[Audit_Deleted] = 0" )
            .HasDatabaseName( CLIENTREQUESTINDEXNAME );

        // Tickets of a user, newest first.
        builder.HasIndex( ticket => new { ticket.CreatedByUserId, ticket.Audit_CreationDate } );

        builder.HasOne( ticket => ticket.TicketCategory )
            .WithMany()
            .HasForeignKey( ticket => ticket.TicketCategoryId )
            .OnDelete( DeleteBehavior.Restrict );

        builder.HasOne( ticket => ticket.TicketStatus )
            .WithMany()
            .HasForeignKey( ticket => ticket.TicketStatusId )
            .OnDelete( DeleteBehavior.Restrict );

        builder.HasMany( ticket => ticket.Notes )
            .WithOne( note => note.Ticket )
            .HasForeignKey( note => note.TicketId )
            .OnDelete( DeleteBehavior.Cascade );

        // The collection is exposed read-only; EF fills the private field.
        builder.Navigation( ticket => ticket.Notes ).UsePropertyAccessMode( PropertyAccessMode.Field );
    }
}
```

Entidad hija:

```csharp
using Domain.Tickets;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace Infrastructure.Persistence.Configurations;

internal sealed class TicketNoteConfiguration : IEntityTypeConfiguration<TicketNote>
{
    public void Configure( EntityTypeBuilder<TicketNote> builder )
    {
        builder.ToTable( "TicketNotes" );
        builder.ConfigureAuditableEntity();

        builder.Property( note => note.Text ).HasMaxLength( TicketNote.TEXTMAXLENGTH ).IsRequired();

        // The FK index (TicketId) is created by convention.
    }
}
```

Catálogo (uno por catálogo):

```csharp
using Domain.Tickets;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace Infrastructure.Persistence.Configurations;

/// <summary>
/// Global catalog (no tenant). The values are seeded inside the <c>CreateTickets</c> migration with fixed Ids
/// (<see cref="TicketCategoryIds"/>), never with HasData nor from Program.
/// </summary>
internal sealed class TicketCategoryConfiguration : IEntityTypeConfiguration<TicketCategory>
{
    public void Configure( EntityTypeBuilder<TicketCategory> builder )
    {
        builder.ToTable( "TicketCategories" );
        builder.ConfigureCatalogEntity();
    }
}
```

```csharp
using Domain.Tickets;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace Infrastructure.Persistence.Configurations;

/// <summary>Global catalog (no tenant). Fixed Ids in <see cref="TicketStatusIds"/>.</summary>
internal sealed class TicketStatusConfiguration : IEntityTypeConfiguration<TicketStatus>
{
    public void Configure( EntityTypeBuilder<TicketStatus> builder )
    {
        builder.ToTable( "TicketStatuses" );
        builder.ConfigureCatalogEntity();
    }
}
```

- Tablas en plural. Longitudes desde las constantes del dominio.
- Un índice único filtrado por `[Audit_Deleted] = 0` por cada regla de unicidad.
- Una restricción `CHECK` cuando la base puede proteger una regla: `table.HasCheckConstraint( "CK_<Tabla>_<Regla>", "<sql>" )` dentro de `ToTable`.
- Nunca una navegación hacia tablas de otra historia de usuario: arrastraría esas tablas a la migración.

## 17. Queries compartidas — `Infrastructure/Persistence/Queries/TicketQueries.cs`

```csharp
using Domain.Tickets;

namespace Infrastructure.Persistence.Queries;

/// <summary>Ticket criteria shared by the repository, the read service and the tests.</summary>
internal static class TicketQueries
{
    /// <summary>Ticket of the creator with that ClientRequestId. The global filters (tenant, soft delete) apply.</summary>
    public static IQueryable<Ticket> ByClientRequestId( this IQueryable<Ticket> tickets, int createdByUserId, Guid clientRequestId ) =>
        tickets.Where( ticket => ticket.CreatedByUserId == createdByUserId && ticket.ClientRequestId == clientRequestId );

    /// <summary>Active categories in alphabetical order by name.</summary>
    public static IQueryable<TicketCategory> ActiveOrderedByName( this IQueryable<TicketCategory> categories ) =>
        categories
            .Where( category => category.IsActive )
            .OrderBy( category => category.Name );
}
```

- Un criterio que se repite o que un test debe verificar vive aquí, no dentro del repositorio o el read service. Así el test de persistencia prueba la misma consulta que usa el código (`ToQueryString()`).
- `IgnoreQueryFilters()` solo con una razón de la spec, documentada en el plan (`research.md`), y manteniendo explícita la condición de borrado lógico.

## 18. Repositorio — `Infrastructure/Persistence/Repositories/TicketRepository.cs`

```csharp
using Domain.Tickets;
using Infrastructure.Persistence.Contexts;
using Infrastructure.Persistence.Queries;
using Microsoft.EntityFrameworkCore;

namespace Infrastructure.Persistence.Repositories;

/// <summary>Write repository of the aggregate over <see cref="DbContextCommands"/> (change tracking).</summary>
internal sealed class TicketRepository( DbContextCommands context ) : ITicketRepository
{
    public Task<Ticket?> GetByClientRequestIdAsync( int createdByUserId, Guid clientRequestId, CancellationToken cancellationToken = default ) =>
        context.Tickets
            .ByClientRequestId( createdByUserId, clientRequestId )
            .Include( ticket => ticket.TicketCategory )
            .Include( ticket => ticket.TicketStatus )
            .Include( ticket => ticket.Notes )
            .AsSplitQuery()
            .FirstOrDefaultAsync( cancellationToken );

    public Task<TicketCategory?> GetActiveCategoryAsync( int ticketCategoryId, CancellationToken cancellationToken = default ) =>
        context.TicketCategories.FirstOrDefaultAsync( category => category.Id == ticketCategoryId && category.IsActive, cancellationToken );

    public async Task<TicketStatus> GetStatusAsync( int ticketStatusId, CancellationToken cancellationToken = default ) =>
        await context.TicketStatuses.FindAsync( [ticketStatusId], cancellationToken ).ConfigureAwait( false )
            ?? throw new InvalidOperationException( $"TicketStatus {ticketStatusId} is missing: check the seed of the CreateTickets migration." );

    public void Add( Ticket ticket ) => context.Tickets.Add( ticket );
}
```

## 19. Read service — `Infrastructure/Persistence/ReadServices/TicketReadService.cs`

```csharp
using Application.Common.Pagination;
using Application.Features.Tickets;
using Infrastructure.Persistence.Contexts;
using Infrastructure.Persistence.Queries;
using Microsoft.EntityFrameworkCore;

namespace Infrastructure.Persistence.ReadServices;

/// <summary>Read side of the feature: queries over <see cref="DbContextQuery"/> (NoTracking) projected to DTO.</summary>
internal sealed class TicketReadService( DbContextQuery context ) : ITicketReadService
{
    public async Task<IReadOnlyList<TicketCategoryDto>> GetActiveCategoriesAsync( CancellationToken cancellationToken = default ) =>
        await context.TicketCategories
            .AsNoTracking()
            .ActiveOrderedByName()
            .Select( category => new TicketCategoryDto( category.Id, category.Code, category.Name ) )
            .ToListAsync( cancellationToken )
            .ConfigureAwait( false );

    public Task<PagedResult<TicketSummary>> GetCreatedByAsync( int createdByUserId, int page, int pageSize, CancellationToken cancellationToken = default ) =>
        context.Tickets
            .AsNoTracking()
            .Where( ticket => ticket.CreatedByUserId == createdByUserId )
            // Order by a unique key before paging, so pages never overlap or skip items.
            .OrderByDescending( ticket => ticket.Audit_CreationDate )
            .ThenByDescending( ticket => ticket.Id )
            .Select( ticket => new TicketSummary(
                ticket.Id,
                new TicketCategoryDto( ticket.TicketCategory.Id, ticket.TicketCategory.Code, ticket.TicketCategory.Name ),
                ticket.Priority,
                ticket.Title,
                ticket.TicketStatus.Code ) )
            .ToPagedResultAsync( page, pageSize, cancellationToken );
}
```

## 20. `DbSet` — `Infrastructure/Persistence/Contexts/AppDbContext.cs`

Fragmento a agregar en la clase base del modelo (junto a los `DbSet` existentes):

```csharp
public DbSet<Ticket> Tickets => Set<Ticket>();

public DbSet<TicketNote> TicketNotes => Set<TicketNote>();

public DbSet<TicketCategory> TicketCategories => Set<TicketCategory>();

public DbSet<TicketStatus> TicketStatuses => Set<TicketStatus>();
```

Y el `using Domain.Tickets;` al inicio del archivo.

## 21. Registro — `Infrastructure/DependencyInjection.cs`

Fragmentos a agregar:

```csharp
// En el método que registra la persistencia, junto a los otros repositorios y read services:
services.AddScoped<ITicketRepository, TicketRepository>();
services.AddScoped<ITicketReadService, TicketReadService>();

// En el método que registra las options de las features:
services.AddOptions<TicketOptions>()
    .Bind( configuration.GetSection( TicketOptions.SECTIONNAME ) )
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

## 22. Migración — `Infrastructure/Persistence/Migrations/<fecha>_CreateTickets.cs`

La herramienta escribe la migración **completa** (`Up`, `Down`, índices, FK, seeds). `dotnet ef migrations add` genera el `.Designer.cs` y el snapshot.
El ejemplo completo de `CreateTickets`, cómo se escribe desde `data-model.md` y los pasos del usuario están en [../recipes/migrations.md](../recipes/migrations.md).

- Crea solo las tablas de la historia de usuario (aquí: `TicketCategories`, `TicketStatuses`, `Tickets`, `TicketNotes`).
- Los seeds van con `InsertData` e Ids fijos iguales a `TicketCategoryIds` y `TicketStatusIds`. No hay `HasData` en ninguna configuración.
