# Receta — Tests de integración

La API real sobre una base SQL Server temporal, con las migraciones aplicadas. Comprueban lo que un test unitario no puede: rutas, 401 y 403, serialización, índices, seeds y concurrencia.

Necesitan LocalDB (Windows). Por eso van en su propio proyecto y con categoría, para poder excluirlos.

## 1. Proyecto

Paquete nuevo: `Microsoft.AspNetCore.Mvc.Testing` 10.0.10 (MIT). `IntegrationTests/IntegrationTests.csproj`, que se agrega a la solución:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <!--
    End-to-end tests of the API against a real SQL Server (LocalDB, Windows only): unique indexes and the seeds of the migrations. Every test is [TestCategory("Integration")]; the pipeline excludes
    them with the filter TestCategory!=Integration if it has no SQL Server.
  -->
  <PropertyGroup>
    <IsPackable>false</IsPackable>
    <IsTestProject>true</IsTestProject>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="coverlet.collector">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" />
    <PackageReference Include="MSTest.TestAdapter" />
    <PackageReference Include="MSTest.TestFramework" />
  </ItemGroup>

  <ItemGroup>
    <Using Include="Microsoft.VisualStudio.TestTools.UnitTesting" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\API\API.csproj" />
  </ItemGroup>

</Project>
```

- Al final de `API/Program.cs`: `public partial class Program;`
- `DatabaseMigrator` sale de [database.md](database.md).

## 2. Infraestructura de los tests

`IntegrationTests/Infrastructure/ApiFactory.cs`:

```csharp
using Infrastructure.Persistence;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;

namespace IntegrationTests.Infrastructure;

/// <summary>
/// The real API over a temporary LocalDB database with the migrations applied. The token is replaced by
/// <see cref="TestAuthHandler"/> and the clock by <see cref="TestClock"/>.
/// </summary>
public sealed class ApiFactory : WebApplicationFactory<Program>
{
    private const string LocalDbServer = "(localdb)\\MSSQLLocalDB";

    public ApiFactory()
    {
        DatabaseName = $"SampleTests_{Guid.NewGuid():N}";
        ConnectionString = new SqlConnectionStringBuilder
        {
            DataSource = LocalDbServer,
            InitialCatalog = DatabaseName,
            IntegratedSecurity = true,
            TrustServerCertificate = true,
        }.ConnectionString;
    }

    public string DatabaseName { get; }

    public string ConnectionString { get; }

    /// <summary>"Now" of the API. By default December 3, 2026 at 21:00 UTC.</summary>
    public TestClock Clock { get; } = new( new DateTimeOffset( 2026, 12, 3, 21, 0, 0, TimeSpan.Zero ) );

    /// <summary>Creates the database and applies the migrations (with the seeds).</summary>
    public async Task InitializeDatabaseAsync()
    {
        await using (SqlConnection master = new( new SqlConnectionStringBuilder( ConnectionString ) { InitialCatalog = "master" }.ConnectionString ))
        {
            await master.OpenAsync();
            await using SqlCommand create = new( $"CREATE DATABASE [{DatabaseName}]", master );
            await create.ExecuteNonQueryAsync();
        }

        await DatabaseMigrator.MigrateAsync( ConnectionString );
    }

    public async Task DropDatabaseAsync()
    {
        SqlConnection.ClearAllPools();

        await using SqlConnection master = new( new SqlConnectionStringBuilder( ConnectionString ) { InitialCatalog = "master" }.ConnectionString );
        await master.OpenAsync();
        await using SqlCommand drop = new(
            $"IF DB_ID('{DatabaseName}') IS NOT NULL BEGIN ALTER DATABASE [{DatabaseName}] SET SINGLE_USER WITH ROLLBACK IMMEDIATE; DROP DATABASE [{DatabaseName}]; END",
            master );
        await drop.ExecuteNonQueryAsync();
    }

    /// <summary>
    /// Device time sent by default in <c>X-Device-Timestamp</c>: December 3, 2026 at 15:58 (UTC-5), 2 minutes behind
    /// the default <see cref="Clock"/>.
    /// </summary>
    public const string DeviceTimestamp = "2026-12-03T15:58:00-05:00";

