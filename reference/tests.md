# Referencia — Tests (MSTest)

Archivos 27 a 31 del blueprint. Ver la feature de ejemplo en [README.md](README.md).

Reglas (constitution C-11): MSTest, sin FluentAssertions, nombres `Metodo_Escenario_ResultadoEsperado` en inglés, un test por escenario de la spec (o varios casos con `[DataRow]`). Los datos de los tests son los de los escenarios de la spec.

## 27. Dominio — `UnitTests/Domain/TicketTests.cs`

```csharp
using Domain.Common;
using Domain.Tickets;
using UnitTests.Fakes;

namespace UnitTests.Domain;

[TestClass]
public sealed class TicketTests
{
    [TestMethod]
    public void Create_ValidData_IsBornOpenWithoutAssignee()
    {
        Ticket ticket = TestData.NewTicket();

        Assert.AreEqual( TicketStatusIds.OPEN, ticket.TicketStatusId );
        Assert.IsNull( ticket.AssignedToUserId );
        Assert.AreEqual( TestData.USERID, ticket.CreatedByUserId );
    }

    [TestMethod]
    public void Create_TitleOfMaxLength_IsValid_AndOneMoreThrows()
    {
        Assert.AreEqual( Ticket.TITLEMAXLENGTH, TestData.NewTicket( title: new string( 'a', Ticket.TITLEMAXLENGTH ) ).Title.Length );

        Assert.ThrowsExactly<DomainException>( () => TestData.NewTicket( title: new string( 'a', Ticket.TITLEMAXLENGTH + 1 ) ) );
    }

    [TestMethod]
    public void Create_InactiveCategory_ThrowsCategoryInvalid()
    {
        DomainException exception = Assert.ThrowsExactly<DomainException>(
            () => TestData.NewTicket( category: TestData.Category( TicketCategoryIds.ACCESS, isActive: false ) ) );

        Assert.AreEqual( TicketErrorCodes.CATEGORYINVALID, exception.Code );
    }

    [TestMethod]
    [DataRow( null )]
    [DataRow( "   " )]
    public void IsValid_EmptyNote_ReturnsFalse( string? text )
    {
        Assert.IsFalse( TicketNote.IsValid( text ) );
    }
}
```

## 28. Handler — `UnitTests/Application/CreateTicketCommandHandlerTests.cs`

```csharp
using Application.Abstractions.Authentication;
using Application.Exceptions;
using Application.Features.Tickets.Commands.CreateTicket;
using Domain.Tickets;
using UnitTests.Fakes;

namespace UnitTests.Application;

[TestClass]
public sealed class CreateTicketCommandHandlerTests
{
    private readonly InMemoryTicketRepository _repository = new();
    private readonly FakeUnitOfWork _unitOfWork = new();

    [TestMethod]
    public async Task Handle_ValidCommand_CreatesTheTicketWithTokenData()
    {
        CreateTicketResult result = await NewHandler().Handle( TestData.CreateCommand(), CancellationToken.None );

        Assert.IsTrue( result.Created );
        Assert.AreEqual( 1, _unitOfWork.SaveCount );
        Assert.AreEqual( TestData.USERID, _repository.Items.Single().CreatedByUserId );
        Assert.AreEqual( TicketStatusCodes.OPEN, result.Ticket.Status.Code );
    }

    [TestMethod]
    public async Task Handle_Retry_ReturnsTheExistingTicketWithoutDuplicating()
    {
        await NewHandler().Handle( TestData.CreateCommand(), CancellationToken.None );

        CreateTicketResult retry = await NewHandler().Handle( TestData.CreateCommand(), CancellationToken.None );

        Assert.IsFalse( retry.Created );
        Assert.HasCount( 1, _repository.Items );
        Assert.AreEqual( 1, _unitOfWork.SaveCount );
    }

    [TestMethod]
    public async Task Handle_ConcurrentRequestWonTheUniqueIndex_ReturnsTheWinnerWith200()
    {
        // The other request saves first: SaveChanges fails with the unique index and the winner is read back.
        _unitOfWork.OnSave = () =>
        {
            _repository.Items.Add( TestData.NewTicket() );
            throw new ConflictException( "duplicate" );
        };

        CreateTicketResult result = await NewHandler().Handle( TestData.CreateCommand(), CancellationToken.None );

        Assert.IsFalse( result.Created );
    }

    [TestMethod]
    [DataRow( "Other role" )]
    [DataRow( null )]
    public async Task Handle_OtherRoleOrNoRole_ThrowsForbidden( string? role )
    {
        await Assert.ThrowsExactlyAsync<ForbiddenException>(
            () => NewHandler( new FakeCurrentUser( role: role ) ).Handle( TestData.CreateCommand(), CancellationToken.None ) );

        Assert.IsEmpty( _repository.Items );
    }

    [TestMethod]
    public async Task Handle_UnexpectedErrorOnSave_ThrowsCreateFailed()
    {
        _unitOfWork.OnSave = () => throw new TimeoutException();

        OperationFailedException exception = await Assert.ThrowsExactlyAsync<OperationFailedException>(
            () => NewHandler().Handle( TestData.CreateCommand(), CancellationToken.None ) );

        Assert.AreEqual( TicketErrorCodes.CREATEFAILED, exception.Code );
    }

    private CreateTicketCommandHandler NewHandler( ICurrentUser? currentUser = null ) =>
        new( _repository, _unitOfWork, currentUser ?? new FakeCurrentUser(), new FakeTenantContext() );
}
```

