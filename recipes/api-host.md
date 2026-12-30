# Receta — Host de la API: observabilidad, health checks, CORS, versionado, OpenAPI y errores

Normalmente ya existe. Se usa cuando la ficha del repo dice que falta una pieza.

## 1. Observabilidad y health checks

| Paquete | Versión verificada |
|---|---|
| `OpenTelemetry.Extensions.Hosting` | 1.16.0 |
| `OpenTelemetry.Exporter.OpenTelemetryProtocol` | 1.16.0 |
| `OpenTelemetry.Instrumentation.AspNetCore`, `.Http`, `.Runtime` | 1.16.0 |
| `Azure.Monitor.OpenTelemetry.AspNetCore` | 1.5.0 |

`API/Extensions/ObservabilityExtensions.cs`:

```csharp
using Azure.Monitor.OpenTelemetry.AspNetCore;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.Extensions.Diagnostics.HealthChecks;
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

namespace API.Extensions;

/// <summary>
/// Logging, traces, metrics and health checks of the API.
/// </summary>
public static class ObservabilityExtensions
{
    private const string LIVETAG = "live";

    /// <summary>
    /// OpenTelemetry (logs, metrics and traces) and the liveness health check.
    /// Exports to an OTLP collector when <c>OTEL_EXPORTER_OTLP_ENDPOINT</c> is set and to Application Insights
    /// when <c>APPLICATIONINSIGHTS_CONNECTION_STRING</c> or <c>AzureMonitor:ConnectionString</c> is set (the latter comes
    /// from the Key Vault secret <c>AzureMonitor--ConnectionString</c>); without either, the telemetry stays in process.
    /// </summary>
    public static WebApplicationBuilder AddObservability( this WebApplicationBuilder builder )
    {
        builder.Logging.AddOpenTelemetry( logging =>
        {
            logging.IncludeFormattedMessage = true;
            logging.IncludeScopes = true;
        } );

        builder.Services.AddOpenTelemetry()
            .WithMetrics( metrics => metrics
                .AddAspNetCoreInstrumentation()
                .AddHttpClientInstrumentation()
                .AddRuntimeInstrumentation() )
            .WithTracing( tracing => tracing
                .AddAspNetCoreInstrumentation()
                .AddHttpClientInstrumentation() );

        if (!string.IsNullOrWhiteSpace( builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"] ))
            builder.Services.AddOpenTelemetry().UseOtlpExporter();

        if (!string.IsNullOrWhiteSpace( builder.Configuration["APPLICATIONINSIGHTS_CONNECTION_STRING"] )
            || !string.IsNullOrWhiteSpace( builder.Configuration["AzureMonitor:ConnectionString"] ))
            builder.Services.AddOpenTelemetry().UseAzureMonitor();

        // The process answers: it does not depend on external services.
        builder.Services.AddHealthChecks()
            .AddCheck( "self", () => HealthCheckResult.Healthy(), [LIVETAG] );

        return builder;
    }

    /// <summary>
    /// Health endpoints, exposed in every environment and without authentication so the orchestrator can use them.
    /// The response only says Healthy/Degraded/Unhealthy, without internal details.
    /// </summary>
    public static WebApplication MapHealthEndpoints( this WebApplication app )
    {
        // Ready to receive traffic: every check passes (includes the database).
        app.MapHealthChecks( "/health" ).AllowAnonymous();

        // Process alive: only the checks tagged "live".
        app.MapHealthChecks( "/alive", new HealthCheckOptions
        {
            Predicate = registration => registration.Tags.Contains( LIVETAG ),
        } ).AllowAnonymous();

        return app;
    }
}
```

- Los logs usan `[LoggerMessage]`, en inglés, sin datos personales ni secretos.
- `AzureMonitor:ConnectionString` se guarda como secreto.

## 2. CORS y versionado

`API/Extensions/ServiceExtensions.cs` (paquetes `Asp.Versioning.Mvc` y `Asp.Versioning.Mvc.ApiExplorer` 10.0.0):

