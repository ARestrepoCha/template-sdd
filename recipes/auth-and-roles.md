# Receta — Autenticación, usuario actual y roles

**Los roles los da el usuario al empezar** ([../process/00-intake.md](../process/00-intake.md)). `Role A` y `Role B` son marcadores. MUST NOT suponerse un rol ni usarse uno de ejemplo en código real.

## 1. Agregar una política por rol (caso normal)

La mayoría de las features solo necesitan esto.

1. `Application/Abstractions/Authentication/AppRoles.cs`: una constante por rol, con el **valor exacto** del claim, incluidas mayúsculas, tildes y espacios.

```csharp
namespace Application.Abstractions.Authentication;

/// <summary>
/// Values of the claim <c>role</c> issued by the identity service (one role per user).
/// They are claim values (contract with the identity service), not user-facing messages.
/// The API uses them in the authorization policies and the handlers to derive the profile of the user.
/// </summary>
public static class AppRoles
{
    public const string ROLEA = "Role A";
    public const string ROLEB = "Role B";
}
```

2. `API/Authorization/AuthorizationPolicies.cs`: una política por capacidad (`TicketCreate`), no por rol.

```csharp
namespace API.Authorization;

/// <summary>Authorization policies of the API. The role values are in <c>Application.Abstractions.Authentication.AppRoles</c>.</summary>
public static class AuthorizationPolicies
{
    /// <summary>
    /// Create and read own tickets: roles A and B.
    /// </summary>
    public const string TICKETCREATE = "TicketCreate";
}
```

3. Registro dentro de `AddAuthorizationBuilder()`:

```csharp
.AddPolicy( AuthorizationPolicies.TICKETCREATE, policy => policy
    .RequireAuthenticatedUser()
    .RequireRole( AppRoles.ROLEA, AppRoles.ROLEB ) )
```

4. Controller: `[Authorize( Policy = AuthorizationPolicies.TICKETCREATE )]`.

Si unas acciones las hace un rol y otras otro, hay una política por acción.

## 2. Alcance de datos

El rol dice **qué puede hacer**; el alcance, **sobre qué registros**.

| Alcance | Cómo se implementa | Registro ajeno |
|---|---|---|
| Propios | Filtro por `ICurrentUser.UserId` en el repositorio y el read service | 404 |
| Del equipo | Consulta que valida la relación. La fuente de esa relación la define la spec | 404 |
| Todos los del tenant | Solo el filtro global | — |

## 3. Usuario actual

`Application/Abstractions/Authentication/ICurrentUser.cs`:

```csharp
namespace Application.Abstractions.Authentication;

/// <summary>
/// Authenticated user of the current request, taken from the token.
/// It is the only valid source of the user to operate on their own data:
/// commands and queries never receive the user Id in the request.
/// </summary>
public interface ICurrentUser
{
    bool IsAuthenticated { get; }

    /// <summary>
    /// User Id (claim <c>nameid</c>). It is the Id of the user in the identity service.
    /// Throws <c>UnauthorizedException</c> (401) if there is no valid user.
    /// </summary>
    int UserId { get; }

    string? Email { get; }

    /// <summary>
    /// Role of the user (claim <c>role</c>, one role per user), for example <c>Role A</c>.
    /// Null if the token has none.
    /// </summary>
    string? Role { get; }
}
```

`Infrastructure/Authentication/CurrentUser.cs`:

```csharp
using Application.Abstractions.Authentication;
using Application.Exceptions;
using Application.Resources;
using Microsoft.AspNetCore.Http;
using System.Security.Claims;

namespace Infrastructure.Authentication;

/// <summary>
/// Reads the authenticated user from the claims of the token of the current request.
/// </summary>
internal sealed class CurrentUser( IHttpContextAccessor httpContextAccessor ) : ICurrentUser
{
    /// <summary>
    /// User Id issued by the identity service: claim "nameid" of the JWT, which JwtBearer maps to
    /// <see cref="ClaimTypes.NameIdentifier"/>. It is the Id of the user in the identity service.
    /// </summary>
    private const string UserIdClaim = ClaimTypes.NameIdentifier;

    private ClaimsPrincipal? Principal => httpContextAccessor.HttpContext?.User;

    public bool IsAuthenticated => Principal?.Identity?.IsAuthenticated == true;

    public int UserId
    {
        get
        {
            if (!IsAuthenticated)
                throw new UnauthorizedException();

            string? value = Principal!.FindFirst( UserIdClaim )?.Value;

            if (!int.TryParse( value, out int userId ) || userId <= 0)
                throw new UnauthorizedException( ApplicationMessages.TokenUserIdInvalid );

            return userId;
        }
    }

    public string? Email => Principal?.FindFirst( ClaimTypes.Email )?.Value;

    /// <summary>Claim "role" of the JWT, which JwtBearer maps to <see cref="ClaimTypes.Role"/>.</summary>
    public string? Role => Principal?.FindFirst( ClaimTypes.Role )?.Value;
}
```