## 29. Validador — `UnitTests/Application/CreateTicketCommandValidatorTests.cs`

```csharp
using Application.Exceptions;
using Application.Features.Tickets;
using Application.Features.Tickets.Commands.CreateTicket;
using Application.Resources;
using Domain.Tickets;
using FluentValidation.Results;
using Microsoft.Extensions.Options;
using UnitTests.Fakes;

namespace UnitTests.Application;

[TestClass]
public sealed class CreateTicketCommandValidatorTests
{
    private readonly CreateTicketCommandValidator _validator = new(
        new FixedTimeProvider( TestData.ServerTime ),
        Options.Create( new TicketOptions { MaxDueDays = 30 } ) );

    [TestMethod]
    public void Validate_ValidCommand_HasNoErrors()
    {
        Assert.IsTrue( _validator.Validate( TestData.CreateCommand() ).IsValid );
    }

    [TestMethod]
    public void Validate_DueDateOnTheLimit_IsValid_AndOneMinuteLaterFails()
    {
        DateTimeOffset limit = TestData.ServerTime.AddDays( 30 );

        Assert.IsTrue( _validator.Validate( TestData.CreateCommand() with { DueAt = limit } ).IsValid );

        AssertFirstFailure( TestData.CreateCommand() with { DueAt = limit.AddMinutes( 1 ) },
            TicketErrorCodes.DUEDATEINVALID, ApplicationMessages.TicketDueDateInvalid );
    }

    [TestMethod]
    public void Validate_SixNotes_FailsWithNotesInvalid()
    {
        AssertFirstFailure( TestData.CreateCommand() with { Notes = Enumerable.Repeat( "Nota", 6 ).ToList() },
            TicketErrorCodes.NOTESINVALID, ApplicationMessages.TicketNotesInvalid );
    }

    [TestMethod]
    public void Validate_SeveralFailures_FirstCodeFollowsTheAgreedOrder()
    {
        CreateTicketCommand command = TestData.CreateCommand() with
        {
            Title = "",
            DueAt = TestData.ServerTime.AddDays( -1 ),
            Notes = Enumerable.Repeat( "Nota", 6 ).ToList(),
        };

        ValidationResult result = _validator.Validate( command );

        CollectionAssert.AreEqual(
            new[] { ErrorCodes.ValidationError, TicketErrorCodes.DUEDATEINVALID, TicketErrorCodes.NOTESINVALID },
            result.Errors.Select( failure => failure.ErrorCode ).ToArray() );
    }

    private ValidationFailure AssertFirstFailure( CreateTicketCommand command, string code, string message )
    {
        ValidationResult result = _validator.Validate( command );

        Assert.IsFalse( result.IsValid, "The command should be invalid." );
        ValidationFailure first = result.Errors[0];
        Assert.AreEqual( code, first.ErrorCode );
        Assert.AreEqual( message, first.ErrorMessage );
        return first;
    }
}
```

- Los casos límite se prueban en el valor exacto y en el siguiente.
- Un test verifica el orden de precedencia completo de la spec.

## 30. Persistencia — `UnitTests/Infrastructure/PersistenceTests.cs`

Tests del modelo EF sin base de datos real: SQL generado (`ToQueryString()`), metadatos del modelo e interceptor de auditoría.

```csharp
[TestMethod]
public void ActiveCategories_ExcludesInactiveAndOrdersByName()
{
    using DbContextQuery context = NewQueryContext( tenantId: 2 );

    // Same query as TicketReadService.GetActiveCategoriesAsync.
    string sql = context.TicketCategories.ActiveOrderedByName().ToQueryString();
    int orderByIndex = sql.IndexOf( "ORDER BY", StringComparison.Ordinal );

    Assert.IsTrue( orderByIndex >= 0, "The query must be ordered." );
    StringAssert.Contains( sql[..orderByIndex], "[IsActive] = CAST(1 AS bit)" );
    StringAssert.Contains( sql[orderByIndex..], "[Name]" );
    Assert.DoesNotContain( "[TenantId]", sql, "Catalogs are global." );
}

[TestMethod]
public void Model_ClientRequestIndexIsUniqueAndFiltered()
{
    using DbContextQuery context = NewQueryContext( tenantId: 1 );

    IIndex index = context.Model.FindEntityType( typeof( Ticket ) )!.GetIndexes()
        .Single( candidate => candidate.GetDatabaseName() == TicketConfiguration.CLIENTREQUESTINDEXNAME );

    Assert.IsTrue( index.IsUnique );
    Assert.AreEqual( "[Audit_Deleted] = 0", index.GetFilter() );
}

[TestMethod]
public void Model_OnlyContainsTheTablesOfTheUserStories()
{
    using DbContextQuery context = NewQueryContext( tenantId: 1 );

    List<string?> tables = context.Model.GetEntityTypes().Select( type => type.GetTableName() ).Order( StringComparer.Ordinal ).ToList();

    // Existing tables of the repo (see repo-context.md) plus the ones of this user story.
    CollectionAssert.AreEqual( new[] { "TicketCategories", "TicketNotes", "TicketStatuses", "Tickets" }, tables );
}

private const string FAKECONNECTION = "Server=unused;Database=unused;TrustServerCertificate=True";

private static DbContextQuery NewQueryContext( int tenantId ) =>
    new( new DbContextOptionsBuilder<DbContextQuery>().UseSqlServer( FAKECONNECTION ).Options, new FakeTenantContext( tenantId ) );
```