    /// <summary>
    /// Client authenticated as <paramref name="userId"/> with <paramref name="role"/>; no token when the user is
    /// null. It sends <see cref="DeviceTimestamp"/> on every request unless <paramref name="withDeviceTimestamp"/> is false.
    /// </summary>
    public HttpClient ClientFor( int? userId, string role = TestAuthHandler.ROLEA, bool withDeviceTimestamp = true )
    {
        HttpClient client = CreateClient();

        if (withDeviceTimestamp)
            client.DefaultRequestHeaders.Add( Application.Abstractions.Device.IDeviceContext.TimestampHeader, DeviceTimestamp );

        if (userId is { } id)
        {
            client.DefaultRequestHeaders.Add( TestAuthHandler.USERHEADER, id.ToString( System.Globalization.CultureInfo.InvariantCulture ) );
            client.DefaultRequestHeaders.Add( TestAuthHandler.ROLEHEADER, role );
        }

        return client;
    }

    protected override void ConfigureWebHost( IWebHostBuilder builder )
    {
        // The connection strings are read while Program builds the services, so they go in before the host starts.
        builder.UseEnvironment( "Development" );
        builder.UseSetting( "ConnectionStrings:MainDb", ConnectionString );
        builder.UseSetting( "ConnectionStrings:MainDbReadOnly", ConnectionString );
        builder.UseSetting( "ConnectionStrings:Redis", string.Empty );
        builder.UseSetting( "KeyVaultConfig:Url", string.Empty );
        builder.UseSetting( "ConnectionStrings:BlobStorage", "UseDevelopmentStorage=true" );
        builder.UseSetting( "BlobStorage:ContainerName", "tests" );
        builder.UseSetting( "ExchangeRates:BaseUrl", "https://rates.example.test" );
        builder.UseSetting( "Tenancy:DefaultTenant", "T1" );
        builder.UseSetting( "Tenancy:Tenants:T1:TimeZone", "Etc/GMT+5" );

        builder.ConfigureTestServices( services =>
        {
            services.RemoveAll<TimeProvider>();
            services.AddSingleton<TimeProvider>( Clock );

            services.AddAuthentication( TestAuthHandler.SCHEMENAME )
                .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>( TestAuthHandler.SCHEMENAME, _ => { } );

            services.PostConfigure<AuthenticationOptions>( options =>
            {
                options.DefaultScheme = TestAuthHandler.SCHEMENAME;
                options.DefaultAuthenticateScheme = TestAuthHandler.SCHEMENAME;
                options.DefaultChallengeScheme = TestAuthHandler.SCHEMENAME;
            } );
        } );
    }
}

/// <summary>Clock of the API, movable by the tests.</summary>
public sealed class TestClock( DateTimeOffset now ) : TimeProvider
{
    public DateTimeOffset Now { get; set; } = now;

    public override DateTimeOffset GetUtcNow() => Now.ToUniversalTime();
}
```

Deja solo los `UseSetting` de las capacidades que tiene el servicio. `KeyVaultConfig:Url` vacío MUST quedarse: los tests nunca leen secretos reales.

`IntegrationTests/Infrastructure/TestAuthHandler.cs`:

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;
using System.Security.Claims;
using System.Text.Encodings.Web;

namespace IntegrationTests.Infrastructure;

/// <summary>
/// Replaces the JWT of the identity service: the user and the role come from two headers, with the same claims the
/// real token has (<c>nameid</c> and <c>role</c>). Without the user header the request is anonymous (401).
/// </summary>
public sealed class TestAuthHandler( IOptionsMonitor<AuthenticationSchemeOptions> options, ILoggerFactory logger, UrlEncoder encoder )
    : AuthenticationHandler<AuthenticationSchemeOptions>( options, logger, encoder )
{
    public const string SCHEMENAME = "Test";
    public const string USERHEADER = "X-Test-UserId";
    public const string ROLEHEADER = "X-Test-Role";

    public const string ROLEA = "Role A";
    public const string ROLEB = "Role B";

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue( USERHEADER, out var userId ))
            return Task.FromResult( AuthenticateResult.NoResult() );

        List<Claim> claims =
        [
            new( ClaimTypes.NameIdentifier, userId.ToString() ),
            new( ClaimTypes.Email, $"user{userId}@example.test" ),
        ];

        if (Request.Headers.TryGetValue( ROLEHEADER, out var role ))
            claims.Add( new Claim( ClaimTypes.Role, role.ToString() ) );

        ClaimsPrincipal principal = new( new ClaimsIdentity( claims, SCHEMENAME ) );

        return Task.FromResult( AuthenticateResult.Success( new AuthenticationTicket( principal, SCHEMENAME ) ) );
    }
}
```

