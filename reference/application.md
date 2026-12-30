# Referencia — Application

Archivos 7 a 15 del blueprint. Ver la feature de ejemplo en [README.md](README.md).

## 7. DTOs — `Application/Features/Tickets/TicketDto.cs`

```csharp
using Application.Abstractions.Tenancy;
using Domain.Tickets;

namespace Application.Features.Tickets;

/// <summary>Created ticket, as returned by <c>POST /tickets</c>. Dates are tenant local time without offset.</summary>
public sealed record TicketDto(
    int TicketId,
    Guid ClientRequestId,
    TicketStatusDto Status,
    TicketCategoryDto Category,
    TicketPriority Priority,
    string Title,
    string Description,
    DateTime? DueAt,
    IReadOnlyList<TicketNoteDto> Notes,
    DateTime? CreatedAt );

public sealed record TicketStatusDto( string Code, string Name );

/// <summary>Ticket category, also used by <c>GET /ticket-categories</c>.</summary>
public sealed record TicketCategoryDto( int Id, string Code, string Name );

public sealed record TicketNoteDto( int Id, string Text );

internal static class TicketMappings
{
    /// <summary>Maps a ticket loaded with its category, status and notes.</summary>
    public static TicketDto ToDto( this Ticket ticket, ITenantContext tenant ) =>
        new(
            ticket.Id,
            ticket.ClientRequestId,
            new TicketStatusDto( ticket.TicketStatus.Code, ticket.TicketStatus.Name ),
            new TicketCategoryDto( ticket.TicketCategory.Id, ticket.TicketCategory.Code, ticket.TicketCategory.Name ),
            ticket.Priority,
            ticket.Title,
            ticket.Description,
            ticket.DueAt,
            ticket.Notes
                .OrderBy( note => note.Id )
                .Select( note => new TicketNoteDto( note.Id, note.Text ) )
                .ToList(),
            // The audit date is UTC (set by the infrastructure on save).
            ticket.Audit_CreationDate is { } createdUtc
                ? tenant.ToLocalTime( new DateTimeOffset( DateTime.SpecifyKind( createdUtc, DateTimeKind.Utc ) ) )
                : null );
}
```

## 8. Puerto de lectura — `Application/Features/Tickets/ITicketReadService.cs`

```csharp
using Application.Common.Pagination;
using Domain.Tickets;

namespace Application.Features.Tickets;

/// <summary>Read side of the ticket feature: read-only queries projected to DTO.</summary>
public interface ITicketReadService
{
    /// <summary>Active categories, ordered by name for the form selector.</summary>
    Task<IReadOnlyList<TicketCategoryDto>> GetActiveCategoriesAsync( CancellationToken cancellationToken = default );

    /// <summary>Tickets created by the user in the current tenant, newest first (creation date, then Id).</summary>
    Task<PagedResult<TicketSummary>> GetCreatedByAsync( int createdByUserId, int page, int pageSize, CancellationToken cancellationToken = default );
}

/// <summary>Ticket of the list, as read from the database.</summary>
public sealed record TicketSummary( int Id, TicketCategoryDto Category, TicketPriority Priority, string Title, string StatusCode );
```

## 9. Options — `Application/Features/Tickets/TicketOptions.cs`

```csharp
using System.ComponentModel.DataAnnotations;

namespace Application.Features.Tickets;

/// <summary>Settings of the ticket feature. Section <c>Ticket</c> of the appsettings (bound in Infrastructure).</summary>
/// <remarks>Not configurable (constants of <c>Domain.Tickets</c>): max 5 notes, max lengths.</remarks>
public sealed class TicketOptions
{
    public const string SECTIONNAME = "Ticket";

    /// <summary>Maximum days ahead for <c>dueAt</c>.</summary>
    [Range( 1, 90 )]
    public int MaxDueDays { get; set; } = 30;
}
```

## 10. Reglas de validación compartidas — `Application/Features/Tickets/TicketValidationRules.cs`

