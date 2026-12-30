# Receta — Llamar una API externa u otro microservicio

El ejemplo consume una API pública inventada de tasas de cambio (`ExchangeRates`).

## 1. Preguntas que la spec debe responder

- Qué pasa si la API no responde: ¿falla la operación o sigue sin el dato?
- Cuánto puede esperar el usuario.
- Cómo se autentica la llamada. La IA pide el **mecanismo**, nunca la credencial.

El usuario entrega el contrato: ruta, método, ejemplo de respuesta y códigos de error, sin datos reales.

## 2. Paquete y configuración

| Paquete | Versión verificada | Licencia | Proyecto |
|---|---|---|---|
| `Microsoft.Extensions.Http.Resilience` | 10.8.0 | MIT | Infrastructure |

```json
"ExchangeRates": {
  "BaseUrl": "",
  "TimeoutSeconds": 15
}
```

La URL cambia por ambiente. Una API key es un secreto: [key-vault.md](key-vault.md).

## 3. Código

`Application/Abstractions/ExchangeRates/IExchangeRatesClient.cs` (en términos del negocio, no de la API externa):

```csharp
namespace Application.Abstractions.ExchangeRates;

/// <summary>External exchange rates API. Any failure throws <c>ExternalServiceException</c> (502).</summary>
public interface IExchangeRatesClient
{
    Task<ExchangeRate> GetRateAsync( string currency, CancellationToken cancellationToken = default );
}

public sealed record ExchangeRate( string Currency, decimal Value );
```

`Infrastructure/ExchangeRates/ExchangeRatesOptions.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace Infrastructure.ExchangeRates;

/// <summary>Section <c>ExchangeRates</c>. The URL changes by environment; without it the API does not start.</summary>
public sealed class ExchangeRatesOptions
{
    public const string SECTIONNAME = "ExchangeRates";

    [Required]
    [Url]
    public string BaseUrl { get; set; } = string.Empty;

    /// <summary>Total time, retries included.</summary>
    [Range( 1, 100 )]
    public int TimeoutSeconds { get; set; } = 15;
}
```

`Infrastructure/ExchangeRates/ExchangeRatesClient.cs`:

```csharp
using Application.Abstractions.ExchangeRates;
using Application.Exceptions;
using System.Net.Http.Json;
using System.Text.Json;

namespace Infrastructure.ExchangeRates;

/// <summary>
/// Typed HttpClient of the external API. Network, timeout, status and format errors become
/// <see cref="ExternalServiceException"/> (502). Its message is technical: it is logged and never reaches the user.
/// </summary>
internal sealed class ExchangeRatesClient( HttpClient httpClient ) : IExchangeRatesClient
{
    private const string RATESPATH = "api/v1/rates";

    public async Task<ExchangeRate> GetRateAsync( string currency, CancellationToken cancellationToken = default )
    {
        // The error messages carry the path, never the values of the request.
        try
        {
            using HttpResponseMessage response = await httpClient
                .GetAsync( $"{RATESPATH}/{Uri.EscapeDataString( currency )}", cancellationToken ).ConfigureAwait( false );

            if (!response.IsSuccessStatusCode)
                throw new ExternalServiceException( $"The external API answered {(int)response.StatusCode} on {RATESPATH}." );

            RateResponse rate = await response.Content.ReadFromJsonAsync<RateResponse>( cancellationToken ).ConfigureAwait( false )
                ?? throw new ExternalServiceException( $"The external API answered an empty body on {RATESPATH}." );

            return new ExchangeRate( rate.Code ?? currency, rate.Value );
        }
        catch (HttpRequestException exception)
        {
            throw new ExternalServiceException( $"The external API is unreachable on {RATESPATH}.", exception );
        }
        catch (OperationCanceledException exception) when (!cancellationToken.IsCancellationRequested)
        {
            // The client did not cancel: HttpClient.Timeout expired.
            throw new ExternalServiceException( $"The external API timed out on {RATESPATH}.", exception );
        }
        catch (JsonException exception)
        {
            throw new ExternalServiceException( $"The external API answered an invalid format on {RATESPATH}.", exception );
        }
    }

    // Contract of the external API. It never leaves this class.
    private sealed record RateResponse( string? Code, decimal Value );
}
```

Registro en `Infrastructure/DependencyInjection.cs`:

```csharp
private static IServiceCollection AddExchangeRates( this IServiceCollection services, IConfiguration configuration )
{
    services.AddOptions<ExchangeRatesOptions>()
        .Bind( configuration.GetSection( ExchangeRatesOptions.SECTIONNAME ) )
        .ValidateDataAnnotations()
        .ValidateOnStart();

    services.AddHttpClient<IExchangeRatesClient, ExchangeRatesClient>( ( serviceProvider, client ) =>
    {
        ExchangeRatesOptions options = serviceProvider.GetRequiredService<IOptions<ExchangeRatesOptions>>().Value;

        // With the final "/", the relative paths of the client are appended even if the URL has a base path.
        client.BaseAddress = new Uri( options.BaseUrl.TrimEnd( '/' ) + "/" );
        client.Timeout = TimeSpan.FromSeconds( options.TimeoutSeconds );
    } )
    .AddResilienceHandler( "exchange-rates-retry", pipeline =>
    {
        HttpRetryStrategyOptions retry = new()
        {
            MaxRetryAttempts = 2,
            Delay = TimeSpan.FromMilliseconds( 300 ),
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
            // Only transient failures.
            ShouldHandle = arguments => ValueTask.FromResult(
                arguments.Outcome.Exception is HttpRequestException
                || arguments.Outcome.Result?.StatusCode is HttpStatusCode.RequestTimeout
                    or HttpStatusCode.TooManyRequests
                    or HttpStatusCode.BadGateway
                    or HttpStatusCode.ServiceUnavailable
                    or HttpStatusCode.GatewayTimeout ),
        };

        // A POST, PUT, PATCH or DELETE is never repeated.
        retry.DisableForUnsafeHttpMethods();
        pipeline.AddRetry( retry );
    } );

    return services;
}
```

## 4. Reglas

- `ExternalServiceException` responde 502 con un mensaje genérico. El mensaje técnico va al log, sin valores del usuario.
- Los reintentos son solo para lecturas. Un `POST` no se repite: podría crear dos veces.
- MUST NOT llamarse la API dentro de una transacción o un bloqueo abiertos.
- Un 404 de la API que significa "no existe" se traduce a `null` o a `NotFoundException`, según la spec. No es un 502.
- Para reenviar el token del usuario a otro microservicio se usa un `DelegatingHandler`. MUST enviarse solo a servicios propios.

## 5. Tests

```csharp
using Application.Abstractions.ExchangeRates;
using Application.Exceptions;
using Infrastructure.ExchangeRates;
using System.Net;
using System.Text;

namespace UnitTests.Infrastructure;

[TestClass]
public sealed class ExchangeRatesClientTests
{
    [TestMethod]
    public async Task GetRate_Success_CallsTheRelativePathAndMapsTheResponse()
    {
        StubHandler handler = new( HttpStatusCode.OK, """{ "code": "USD", "value": 1.25 }""" );

        ExchangeRate rate = await NewClient( handler ).GetRateAsync( "USD" );

        Assert.AreEqual( new ExchangeRate( "USD", 1.25m ), rate );
        Assert.AreEqual( "https://rates.example.test/base/api/v1/rates/USD", handler.RequestUri );
    }

    [TestMethod]
    [DataRow( HttpStatusCode.InternalServerError, "{}" )]
    [DataRow( HttpStatusCode.NotFound, "{}" )]
    [DataRow( HttpStatusCode.OK, "not json" )]
    public async Task GetRate_FailureOrInvalidBody_ThrowsExternalServiceException( HttpStatusCode status, string body ) =>
        await Assert.ThrowsExactlyAsync<ExternalServiceException>( () => NewClient( new StubHandler( status, body ) ).GetRateAsync( "USD" ) );

    private static ExchangeRatesClient NewClient( StubHandler handler ) =>
        new( new HttpClient( handler ) { BaseAddress = new Uri( "https://rates.example.test/base/" ) } );

    private sealed class StubHandler( HttpStatusCode status, string body ) : HttpMessageHandler
    {
        public string? RequestUri { get; private set; }

        protected override Task<HttpResponseMessage> SendAsync( HttpRequestMessage request, CancellationToken cancellationToken )
        {
            RequestUri = request.RequestUri?.ToString();
            return Task.FromResult( new HttpResponseMessage( status ) { Content = new StringContent( body, Encoding.UTF8, "application/json" ) } );
        }
    }
}
```

En los tests del handler se usa un fake de `IExchangeRatesClient`. Nunca se llama la API real.

## 6. Checklist

- [ ] Ningún tipo de la API externa sale de la clase cliente.
- [ ] Hay un test del caso en que la API falla, con el resultado que pide la spec.
- [ ] El tiempo máximo cubre los reintentos.