Registro: `services.AddHttpContextAccessor();` y `services.AddScoped<ICurrentUser, CurrentUser>();`

## 4. Validar el JWT (solo si el repo no lo hace)

Paquete: `Microsoft.AspNetCore.Authentication.JwtBearer` 10.0.10 (MIT), en API.

`API/Configuration/JwtSettings.cs`:

```csharp
namespace API.Configuration;

/// <summary>
/// Parameters to validate the tokens issued by the identity service. Section <c>JWTSettings</c>
/// (the real values come from Key Vault).
/// </summary>
public sealed class JwtSettings
{
    public const string SectionName = "JWTSettings";

    public string Key { get; set; } = string.Empty;

    public string Issuer { get; set; } = string.Empty;

    public string Audience { get; set; } = string.Empty;

    public bool IsConfigured =>
        !string.IsNullOrWhiteSpace( Key ) && !string.IsNullOrWhiteSpace( Issuer ) && !string.IsNullOrWhiteSpace( Audience );
}
```

`API/Extensions/AuthenticationExtensions.cs`:

```csharp
using API.Authorization;
using API.Configuration;
using Application.Abstractions.Authentication;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.IdentityModel.Tokens;
using System.Text;

namespace API.Extensions;

public static class AuthenticationExtensions
{
    /// <summary>
    /// JWT Bearer authentication against the tokens of the identity service: validates signature, issuer, audience and lifetime.
    /// Every microservice validates the token by itself.
    /// </summary>
    /// <remarks>
    /// <para>
    /// The default inbound claim mapping is kept on purpose: "nameid" becomes <c>ClaimTypes.NameIdentifier</c>
    /// (read by <c>CurrentUser</c>) and "role" becomes <c>ClaimTypes.Role</c> (used by <c>RequireRole</c>).
    /// </para>
    /// <para>
    /// In Development, if <c>JWTSettings</c> is not configured, the settings generated by <c>dotnet user-jwts</c>
    /// (section <c>Authentication:Schemes:Bearer</c>) are used to test without the identity service.
    /// Outside Development, <c>JWTSettings</c> is required.
    /// </para>
    /// </remarks>
    public static IServiceCollection AddJwtAuthentication( this IServiceCollection services, IConfiguration configuration, IHostEnvironment environment )
    {
        JwtSettings settings = new();
        configuration.GetSection( JwtSettings.SectionName ).Bind( settings );

        if (!settings.IsConfigured && !environment.IsDevelopment())
            throw new InvalidOperationException( $"Missing configuration '{JwtSettings.SectionName}' (Key, Issuer and Audience)." );

        services
            .AddAuthentication( JwtBearerDefaults.AuthenticationScheme )
            .AddJwtBearer( options =>
            {
                if (!settings.IsConfigured)
                    return; // Development with dotnet user-jwts.

                options.TokenValidationParameters = new TokenValidationParameters
                {
                    // The key must be read with the same encoding the issuer signs with.
                    IssuerSigningKey = new SymmetricSecurityKey( Encoding.ASCII.GetBytes( settings.Key ) ),
                    ValidateIssuerSigningKey = true,
                    ValidIssuer = settings.Issuer,
                    ValidateIssuer = true,
                    ValidAudience = settings.Audience,
                    ValidateAudience = true,
                    ValidateLifetime = true,
                    ClockSkew = TimeSpan.FromMinutes( 1 ),
                };
            } );

        services.AddAuthorizationBuilder()
            // Every endpoint requires an authenticated user unless it says otherwise.
            .SetFallbackPolicy( new AuthorizationPolicyBuilder()
                .RequireAuthenticatedUser()
                .Build() )
            .AddPolicy( AuthorizationPolicies.TICKETCREATE, policy => policy
                .RequireAuthenticatedUser()
                .RequireRole( AppRoles.ROLEA, AppRoles.ROLEB ) );

        return services;
    }
}
```

En `API/Program.cs`:

```csharp
builder.Services.AddJwtAuthentication( builder.Configuration, builder.Environment );

app.UseAuthentication();
app.UseAuthorization();
```

`JWTSettings:Key` es un secreto. `Issuer` y `Audience` cambian por ambiente.

Token local para probar: `dotnet user-jwts create --project API --claim "nameid=1001" --role "<rol>"`.

## 5. Checklist

- [ ] Los valores de los roles los dio el usuario.
- [ ] Hay prueba de 401 (sin token) y 403 (otro rol).
- [ ] Un registro ajeno responde 404.
- [ ] Ningún request recibe el Id del usuario autenticado.