```csharp
using Asp.Versioning;

namespace API.Extensions;

public static class ServiceExtensions
{
    public const string CorsPolicyName = "CorsPolicy";

    public static void AddApiVersioningExtension( this IServiceCollection services )
    {
        services.AddApiVersioning( config =>
        {
            config.DefaultApiVersion = new ApiVersion( 1, 0 );
            config.AssumeDefaultVersionWhenUnspecified = true;
            config.ReportApiVersions = true;
        } ).AddApiExplorer( options =>
        {
            options.GroupNameFormat = "'v'VVV";
            options.SubstituteApiVersionInUrl = true;
        } );
    }

    public static void AddAllowedOrigins( this IServiceCollection services, IConfiguration configuration )
    {
        var allowedOrigins = configuration.GetSection( "AllowedOrigins" ).Get<string[]>();
        if (allowedOrigins == null || allowedOrigins.Length == 0)
            throw new InvalidOperationException( "The 'AllowedOrigins' setting is required and cannot be empty." );

        services.AddCors( options =>
        {
            options.AddPolicy( CorsPolicyName,
                policy =>
                {
                    policy.WithOrigins( allowedOrigins )
                       .AllowAnyHeader()
                       .AllowAnyMethod()
                       .AllowCredentials();
                } );
        } );
    }
}
```

`AllowedOrigins` cambia por ambiente. MUST NOT usarse `*`: la política permite credenciales.

## 3. Errores como ProblemDetails

`API/ExceptionHandling/GlobalExceptionHandler.cs`:

```csharp
using API.Resources;
using Application.Exceptions;
using Domain.Common;
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

namespace API.ExceptionHandling;

/// <summary>
/// Translates the exceptions to ProblemDetails (RFC 9457) with the right HTTP status.
/// </summary>
/// <remarks>
/// Contract of every error response:
/// <list type="bullet">
/// <item><c>title</c>: user-facing message in Spanish (from the resource files). The front end can show it as is.</item>
/// <item><c>code</c>: stable error code (for example <c>TICKET_CATEGORY_INVALID</c>). The front end decides with it.</item>
/// <item>Extra members of <see cref="AppException.Extensions"/>, and <c>errors</c> on validation.</item>
/// </list>
/// 5xx errors are logged as Error and never expose internal details to the client.
/// </remarks>
internal sealed partial class GlobalExceptionHandler(
    IProblemDetailsService problemDetailsService,
    ILogger<GlobalExceptionHandler> logger ) : IExceptionHandler
{
    private const int ClientClosedRequest = 499;

    public async ValueTask<bool> TryHandleAsync( HttpContext httpContext, Exception exception, CancellationToken cancellationToken )
    {
        if (exception is OperationCanceledException && httpContext.RequestAborted.IsCancellationRequested)
        {
            httpContext.Response.StatusCode = ClientClosedRequest;
            return true;
        }

        ProblemDetails problem = exception switch
        {
            ValidationException validation => new ValidationProblemDetails( validation.Errors.ToDictionary() )
            {
                Status = StatusCodes.Status400BadRequest,
                Title = validation.Message,
            },
            BadRequestException => Problem( StatusCodes.Status400BadRequest, exception.Message ),
            UnauthorizedException => Problem( StatusCodes.Status401Unauthorized, exception.Message ),
            ForbiddenException => Problem( StatusCodes.Status403Forbidden, exception.Message ),
            NotFoundException => Problem( StatusCodes.Status404NotFound, exception.Message ),
            ConflictException => Problem( StatusCodes.Status409Conflict, exception.Message ),
            BusinessRuleException => Problem( StatusCodes.Status422UnprocessableEntity, exception.Message ),
            DomainException => Problem( StatusCodes.Status422UnprocessableEntity, exception.Message ),
            // The message of these two is technical: the user sees a generic one.
            ExternalServiceException => Problem( StatusCodes.Status502BadGateway, ApiMessages.ExternalServiceError ),
            OperationFailedException => Problem( StatusCodes.Status500InternalServerError, exception.Message ),
            _ => Problem( StatusCodes.Status500InternalServerError, ApiMessages.InternalError ),
        };

        problem.Extensions[ProblemDetailsDefaults.CodeExtension] = exception switch
        {
            AppException app => app.Code,
            DomainException domain => domain.Code,
            _ => ErrorCodes.InternalError,
        };

        if (exception is AppException { Extensions.Count: > 0 } withExtensions)
        {
            foreach ((string key, object? value) in withExtensions.Extensions)
                problem.Extensions[key] = value;
        }

        if (problem.Status >= StatusCodes.Status500InternalServerError)
            LogServerError( exception, httpContext.Request.Method, httpContext.Request.Path );
        else
            LogClientError( exception.GetType().Name, problem.Status, exception.Message );

        httpContext.Response.StatusCode = problem.Status ?? StatusCodes.Status500InternalServerError;

        return await problemDetailsService.TryWriteAsync( new ProblemDetailsContext
        {
            HttpContext = httpContext,
            ProblemDetails = problem,
            Exception = exception,
        } ).ConfigureAwait( false );
    }

    private static ProblemDetails Problem( int status, string title ) =>
        new() { Status = status, Title = title };

    [LoggerMessage( Level = LogLevel.Error, Message = "Unhandled error on {Method} {Path}" )]
    private partial void LogServerError( Exception exception, string method, string path );

    [LoggerMessage( Level = LogLevel.Information, Message = "{ExceptionType} -> {StatusCode}: {Detail}" )]
    private partial void LogClientError( string exceptionType, int? statusCode, string detail );
}
```