`IntegrationTests/Infrastructure/ApiTestContext.cs`:

```csharp
using Microsoft.Data.SqlClient;
using System.Net.Http.Json;
using System.Text.Json;
using System.Text.Json.Nodes;
using System.Text.Json.Serialization;

namespace IntegrationTests.Infrastructure;

/// <summary>One API and one database for the whole run. Each test uses its own user Ids, so tests do not collide.</summary>
[TestClass]
public static class ApiTestContext
{
    private static int _nextUserId = 50_000;

    public static ApiFactory Factory { get; private set; } = null!;

    public static JsonSerializerOptions Json { get; } = new( JsonSerializerDefaults.Web )
    {
        Converters = { new JsonStringEnumConverter( JsonNamingPolicy.SnakeCaseUpper ) },
    };

    [AssemblyInitialize]
    public static async Task InitializeAsync( TestContext context )
    {
        Factory = new ApiFactory();
        await Factory.InitializeDatabaseAsync();
    }

    [AssemblyCleanup]
    public static async Task CleanupAsync()
    {
        await Factory.DropDatabaseAsync();
        await Factory.DisposeAsync();
    }

    public static int NewUserId() => Interlocked.Increment( ref _nextUserId );

    public static async Task<JsonNode> ReadJsonAsync( this HttpResponseMessage response ) =>
        JsonNode.Parse( await response.Content.ReadAsStringAsync() )
            ?? throw new AssertFailedException( "Empty body." );

    public static Task<HttpResponseMessage> PostJsonAsync( this HttpClient client, string url, object body ) =>
        client.PostAsJsonAsync( url, body, Json );

    public static Task<HttpResponseMessage> PutJsonAsync( this HttpClient client, string url, object body ) =>
        client.PutAsJsonAsync( url, body, Json );

    /// <summary>Runs a scalar query against the test database (to check what was stored).</summary>
    public static async Task<T> ScalarAsync<T>( string sql, params (string Name, object Value)[] parameters )
    {
        await using SqlConnection connection = new( Factory.ConnectionString );
        await connection.OpenAsync();

        await using SqlCommand command = new( sql, connection );
        foreach ((string name, object value) in parameters)
            command.Parameters.AddWithValue( name, value );

        return (T)(await command.ExecuteScalarAsync())!;
    }

    public static async Task ExecuteAsync( string sql )
    {
        await using SqlConnection connection = new( Factory.ConnectionString );
        await connection.OpenAsync();
        await using SqlCommand command = new( sql, connection );
        await command.ExecuteNonQueryAsync();
    }
}
```

## 3. Ejemplo

