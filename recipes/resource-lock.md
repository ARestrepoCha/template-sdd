# Receta — Bloqueo por recurso contra solicitudes simultáneas

Para reglas que dependen de **varias filas** y que un índice único no puede proteger. Ejemplo: "un usuario no puede tener dos reservas que se cruzan". Dos solicitudes a la vez pasarían la validación antes de que cualquiera guarde.

Antes de usarla:

| Caso | Solución |
|---|---|
| No repetir un valor o un envío | Índice único filtrado. No necesita bloqueo |
| Una regla sobre una sola fila | Restricción `CHECK` o regla del agregado |
| Una regla que compara varias filas del mismo dueño | **Esta receta** |

## 1. Piezas

`Application/Abstractions/Persistence/IResourceLock.cs`:

```csharp
namespace Application.Abstractions.Persistence;

/// <summary>
/// Serializes the writes over one resource (for example, everything a user schedules). Two simultaneous requests could
/// both pass a check before either of them saves; with the lock the second one waits and then sees the first one.
/// </summary>
public interface IResourceLock
{
    /// <summary>Opens a transaction on the write database and takes an exclusive lock inside it.</summary>
    /// <param name="resource">Stable name, for example <c>tickets:1001</c>. Max 255 characters.</param>
    /// <param name="cancellationToken">Cancels the wait.</param>
    /// <returns>The scope, or null if the lock was not granted in time.</returns>
    Task<IResourceLockScope?> TryAcquireAsync( string resource, CancellationToken cancellationToken = default );
}

/// <summary>Transaction that holds the lock. Disposing it without <see cref="CommitAsync"/> rolls everything back.</summary>
public interface IResourceLockScope : IAsyncDisposable
{
    /// <summary>Commits the transaction (after <c>IUnitOfWork.SaveChangesAsync</c>) and releases the lock.</summary>
    Task CommitAsync( CancellationToken cancellationToken = default );
}
```

`Infrastructure/Persistence/SqlResourceLock.cs`:

```csharp
using Application.Abstractions.Persistence;
using Infrastructure.Persistence.Contexts;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;
using System.Data;

namespace Infrastructure.Persistence;

/// <summary>
/// Lock with <c>sp_getapplock</c> (Exclusive, owner Transaction) inside a transaction of <see cref="DbContextCommands"/>.
/// The SaveChanges of the use case runs in the same transaction; SQL Server releases the lock on commit or rollback.
/// </summary>
internal sealed class SqlResourceLock( DbContextCommands context ) : IResourceLock
{
    public const int LOCKTIMEOUTMILLISECONDS = 10_000;

    public async Task<IResourceLockScope?> TryAcquireAsync( string resource, CancellationToken cancellationToken = default )
    {
        IDbContextTransaction transaction = await context.Database.BeginTransactionAsync( cancellationToken ).ConfigureAwait( false );

        try
        {
            SqlParameter result = new( "@result", SqlDbType.Int ) { Direction = ParameterDirection.Output };

            await context.Database.ExecuteSqlRawAsync(
                "EXEC @result = sp_getapplock @Resource = @resource, @LockMode = 'Exclusive', @LockOwner = 'Transaction', @LockTimeout = @timeout;",
                [result, new SqlParameter( "@resource", resource ), new SqlParameter( "@timeout", LOCKTIMEOUTMILLISECONDS )],
                cancellationToken ).ConfigureAwait( false );

            // 0 granted, 1 granted after waiting; negative values are timeout, cancel, deadlock or error.
            if (result.Value is int and >= 0)
                return new Scope( transaction );

            await transaction.DisposeAsync().ConfigureAwait( false );
            return null;
        }
        catch
        {
            await transaction.DisposeAsync().ConfigureAwait( false );
            throw;
        }
    }

    private sealed class Scope( IDbContextTransaction transaction ) : IResourceLockScope
    {
        public Task CommitAsync( CancellationToken cancellationToken = default ) =>
            transaction.CommitAsync( cancellationToken );

        // Without a commit the transaction is rolled back here.
        public ValueTask DisposeAsync() => transaction.DisposeAsync();
    }
}
```

Registro: `services.AddScoped<IResourceLock, SqlResourceLock>();`

## 2. Uso en el handler

```csharp
await using IResourceLockScope scope = await resourceLock.TryAcquireAsync( $"tickets:{userId}", cancellationToken ).ConfigureAwait( false )
    ?? throw new ConflictException( ApplicationMessages.TicketBusy, TicketErrorCodes.BUSY );

// Read and check AFTER taking the lock, with the write repository.
// ...
await unitOfWork.SaveChangesAsync( cancellationToken ).ConfigureAwait( false );
await scope.CommitAsync( cancellationToken ).ConfigureAwait( false );
```

- La lectura que alimenta la regla va **después** de tomar el bloqueo y con el repositorio de escritura. La réplica puede estar atrasada.
- El nombre del recurso es lo más específico posible, para no hacer esperar a otros usuarios. Si la regla es por tenant, incluye el tenant.
- Sin `CommitAsync` se deshace todo.
- MUST NOT llamarse una API externa con el bloqueo tomado.
- No es compatible con `EnableRetryOnFailure` sin una estrategia de ejecución: si el repo lo usa, se revisa en `research.md`.

## 3. Tests

- Handler: un fake de `IResourceLock` que concede el bloqueo y otro que devuelve `null` (409).
- Integración ([integration-tests.md](integration-tests.md)):

```csharp
using Application.Abstractions.Persistence;
using IntegrationTests.Infrastructure;
using Microsoft.Extensions.DependencyInjection;

namespace IntegrationTests;

[TestClass]
[TestCategory( "Integration" )]
[DoNotParallelize]
public sealed class ResourceLockTests
{
    [TestMethod]
    public async Task TryAcquire_SameResource_WaitsUntilTheFirstOneEnds()
    {
        await using AsyncServiceScope first = ApiTestContext.Factory.Services.CreateAsyncScope();
        await using AsyncServiceScope second = ApiTestContext.Factory.Services.CreateAsyncScope();

        IResourceLockScope? held = await first.ServiceProvider.GetRequiredService<IResourceLock>().TryAcquireAsync( "tickets:1" );
        Assert.IsNotNull( held );

        Task<IResourceLockScope?> waiting = second.ServiceProvider.GetRequiredService<IResourceLock>().TryAcquireAsync( "tickets:1" );
        await Task.Delay( 300 );
        Assert.IsFalse( waiting.IsCompleted, "The second request must wait." );

        await held.CommitAsync();
        await held.DisposeAsync();

        await using IResourceLockScope? granted = await waiting;
        Assert.IsNotNull( granted );
    }
}
```
