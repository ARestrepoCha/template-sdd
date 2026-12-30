# Referencia — API

Archivos 23 a 26 del blueprint. Ver la feature de ejemplo en [README.md](README.md).

## 23. Controller — `API/Controllers/v1/TicketsController.cs`

```csharp
using API.Authorization;
using Application.Abstractions.Messaging;
using Application.Common.Pagination;
using Application.Features.Tickets;
using Application.Features.Tickets.Commands.CreateTicket;
using Application.Features.Tickets.Queries.GetMyTickets;
using Asp.Versioning;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace API.Controllers.v1;

/// <summary>Support tickets of the authenticated user. The user and the role always come from the token.</summary>
/// <remarks>Only translates HTTP to commands/queries, without logic.</remarks>
[ApiController]
[ApiVersion( "1.0" )]
[Route( "api/v{version:apiVersion}/tickets" )]
[Produces( "application/json" )]
[Authorize( Policy = AuthorizationPolicies.TICKETCREATE )]
public sealed class TicketsController( ISender sender ) : ControllerBase
{
    /// <summary>Creates a ticket. A retry with the same <c>clientRequestId</c> returns the existing ticket.</summary>
    /// <response code="201">Ticket created.</response>
    /// <response code="200">Retry: the ticket already existed for that <c>clientRequestId</c>.</response>
    /// <response code="400">DEVICE_TIMESTAMP_INVALID, VALIDATION_ERROR, TICKET_DUE_DATE_INVALID, TICKET_NOTES_INVALID or TICKET_CATEGORY_INVALID.</response>
    /// <response code="500">TICKET_CREATE_FAILED. Nothing is persisted.</response>
    [HttpPost]
    [ProducesResponseType<TicketDto>( StatusCodes.Status201Created )]
    [ProducesResponseType<TicketDto>( StatusCodes.Status200OK )]
    [ProducesResponseType<ValidationProblemDetails>( StatusCodes.Status400BadRequest )]
    [ProducesResponseType( StatusCodes.Status401Unauthorized )]
    [ProducesResponseType( StatusCodes.Status403Forbidden )]
    [ProducesResponseType<ProblemDetails>( StatusCodes.Status500InternalServerError )]
    public async Task<ActionResult<TicketDto>> Create( CreateTicketCommand command, CancellationToken cancellationToken )
    {
        CreateTicketResult result = await sender.Send( command, cancellationToken );

        return result.Created
            ? StatusCode( StatusCodes.Status201Created, result.Ticket )
            : Ok( result.Ticket );
    }

    /// <summary>Tickets created by the authenticated user, newest first.</summary>
    /// <response code="200">Page of tickets. An empty page when there are no more.</response>
    /// <response code="400">VALIDATION_ERROR: <c>page</c> or <c>pageSize</c> lower than 1.</response>
    [HttpGet]
    [ProducesResponseType<PagedResult<TicketSummary>>( StatusCodes.Status200OK )]
    [ProducesResponseType<ValidationProblemDetails>( StatusCodes.Status400BadRequest )]
    [ProducesResponseType( StatusCodes.Status401Unauthorized )]
    [ProducesResponseType( StatusCodes.Status403Forbidden )]
    public async Task<ActionResult<PagedResult<TicketSummary>>> GetMine( [FromQuery] GetMyTicketsQuery query, CancellationToken cancellationToken ) =>
        Ok( await sender.Send( query, cancellationToken ) );
}
```

Un controller por recurso. El header `X-Device-Timestamp` lo exige un filtro global: el controller no lo menciona, salvo en la lista de errores.
 El catálogo tiene el suyo (`TicketCategoriesController`, ruta `api/v{version:apiVersion}/ticket-categories`, un `[HttpGet]` que envía `GetTicketCategoriesQuery`).

- `sealed`, `[ApiController]`, `[ApiVersion]`, ruta versionada en kebab-case plural, `[Produces]`, política. Lo exigen los tests de arquitectura.
- El constructor solo recibe `ISender`. Sin lógica.
- Un `<response>` y un `[ProducesResponseType]` por cada código HTTP del contrato, con los códigos de error en el texto.

## 24. Política — `API/Authorization/AuthorizationPolicies.cs` y su registro

```csharp
namespace API.Authorization;

/// <summary>Authorization policies of the API. The role values are in <c>Application.Abstractions.Authentication.AppRoles</c>.</summary>
public static class AuthorizationPolicies
{
    /// <summary>Create and read own tickets: roles A and B.</summary>
    public const string TICKETCREATE = "TicketCreate";
}
```

Fragmento a agregar en `API/Extensions/AuthenticationExtensions.cs`, dentro de `AddAuthorizationBuilder()`:

```csharp
.AddPolicy( AuthorizationPolicies.TICKETCREATE, policy => policy
    .RequireAuthenticatedUser()
    .RequireRole( AppRoles.ROLEA, AppRoles.ROLEB ) )
```

## 25. Requests de ejemplo — `API/API.http`

Fragmento a agregar, un request por caso de la verificación manual:

```http
# Every write (POST, PUT, PATCH, DELETE) must send X-Device-Timestamp (ISO 8601 with offset).

### Ticket categories (200, ordered by name)
GET {{host}}/api/v1/ticket-categories
Authorization: Bearer {{token}}
X-Tenant: T1

### Create a ticket (201). Run it again: 200 with the same ticket.
POST {{host}}/api/v1/tickets
Authorization: Bearer {{token}}
X-Tenant: T1
X-Device-Timestamp: 2026-03-10T08:00:00-05:00
Content-Type: application/json

{
  "clientRequestId": "{{clientRequestId}}",
  "ticketCategoryId": 1,
  "priority": "HIGH",
  "title": "Pantalla rota",
  "description": "La pantalla del portátil no enciende.",
  "dueAt": null,
  "notes": ["Equipo asignado en la sede norte."]
}

### Category that does not exist (400 TICKET_CATEGORY_INVALID)
POST {{host}}/api/v1/tickets
Authorization: Bearer {{token}}
X-Tenant: T1
X-Device-Timestamp: 2026-03-10T08:00:00-05:00
Content-Type: application/json

{
  "clientRequestId": "{{$guid}}",
  "ticketCategoryId": 99,
  "priority": "LOW",
  "title": "Prueba",
  "description": "Categoría inexistente."
}
```

## 26. Configuración — `API/appsettings.json`

Fragmento a agregar (valores por defecto, sin secretos):

```json
"Ticket": {
  "MaxDueDays": 30
}
```