`API/ExceptionHandling/ProblemDetailsDefaults.cs`:

```csharp
using API.Resources;
using Application.Exceptions;
using Microsoft.AspNetCore.Http;

namespace API.ExceptionHandling;

/// <summary>
/// Default title (Spanish, from <see cref="ApiMessages"/>) and default <c>code</c> by HTTP status, for the
/// ProblemDetails that do not come from an application exception (status code pages such as the 401/403 of
/// the authorization middleware, model binding errors, unexpected errors).
/// </summary>
internal static class ProblemDetailsDefaults
{
    public const string CodeExtension = "code";
    public const string TraceIdExtension = "traceId";

    public static string TitleFor( int status ) => status switch
    {
        StatusCodes.Status400BadRequest => ApiMessages.BadRequest,
        StatusCodes.Status401Unauthorized => ApiMessages.Unauthorized,
        StatusCodes.Status403Forbidden => ApiMessages.Forbidden,
        StatusCodes.Status404NotFound => ApiMessages.NotFound,
        StatusCodes.Status405MethodNotAllowed => ApiMessages.MethodNotAllowed,
        StatusCodes.Status409Conflict => ApiMessages.Conflict,
        StatusCodes.Status415UnsupportedMediaType => ApiMessages.UnsupportedMediaType,
        StatusCodes.Status422UnprocessableEntity => ApiMessages.UnprocessableEntity,
        StatusCodes.Status502BadGateway => ApiMessages.ExternalServiceError,
        >= StatusCodes.Status500InternalServerError => ApiMessages.InternalError,
        _ => ApiMessages.GenericError,
    };

    public static string CodeFor( int status, bool isValidationProblem ) => status switch
    {
        StatusCodes.Status400BadRequest when isValidationProblem => ErrorCodes.ValidationError,
        StatusCodes.Status400BadRequest => ErrorCodes.BadRequest,
        StatusCodes.Status401Unauthorized => ErrorCodes.Unauthorized,
        StatusCodes.Status403Forbidden => ErrorCodes.Forbidden,
        StatusCodes.Status404NotFound => ErrorCodes.NotFound,
        StatusCodes.Status409Conflict => ErrorCodes.Conflict,
        StatusCodes.Status422UnprocessableEntity => ErrorCodes.BusinessRuleViolation,
        StatusCodes.Status502BadGateway => ErrorCodes.ExternalServiceError,
        >= StatusCodes.Status500InternalServerError => ErrorCodes.InternalError,
        _ => ErrorCodes.BadRequest,
    };
}
```

## 4. OpenAPI y Scalar

Apagado salvo donde `OpenApi:Enabled` es `true`. Paquetes: `Microsoft.AspNetCore.OpenApi` 10.0.10 y `Scalar.AspNetCore` 2.16.13.

`API/Transformers/BearerSecurityDocumentTransformer.cs`:

```csharp
using API.Resources;
using Microsoft.AspNetCore.OpenApi;
using Microsoft.OpenApi;

namespace API.Transformers;

/// <summary>
/// Adds the Bearer JWT security scheme to the OpenAPI document
/// and applies the security requirement to every operation.
/// </summary>
public sealed class BearerSecurityDocumentTransformer : IOpenApiDocumentTransformer
{
    public Task TransformAsync(
        OpenApiDocument document,
        OpenApiDocumentTransformerContext context,
        CancellationToken cancellationToken )
    {
        document.Components ??= new OpenApiComponents();
        document.Components.SecuritySchemes ??= new Dictionary<string, IOpenApiSecurityScheme>();
        document.Components.SecuritySchemes["Bearer"] = new OpenApiSecurityScheme
        {
            Type = SecuritySchemeType.Http,
            Scheme = "bearer",
            BearerFormat = "JWT",
            In = ParameterLocation.Header,
            Name = "Authorization",
            Description = ApiMessages.BearerSchemeDescription
        };

        OpenApiSecurityRequirement securityRequirement = new()
        {
            { new OpenApiSecuritySchemeReference( "Bearer", document ), new List<string>() }
        };

        foreach (var operation in document.Paths.Values.SelectMany( path => path.Operations?.Values ?? Enumerable.Empty<OpenApiOperation>() ))
        {
            operation.Security ??= [];
            operation.Security.Add( securityRequirement );
        }

        return Task.CompletedTask;
    }
}
```