```csharp
using Application.Exceptions;
using Application.Resources;
using Domain.Tickets;
using FluentValidation;

namespace Application.Features.Tickets;

/// <summary>Error code and Spanish message shared by the validators of the ticket feature.</summary>
internal static class TicketValidationRules
{
    public static IRuleBuilderOptions<T, TProperty> AsValidationError<T, TProperty>( this IRuleBuilderOptions<T, TProperty> rule ) =>
        rule.WithErrorCode( ErrorCodes.ValidationError ).WithMessage( ApplicationMessages.TicketValidationFailed );

    public static IRuleBuilderOptions<T, TProperty> AsNotesInvalid<T, TProperty>( this IRuleBuilderOptions<T, TProperty> rule ) =>
        rule.WithErrorCode( TicketErrorCodes.NOTESINVALID ).WithMessage( ApplicationMessages.TicketNotesInvalid );
}
```

## 11. Command, resultado y handler — `Application/Features/Tickets/Commands/CreateTicket/CreateTicketCommand.cs`

```csharp
using Application.Abstractions.Authentication;
using Application.Abstractions.Messaging;
using Application.Abstractions.Tenancy;
using Application.Exceptions;
using Application.Resources;
using Domain.Abstractions;
using Domain.Common;
using Domain.Tickets;

namespace Application.Features.Tickets.Commands.CreateTicket;

/// <summary>
/// Creates a support ticket of the authenticated user. The user and the role come from the token, never from
/// the body.
/// </summary>
/// <remarks>The fields are nullable so that a missing value is a validation error (400) instead of a silent default.</remarks>
public sealed record CreateTicketCommand(
    Guid? ClientRequestId,
    int? TicketCategoryId,
    TicketPriority? Priority,
    string? Title,
    string? Description,
    DateTimeOffset? DueAt,
    IReadOnlyList<string?>? Notes ) : ICommand<CreateTicketResult>;

/// <summary>Created ticket and whether it was created now (201) or already existed for that ClientRequestId (200).</summary>
public sealed record CreateTicketResult( TicketDto Ticket, bool Created );

internal sealed class CreateTicketCommandHandler(
    ITicketRepository repository,
    IUnitOfWork unitOfWork,
    ICurrentUser currentUser,
    ITenantContext tenant )
    : ICommandHandler<CreateTicketCommand, CreateTicketResult>
{
    public async Task<CreateTicketResult> Handle( CreateTicketCommand request, CancellationToken cancellationToken )
    {
        EnsureAllowedRole( currentUser.Role );

        int userId = currentUser.UserId;
        Guid clientRequestId = request.ClientRequestId!.Value;

        try
        {
            // 1. Retry of a request already registered: answer with the existing ticket (the payload is not compared).
            Ticket? existing = await repository.GetByClientRequestIdAsync( userId, clientRequestId, cancellationToken ).ConfigureAwait( false );

            if (existing is not null)
                return new CreateTicketResult( existing.ToDto( tenant ), Created: false );

            // 2. Rules that need the database.
            TicketCategory category = await repository.GetActiveCategoryAsync( request.TicketCategoryId!.Value, cancellationToken ).ConfigureAwait( false )
                ?? throw new BadRequestException( ApplicationMessages.TicketCategoryInvalid, TicketErrorCodes.CATEGORYINVALID );

            TicketStatus open = await repository.GetStatusAsync( TicketStatusIds.OPEN, cancellationToken ).ConfigureAwait( false );

            // 3. The aggregate protects its invariants.
            Ticket ticket = Ticket.Create(
                clientRequestId,
                userId,
                category,
                open,
                request.Priority!.Value,
                request.Title!,
                request.Description!,
                request.DueAt is { } dueAt ? tenant.ToLocalTime( dueAt ) : null,
                [.. (request.Notes ?? []).Select( note => note! )] );

            // TODO(assignment): assign the ticket to an agent once the assignment rules exist.

            repository.Add( ticket );

            try
            {
                // 4. Single SaveChanges: the ticket and its notes are saved together or not at all.
                await unitOfWork.SaveChangesAsync( cancellationToken ).ConfigureAwait( false );
            }
            catch (ConflictException conflict)
            {
                // Race between two requests with the same ClientRequestId: the unique index let only one of them in.
                Ticket winner = await repository.GetByClientRequestIdAsync( userId, clientRequestId, cancellationToken ).ConfigureAwait( false )
                    ?? throw new OperationFailedException( ApplicationMessages.TicketCreateFailed, TicketErrorCodes.CREATEFAILED, conflict );

                return new CreateTicketResult( winner.ToDto( tenant ), Created: false );
            }

            return new CreateTicketResult( ticket.ToDto( tenant ), Created: true );
        }
        catch (Exception exception) when (exception is not (AppException or DomainException or OperationCanceledException))
        {
            // 5. The spec defines a 500 of its own: any unexpected error becomes TICKET_CREATE_FAILED.
            throw new OperationFailedException( ApplicationMessages.TicketCreateFailed, TicketErrorCodes.CREATEFAILED, exception );
        }
    }

    /// <summary>The policy <c>TicketCreate</c> already lets only these roles in; this is a second barrier.</summary>
    private static void EnsureAllowedRole( string? role )
    {
        if (role is not (AppRoles.ROLEA or AppRoles.ROLEB))
            throw new ForbiddenException();
    }
}
```