```csharp
using IntegrationTests.Infrastructure;
using System.Net;

namespace IntegrationTests;

/// <summary>Acceptance criteria against the real API and SQL Server.</summary>
[TestClass]
[TestCategory( "Integration" )]
[DoNotParallelize]
public sealed class TicketsApiTests
{
    private const string TICKETS = "/api/v1/tickets";

    [TestMethod]
    public async Task Create_ThenRetry_Answers201And200AndStoresOneRowWithTheThreeDates()
    {
        int userId = ApiTestContext.NewUserId();
        using HttpClient client = ApiTestContext.Factory.ClientFor( userId );
        object body = Body( Guid.NewGuid(), categoryId: 1 );

        HttpResponseMessage first = await client.PostJsonAsync( TICKETS, body );
        HttpResponseMessage retry = await client.PostJsonAsync( TICKETS, body );

        Assert.AreEqual( HttpStatusCode.Created, first.StatusCode );
        Assert.AreEqual( HttpStatusCode.OK, retry.StatusCode );
        Assert.AreEqual( 1, await ApiTestContext.ScalarAsync<int>(
            """
            SELECT COUNT(*) FROM sample.Tickets
            WHERE CreatedByUserId = @user
              AND Audit_CreationDate = '2026-12-03T21:00:00'
              AND Audit_CreationLocalDate = '2026-12-03T16:00:00'
              AND Audit_CreationDeviceDate = '2026-12-03T15:58:00-05:00'
            """,
            ("@user", userId) ) );
    }

    [TestMethod]
    public async Task Create_WithoutTheDeviceTimestamp_Answers400()
    {
        using HttpClient client = ApiTestContext.Factory.ClientFor( ApiTestContext.NewUserId(), withDeviceTimestamp: false );

        HttpResponseMessage response = await client.PostJsonAsync( TICKETS, Body( Guid.NewGuid(), categoryId: 1 ) );

        Assert.AreEqual( HttpStatusCode.BadRequest, response.StatusCode );
        Assert.AreEqual( "DEVICE_TIMESTAMP_INVALID", (string?)(await response.ReadJsonAsync())["code"] );
    }

    [TestMethod]
    public async Task Create_UnknownCategory_Answers400WithItsCode()
    {
        using HttpClient client = ApiTestContext.Factory.ClientFor( ApiTestContext.NewUserId() );

        HttpResponseMessage response = await client.PostJsonAsync( TICKETS, Body( Guid.NewGuid(), categoryId: 99 ) );

        Assert.AreEqual( HttpStatusCode.BadRequest, response.StatusCode );
        Assert.AreEqual( "TICKET_CATEGORY_INVALID", (string?)(await response.ReadJsonAsync())["code"] );
    }

    [TestMethod]
    public async Task Create_WithoutTokenOrWithAnotherRole_Answers401And403()
    {
        using HttpClient anonymous = ApiTestContext.Factory.ClientFor( userId: null );
        using HttpClient otherRole = ApiTestContext.Factory.ClientFor( ApiTestContext.NewUserId(), "Other role" );
        object body = Body( Guid.NewGuid(), categoryId: 1 );

        Assert.AreEqual( HttpStatusCode.Unauthorized, (await anonymous.PostJsonAsync( TICKETS, body )).StatusCode );
        Assert.AreEqual( HttpStatusCode.Forbidden, (await otherRole.PostJsonAsync( TICKETS, body )).StatusCode );
    }

    [TestMethod]
    public async Task Categories_ReturnsTheSeed()
    {
        using HttpClient client = ApiTestContext.Factory.ClientFor( ApiTestContext.NewUserId() );

        HttpResponseMessage response = await client.GetAsync( "/api/v1/ticket-categories" );

        Assert.AreEqual( HttpStatusCode.OK, response.StatusCode );
        Assert.HasCount( 3, (await response.ReadJsonAsync()).AsArray() );
    }

    private static object Body( Guid clientRequestId, int categoryId ) => new
    {
        clientRequestId,
        ticketCategoryId = categoryId,
        priority = "HIGH",
        title = "Pantalla rota",
        description = "La pantalla no enciende.",
        notes = new[] { "Nota de prueba." },
    };
}
```

## 4. Comandos

```bash
dotnet test                                            # todo
dotnet test --filter "TestCategory!=Integration"       # sin base de datos (pipeline)
dotnet test --filter "TestCategory=Integration"        # solo integración
```

## 5. Checklist

- [ ] Cada clase tiene `[TestCategory( "Integration" )]`.
- [ ] Cada test usa un usuario nuevo (`NewUserId`): no depende del orden.
- [ ] La base temporal se borra al terminar.
