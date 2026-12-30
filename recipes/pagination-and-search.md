# Receta — Listas paginadas y búsqueda

## 1. Piezas

`Application/Common/Pagination/PagedQuery.cs`:

```csharp
using Application.Abstractions.Messaging;

namespace Application.Common.Pagination;

/// <summary>Default values and limits shared by every paged query.</summary>
public static class PaginationDefaults
{
    public const int PAGE = 1;

    public const int PAGESIZE = 10;

    public const int SEARCHMAXLENGTH = 100;
}

/// <summary>
/// Base of the paged queries: <c>page</c> and <c>pageSize</c> come from the query string. A feature query inherits it
/// (<c>sealed record GetXQuery : PagedQuery&lt;XDto&gt;</c>), adds its own filters and validates the paging with
/// <see cref="PaginationRules"/>.
/// </summary>
/// <typeparam name="TItem">Item of the page.</typeparam>
public abstract record PagedQuery<TItem> : IQuery<PagedResult<TItem>>
{
    /// <summary>Page number, starting at 1.</summary>
    public int Page { get; init; } = PaginationDefaults.PAGE;

    /// <summary>Items per page. The front end decides the value.</summary>
    public int PageSize { get; init; } = PaginationDefaults.PAGESIZE;
}

/// <summary>
/// Paged query with a free-text search. Each feature decides which fields <see cref="Search"/> looks into
/// (for example the description or the type name).
/// </summary>
public abstract record SearchablePagedQuery<TItem> : PagedQuery<TItem>
{
    /// <summary>Optional text to search. Null or blank means no search.</summary>
    public string? Search { get; init; }
}
```

`Application/Common/Pagination/PagedResult.cs`:

```csharp
namespace Application.Common.Pagination;

/// <summary>One page of results plus the totals the front end needs to keep loading (infinite scroll or pages).</summary>
/// <param name="Items">Items of the page. Empty when the page is beyond the last one.</param>
/// <param name="Page">Requested page, starting at 1.</param>
/// <param name="PageSize">Requested page size.</param>
/// <param name="TotalCount">Total items matching the query, across all pages.</param>
public sealed record PagedResult<T>( IReadOnlyList<T> Items, int Page, int PageSize, int TotalCount )
{
    public int TotalPages => TotalCount == 0 ? 0 : (int)Math.Ceiling( TotalCount / (double)PageSize );

    public bool HasNextPage => Page < TotalPages;

    /// <summary>Same page with every item converted (for example, from a read model to the response DTO).</summary>
    public PagedResult<TResult> Map<TResult>( Func<T, TResult> selector ) =>
        new( [.. Items.Select( selector )], Page, PageSize, TotalCount );
}
```

`Application/Common/Pagination/PaginationRules.cs`:

```csharp
using Application.Exceptions;
using Application.Resources;
using FluentValidation;
using System.Globalization;

namespace Application.Common.Pagination;

/// <summary>
/// Validation rules of <see cref="PagedQuery{TItem}"/> and <see cref="SearchablePagedQuery{TItem}"/>, reused by the
/// validator of each paged query:
/// <code>
/// RuleFor( query => query.Page ).ValidPage();
/// RuleFor( query => query.PageSize ).ValidPageSize();
/// RuleFor( query => query.Search ).ValidSearch();   // only searchable queries
/// </code>
/// </summary>
/// <remarks>There is no upper limit for the page size for now: the front end decides it.</remarks>
internal static class PaginationRules
{
    public static IRuleBuilderOptions<T, int> ValidPage<T>( this IRuleBuilder<T, int> rule ) =>
        rule.GreaterThanOrEqualTo( 1 )
            .WithErrorCode( ErrorCodes.ValidationError )
            .WithMessage( ApplicationMessages.PageInvalid );

    public static IRuleBuilderOptions<T, int> ValidPageSize<T>( this IRuleBuilder<T, int> rule ) =>
        rule.GreaterThanOrEqualTo( 1 )
            .WithErrorCode( ErrorCodes.ValidationError )
            .WithMessage( ApplicationMessages.PageSizeInvalid );

    public static IRuleBuilderOptions<T, string?> ValidSearch<T>( this IRuleBuilder<T, string?> rule ) =>
        rule.MaximumLength( PaginationDefaults.SEARCHMAXLENGTH )
            .WithErrorCode( ErrorCodes.ValidationError )
            .WithMessage( string.Format( CultureInfo.CurrentCulture, ApplicationMessages.SearchTooLong, PaginationDefaults.SEARCHMAXLENGTH ) );
}
```

`Infrastructure/Persistence/Queries/PaginationExtensions.cs`:

```csharp
using Application.Common.Pagination;
using Microsoft.EntityFrameworkCore;

namespace Infrastructure.Persistence.Queries;

/// <summary>Paging over EF queries, shared by every read service.</summary>
internal static class PaginationExtensions
{
    /// <summary>
    /// Counts the query and reads one page of it. The query must already be ordered by a unique key (for example
    /// <c>StartAt, Id</c>) so that the pages do not overlap or skip items.
    /// </summary>
    /// <remarks>A page beyond the last one returns no items without reading them.</remarks>
    public static async Task<PagedResult<T>> ToPagedResultAsync<T>(
        this IQueryable<T> query,
        int page,
        int pageSize,
        CancellationToken cancellationToken = default )
    {
        int totalCount = await query.CountAsync( cancellationToken ).ConfigureAwait( false );

        // long: a huge page number must not overflow the offset.
        long skip = (long)(page - 1) * pageSize;

        if (skip >= totalCount)
            return new PagedResult<T>( [], page, pageSize, totalCount );

        List<T> items = await query
            .Skip( (int)skip )
            .Take( pageSize )
            .ToListAsync( cancellationToken )
            .ConfigureAwait( false );

        return new PagedResult<T>( items, page, pageSize, totalCount );
    }
}
```

Mensajes en `ApplicationMessages.resx`:

```xml
<data name="PageInvalid" xml:space="preserve">
  <value>La página debe ser mayor o igual a 1.</value>
</data>
<data name="PageSizeInvalid" xml:space="preserve">
  <value>El tamaño de página debe ser mayor o igual a 1.</value>
</data>
<data name="SearchTooLong" xml:space="preserve">
  <value>La búsqueda no puede tener más de {0} caracteres.</value>
</data>
```

## 2. Uso

Lista simple: `GetMyTicketsQuery` en [../reference/application.md](../reference/application.md) secciones 13 y 14.

Con búsqueda, la query hereda de `SearchablePagedQuery<T>`, su validador agrega `RuleFor( query => query.Search ).ValidSearch();` y el read service filtra solo si hay texto:

```csharp
if (!string.IsNullOrWhiteSpace( search ))
{
    string text = search.Trim();
    tickets = tickets.Where( ticket => ticket.Title.Contains( text ) || ticket.TicketCategory.Name.Contains( text ) );
}
```

- `Contains` se traduce con parámetros: no hay inyección SQL. Que distinga mayúsculas o tildes depende de la intercalación de la base.
- El orden MUST terminar en una columna única (`Id`). Sin desempate, una página puede repetir u omitir filas.
- La spec define en qué campos se busca y qué se responde sin resultados (200 con lista vacía).

## 3. Checklist

- [ ] La consulta tiene un índice que cubre el filtro y el orden.
- [ ] Hay test de página 1, última página y página fuera de rango.