- Pasos del handler en orden y comentados: idempotencia, reglas con base de datos, agregado, un solo `SaveChangesAsync`, manejo de la carrera, error 500 propio.
- `TimeProvider` solo se inyecta si el handler usa la hora actual. Aquí no la usa: la valida el validador.

## 12. Validador — `Application/Features/Tickets/Commands/CreateTicket/CreateTicketCommandValidator.cs`

```csharp
using Application.Resources;
using Domain.Tickets;
using FluentValidation;
using Microsoft.Extensions.Options;

namespace Application.Features.Tickets.Commands.CreateTicket;

/// <summary>
/// Input rules of the ticket creation. The <c>code</c> of the 400 is the one of the first failed rule, so the rules
/// are declared in this order (agreed with the front end):
/// <list type="number">
/// <item><c>VALIDATION_ERROR</c>: required fields, lengths, <c>clientRequestId</c>, priority.</item>
/// <item><c>TICKET_DUE_DATE_INVALID</c>: <c>dueAt</c> not later than now, or beyond the max days.</item>
/// <item><c>TICKET_NOTES_INVALID</c>: more than 5 notes, or an empty or too long note.</item>
/// </list>
/// <c>TICKET_CATEGORY_INVALID</c> needs the database and is checked by the handler. All the failed fields go in <c>errors</c>.
/// </summary>
/// <remarks>Dates are compared as instants, so the offset sent by the device does not matter.</remarks>
internal sealed class CreateTicketCommandValidator : AbstractValidator<CreateTicketCommand>
{
    public CreateTicketCommandValidator( TimeProvider timeProvider, IOptions<TicketOptions> options )
    {
        ArgumentNullException.ThrowIfNull( timeProvider );
        ArgumentNullException.ThrowIfNull( options );

        TicketOptions settings = options.Value;

        // 1. VALIDATION_ERROR
        RuleFor( command => command.ClientRequestId )
            .Must( id => id is { } value && value != Guid.Empty ).AsValidationError();

        RuleFor( command => command.TicketCategoryId )
            .Must( id => id is > 0 ).AsValidationError();

        RuleFor( command => command.Priority )
            .Must( priority => priority is { } value && Enum.IsDefined( value ) ).AsValidationError();

        RuleFor( command => command.Title )
            .Must( title => !string.IsNullOrWhiteSpace( title ) && title.Trim().Length <= Ticket.TITLEMAXLENGTH ).AsValidationError();

        RuleFor( command => command.Description )
            .Must( description => !string.IsNullOrWhiteSpace( description ) && description.Trim().Length <= Ticket.DESCRIPTIONMAXLENGTH )
            .AsValidationError();

        // 2. TICKET_DUE_DATE_INVALID
        RuleFor( command => command.DueAt )
            .Must( dueAt => dueAt is null
                || (dueAt > timeProvider.GetUtcNow() && dueAt <= timeProvider.GetUtcNow().AddDays( settings.MaxDueDays )) )
            .WithErrorCode( TicketErrorCodes.DUEDATEINVALID )
            .WithMessage( ApplicationMessages.TicketDueDateInvalid );

        // 3. TICKET_NOTES_INVALID
        RuleFor( command => command.Notes )
            .Must( notes => notes is null || notes.Count <= TicketNote.MAXPERTICKET ).AsNotesInvalid();

        RuleForEach( command => command.Notes )
            .Must( note => TicketNote.IsValid( note ) ).AsNotesInvalid();
    }
}
```