## 5. `API/Program.cs` completo

El orden importa: Key Vault antes de las capas; manejo de errores antes de todo; autenticación antes de autorización.

```csharp
using API.ExceptionHandling;
using API.Extensions;
using API.Filters;
using API.Transformers;
using Application;
using Infrastructure;
using Microsoft.AspNetCore.Http;
using Scalar.AspNetCore;
using System.Diagnostics;
using System.Text.Json;
using System.Text.Json.Serialization;

var builder = WebApplication.CreateBuilder( args );

// Configuration and observability
builder.AddKeyVaultIfConfigured();
builder.AddObservability();

// Layers
builder.Services.AddApplication();
builder.Services.AddInfrastructure( builder.Configuration );

// Security: JWT of the identity service + every endpoint requires an authenticated user
builder.Services.AddJwtAuthentication( builder.Configuration, builder.Environment );
builder.Services.AddAllowedOrigins( builder.Configuration );

// Errors as ProblemDetails (RFC 9457) with Spanish title, code and traceId.
// Exceptions set their own title and code (GlobalExceptionHandler); the rest (401/403 of the authorization
// middleware, model binding errors, status code pages) get the defaults by status.
builder.Services.AddProblemDetails( options =>
    options.CustomizeProblemDetails = context =>
    {
        int status = context.ProblemDetails.Status ?? context.HttpContext.Response.StatusCode;

        if (context.Exception is null)
            context.ProblemDetails.Title = ProblemDetailsDefaults.TitleFor( status );

        context.ProblemDetails.Extensions.TryAdd(
            ProblemDetailsDefaults.CodeExtension,
            ProblemDetailsDefaults.CodeFor( status, context.ProblemDetails is HttpValidationProblemDetails ) );

        context.ProblemDetails.Instance = $"{context.HttpContext.Request.Method} {context.HttpContext.Request.Path}";
        context.ProblemDetails.Extensions[ProblemDetailsDefaults.TraceIdExtension] = Activity.Current?.Id ?? context.HttpContext.TraceIdentifier;
    } );
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

// API
builder.Services.AddControllers( options =>
        // POST, PUT, PATCH and DELETE require the device timestamp (stored in the audit columns).
        options.Filters.Add<DeviceTimestampFilter>() )
    // Enums travel as UPPER_SNAKE_CASE text (for example priority "HIGH"), never as numbers.
    .AddJsonOptions( options => options.JsonSerializerOptions.Converters.Add(
        new JsonStringEnumConverter( JsonNamingPolicy.SnakeCaseUpper, allowIntegerValues: false ) ) );
builder.Services.AddApiVersioningExtension();
builder.Services.AddOpenApi( "v1", options =>
{
    options.AddDocumentTransformer<BearerSecurityDocumentTransformer>();
    options.AddOperationTransformer<CacheHeaderTransformer>();
    options.AddOperationTransformer<DeviceTimestampTransformer>();
} );

var app = builder.Build();

// Only where Database:ApplyMigrationsOnStartup is true. A failure stops the start.
await app.ApplyDatabaseMigrationsIfEnabledAsync();

app.UseExceptionHandler();
app.UseStatusCodePages();

app.UseHttpsRedirection();
app.UseCors( ServiceExtensions.CorsPolicyName );

app.UseAuthentication();
app.UseAuthorization();

app.MapHealthEndpoints();

// Opt-in by environment (OpenApi:Enabled): an environment without the setting, such as production, never exposes
// the documentation, whatever name ASPNETCORE_ENVIRONMENT has.
if (app.Configuration.GetValue<bool>( "OpenApi:Enabled" ))
{
    app.MapOpenApi().AllowAnonymous();
    app.MapScalarApiReference( options =>
    {
        options.Title = "Sample API";
        options.DefaultHttpClient = new( ScalarTarget.CSharp, ScalarClient.HttpClient );
    } ).AllowAnonymous();
}

app.MapControllers();

app.Run();

/// <summary>Entry point. Public for the tests with WebApplicationFactory.</summary>
public partial class Program;
```