- La consulta del test es la misma que usa el código (vive en `TicketQueries`). Un test que arma su propia consulta no prueba nada.
- La lista de tablas del modelo detecta navegaciones que arrastran tablas ajenas a la migración.

## 31. Fakes — `UnitTests/Fakes/Fakes.cs`, `TestData.cs`

Los fakes transversales (`FakeCurrentUser`, `FakeTenantContext`, `FixedTimeProvider`, `FakeUnitOfWork`) están en [cross-cutting.md](cross-cutting.md). Por feature se agregan el repositorio en memoria, el read service falso y los datos de ejemplo:

```csharp
internal sealed class InMemoryTicketRepository : ITicketRepository
{
    public List<Ticket> Items { get; } = [];

    public List<TicketCategory> Categories { get; } = TestData.AllCategories();

    public Task<Ticket?> GetByClientRequestIdAsync( int createdByUserId, Guid clientRequestId, CancellationToken cancellationToken = default ) =>
        Task.FromResult( Items.FirstOrDefault( ticket => ticket.CreatedByUserId == createdByUserId && ticket.ClientRequestId == clientRequestId ) );

    public Task<TicketCategory?> GetActiveCategoryAsync( int ticketCategoryId, CancellationToken cancellationToken = default ) =>
        Task.FromResult( Categories.FirstOrDefault( category => category.Id == ticketCategoryId && category.IsActive ) );

    public Task<TicketStatus> GetStatusAsync( int ticketStatusId, CancellationToken cancellationToken = default ) =>
        Task.FromResult( TestData.OpenStatus() );

    public void Add( Ticket ticket ) => Items.Add( ticket );
}
```

`TestData` crea los catálogos con reflexión, porque sus constructores son privados (solo EF los instancia):

```csharp
internal static class TestData
{
    public const int USERID = 1001;

    public static readonly Guid ClientRequestId = new( "3b8f1c2d-4e5a-4b6c-8d7e-9f0a1b2c3d4e" );

    /// <summary>2026-03-10 08:00 (UTC-5).</summary>
    public static readonly DateTimeOffset ServerTime = new( 2026, 3, 10, 8, 0, 0, TimeSpan.FromHours( -5 ) );

    public static CreateTicketCommand CreateCommand() =>
        new( ClientRequestId, TicketCategoryIds.HARDWARE, TicketPriority.High, "Pantalla rota",
            "La pantalla del portátil no enciende.", DueAt: null, Notes: ["Equipo asignado en la sede norte."] );

    public static TicketCategory Category( int id, bool isActive = true ) =>
        Catalog<TicketCategory>( id, $"CODE_{id}", $"Category {id}", isActive );

    public static TicketStatus OpenStatus() =>
        Catalog<TicketStatus>( TicketStatusIds.OPEN, TicketStatusCodes.OPEN, "Abierto", isActive: true );

    public static List<TicketCategory> AllCategories() =>
        [Category( TicketCategoryIds.HARDWARE ), Category( TicketCategoryIds.SOFTWARE ), Category( TicketCategoryIds.ACCESS )];

    public static Ticket NewTicket( string title = "Pantalla rota", TicketCategory? category = null ) =>
        Ticket.Create( ClientRequestId, USERID, category ?? Category( TicketCategoryIds.HARDWARE ), OpenStatus(),
            TicketPriority.High, title, "La pantalla del portátil no enciende.", dueAt: null, notes: [] );

    private static T Catalog<T>( int id, string code, string name, bool isActive ) where T : CatalogEntity
    {
        T value = (T)Activator.CreateInstance( typeof( T ), nonPublic: true )!;
        typeof( CatalogEntity ).GetProperty( nameof( CatalogEntity.Id ) )!.SetValue( value, id );
        typeof( CatalogEntity ).GetProperty( nameof( CatalogEntity.Code ) )!.SetValue( value, code );
        typeof( CatalogEntity ).GetProperty( nameof( CatalogEntity.Name ) )!.SetValue( value, name );
        typeof( CatalogEntity ).GetProperty( nameof( CatalogEntity.IsActive ) )!.SetValue( value, isActive );
        return value;
    }
}
```