- El comentario de la clase documenta el orden de precedencia de la spec.
- En FluentValidation, `WithErrorCode` y `WithMessage` aplican solo a la regla inmediatamente anterior.
- Las constantes salen del dominio (`Ticket.TITLEMAXLENGTH`, `TicketNote.IsValid`), nunca se repiten.

## 13 y 14. Queries — `Application/Features/Tickets/Queries/...`

Consulta sin entrada (catálogo):

```csharp
using Application.Abstractions.Messaging;

namespace Application.Features.Tickets.Queries.GetTicketCategories;

/// <summary>Active ticket categories for the form.</summary>
public sealed record GetTicketCategoriesQuery : IQuery<IReadOnlyList<TicketCategoryDto>>;

internal sealed class GetTicketCategoriesQueryHandler( ITicketReadService readService )
    : IQueryHandler<GetTicketCategoriesQuery, IReadOnlyList<TicketCategoryDto>>
{
    public Task<IReadOnlyList<TicketCategoryDto>> Handle( GetTicketCategoriesQuery request, CancellationToken cancellationToken ) =>
        readService.GetActiveCategoriesAsync( cancellationToken );
}
```

```csharp
using FluentValidation;

namespace Application.Features.Tickets.Queries.GetTicketCategories;

/// <summary>The query has no input. Kept to follow the convention (every request has a validator).</summary>
internal sealed class GetTicketCategoriesQueryValidator : AbstractValidator<GetTicketCategoriesQuery>
{
}
```

Consulta paginada del usuario:

```csharp
using Application.Abstractions.Authentication;
using Application.Abstractions.Messaging;
using Application.Common.Pagination;

namespace Application.Features.Tickets.Queries.GetMyTickets;

/// <summary>Tickets created by the authenticated user, newest first, paged. The user comes from the token.</summary>
public sealed record GetMyTicketsQuery : PagedQuery<TicketSummary>;

internal sealed class GetMyTicketsQueryHandler( ITicketReadService readService, ICurrentUser currentUser )
    : IQueryHandler<GetMyTicketsQuery, PagedResult<TicketSummary>>
{
    public Task<PagedResult<TicketSummary>> Handle( GetMyTicketsQuery request, CancellationToken cancellationToken ) =>
        readService.GetCreatedByAsync( currentUser.UserId, request.Page, request.PageSize, cancellationToken );
}
```

```csharp
using Application.Common.Pagination;
using FluentValidation;

namespace Application.Features.Tickets.Queries.GetMyTickets;

/// <summary>Only the paging: <c>page</c> and <c>pageSize</c> greater than or equal to 1 (400 VALIDATION_ERROR).</summary>
internal sealed class GetMyTicketsQueryValidator : AbstractValidator<GetMyTicketsQuery>
{
    public GetMyTicketsQueryValidator()
    {
        RuleFor( query => query.Page ).ValidPage();

        RuleFor( query => query.PageSize ).ValidPageSize();
    }
}
```

## 15. Mensajes — `Application/Resources/ApplicationMessages.resx`

Fragmento a agregar. Los textos se copian exactos de la sección de errores de la spec:

```xml
<data name="TicketValidationFailed" xml:space="preserve">
  <value>Los datos enviados no son válidos.</value>
</data>
<data name="TicketDueDateInvalid" xml:space="preserve">
  <value>La fecha límite debe ser futura y estar dentro del plazo permitido.</value>
</data>
<data name="TicketNotesInvalid" xml:space="preserve">
  <value>Puedes agregar hasta cinco notas de máximo 500 caracteres.</value>
</data>
<data name="TicketCategoryInvalid" xml:space="preserve">
  <value>Selecciona una categoría válida.</value>
</data>
<data name="TicketCreateFailed" xml:space="preserve">
  <value>No se pudo crear el ticket. Vuelve a intentarlo.</value>
</data>
```
