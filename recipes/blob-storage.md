# Receta — Archivos en Azure Blob Storage

Para subir, leer o borrar archivos (imágenes, PDF). El contenedor es **privado**: el archivo se lee con una URL firmada de corta duración (SAS). La base guarda el nombre del blob, nunca la URL.

## 1. Preguntas que la spec debe responder

- Tipos permitidos y tamaño máximo por archivo.
- Cuántos archivos por registro.
- Quién puede subir, ver y borrar.
- ¿El archivo se sube antes de crear el registro o junto con él? Qué pasa con un archivo subido que nunca se asocia.

## 2. Paquete, configuración y secreto

| Paquete | Versión verificada | Licencia | Proyecto |
|---|---|---|---|
| `Azure.Storage.Blobs` | 12.30.2 | MIT | Infrastructure |

`API/appsettings.json`:

```json
"BlobStorage": {
  "ContainerName": "",
  "SasExpirationMinutes": 10,
  "MaxFileSizeMB": 5
}
```

Secreto: `ConnectionStrings:BlobStorage` (en Key Vault, `ConnectionStrings--BlobStorage`). MUST incluir `AccountKey`, que firma las URL. El contenedor lo crea el usuario antes de desplegar.
En local sirve el emulador Azurite, con la cadena `UseDevelopmentStorage=true`.

## 3. Application

`Application/Abstractions/Storage/IFileStorage.cs`:

```csharp
namespace Application.Abstractions.Storage;

/// <summary>Private file storage. The database keeps the blob name, never a full URL.</summary>
public interface IFileStorage
{
    /// <summary>Uploads a new blob. It never overwrites an existing one.</summary>
    Task UploadAsync( string blobName, Stream content, string contentType, CancellationToken cancellationToken = default );

    /// <returns>False when the blob did not exist.</returns>
    Task<bool> DeleteAsync( string blobName, CancellationToken cancellationToken = default );

    Task<bool> ExistsAsync( string blobName, CancellationToken cancellationToken = default );

    /// <summary>Short-lived read-only URL (SAS).</summary>
    string GetReadUrl( string blobName );
}
```

`Application/Abstractions/Storage/FileStorageOptions.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace Application.Abstractions.Storage;

/// <summary>Settings of the file storage. Section <c>BlobStorage</c>. The connection string is a secret and is not here.</summary>
public sealed class FileStorageOptions
{
    public const string SECTIONNAME = "BlobStorage";

    /// <summary>Hard limit used by the controller, which cannot read the settings in an attribute.</summary>
    public const int MAXFILESIZELIMITMB = 10;

    /// <summary>Private container. It must already exist.</summary>
    [Required]
    public string ContainerName { get; set; } = string.Empty;

    [Range( 1, 60 )]
    public int SasExpirationMinutes { get; set; } = 10;

    [Range( 1, MAXFILESIZELIMITMB )]
    public int MaxFileSizeMB { get; set; } = 5;

    public long MaxFileSizeBytes => MaxFileSizeMB * 1024L * 1024L;
}
```

`Application/Common/Files/AllowedFiles.cs` (deja solo los tipos de la spec):

```csharp
namespace Application.Common.Files;

/// <summary>
/// Allowed file types. The name and the content type are sent by the client and can lie: the signature (first bytes)
/// tells the real format. Keep only the types of the spec.
/// </summary>
public static class AllowedFiles
{
    /// <summary>Bytes needed to check the signature of any allowed type.</summary>
    public const int SIGNATUREMAXLENGTH = 8;

    public const int FILENAMEMAXLENGTH = 255;

    private static readonly Dictionary<string, (string[] Extensions, byte[] Signature)> Types = new( StringComparer.OrdinalIgnoreCase )
    {
        ["image/jpeg"] = ([".jpg", ".jpeg"], [0xFF, 0xD8, 0xFF]),
        ["image/png"] = ([".png"], [0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A]),
        ["application/pdf"] = ([".pdf"], [0x25, 0x50, 0x44, 0x46]),
    };

    /// <summary>True when the name fits and its extension matches the content type.</summary>
    public static bool IsAllowed( string? fileName, string? contentType ) =>
        !string.IsNullOrWhiteSpace( fileName ) && fileName.Length <= FILENAMEMAXLENGTH
        && contentType is not null && Types.TryGetValue( contentType, out var type )
        && type.Extensions.Contains( Path.GetExtension( fileName ), StringComparer.OrdinalIgnoreCase );

    /// <summary>True when the first bytes are the ones of the content type.</summary>
    public static bool MatchesSignature( string contentType, ReadOnlySpan<byte> header ) =>
        Types.TryGetValue( contentType, out var type ) && header.StartsWith( type.Signature );
}
```

## 4. Infrastructure

`Infrastructure/Storage/BlobFileStorage.cs`:

```csharp
using Application.Abstractions.Storage;
using Azure;
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;
using Azure.Storage.Sas;
using Microsoft.Extensions.Options;

namespace Infrastructure.Storage;

/// <summary><see cref="IFileStorage"/> over one private container of Azure Blob Storage.</summary>
internal sealed class BlobFileStorage(
    BlobContainerClient container,
    IOptions<FileStorageOptions> options,
    TimeProvider timeProvider ) : IFileStorage
{
    private static readonly TimeSpan ClockSkew = TimeSpan.FromMinutes( 5 );

    public async Task UploadAsync( string blobName, Stream content, string contentType, CancellationToken cancellationToken = default )
    {
        BlobUploadOptions upload = new()
        {
            HttpHeaders = new BlobHttpHeaders { ContentType = contentType },
            // Never overwrite: every upload has a new name.
            Conditions = new BlobRequestConditions { IfNoneMatch = ETag.All },
        };

        await container.GetBlobClient( blobName ).UploadAsync( content, upload, cancellationToken ).ConfigureAwait( false );
    }

    public async Task<bool> DeleteAsync( string blobName, CancellationToken cancellationToken = default )
    {
        Response<bool> response = await container.GetBlobClient( blobName )
            .DeleteIfExistsAsync( DeleteSnapshotsOption.IncludeSnapshots, cancellationToken: cancellationToken )
            .ConfigureAwait( false );

        return response.Value;
    }

    public async Task<bool> ExistsAsync( string blobName, CancellationToken cancellationToken = default )
    {
        Response<bool> response = await container.GetBlobClient( blobName ).ExistsAsync( cancellationToken ).ConfigureAwait( false );

        return response.Value;
    }

    public string GetReadUrl( string blobName )
    {
        BlobClient blob = container.GetBlobClient( blobName );

        if (!blob.CanGenerateSasUri)
            throw new InvalidOperationException( "The blob client cannot sign SAS URLs: the connection string must include the AccountKey." );

        DateTimeOffset now = timeProvider.GetUtcNow();

        BlobSasBuilder sas = new( BlobSasPermissions.Read, now.AddMinutes( options.Value.SasExpirationMinutes ) )
        {
            BlobContainerName = container.Name,
            BlobName = blobName,
            Resource = "b",
            StartsOn = now - ClockSkew,
        };

        return blob.GenerateSasUri( sas ).ToString();
    }
}
```

Registro en `Infrastructure/DependencyInjection.cs`, con `public const string BLOBSTORAGECONNECTIONNAME = "BlobStorage";`:

```csharp
private static IServiceCollection AddFileStorage( this IServiceCollection services, IConfiguration configuration )
{
    services.AddOptions<FileStorageOptions>()
        .Bind( configuration.GetSection( FileStorageOptions.SECTIONNAME ) )
        .ValidateDataAnnotations()
        .ValidateOnStart();

    // Secret: it comes from Key Vault or user-secrets. It must include the AccountKey to sign the read URLs.
    string? connection = configuration.GetConnectionString( BLOBSTORAGECONNECTIONNAME );
    if (string.IsNullOrWhiteSpace( connection ))
        throw new InvalidOperationException( $"Missing connection string 'ConnectionStrings:{BLOBSTORAGECONNECTIONNAME}'." );

    // The SDK clients are thread safe and meant to be reused for the whole life of the app.
    services.AddSingleton( serviceProvider => new BlobServiceClient( connection )
        .GetBlobContainerClient( serviceProvider.GetRequiredService<IOptions<FileStorageOptions>>().Value.ContainerName ) );
    services.AddSingleton<IFileStorage, BlobFileStorage>();

    return services;
}
```

## 5. Caso de uso: subir un archivo

`Application/Features/Tickets/Commands/UploadTicketFile/UploadTicketFileCommand.cs`:

```csharp
using Application.Abstractions.Authentication;
using Application.Abstractions.Messaging;
using Application.Abstractions.Storage;
using Application.Common.Files;
using Application.Exceptions;
using Application.Resources;
using Domain.Tickets;
using System.Globalization;

namespace Application.Features.Tickets.Commands.UploadTicketFile;

/// <summary>Uploads one file of the authenticated user. The caller owns the stream and disposes it.</summary>
public sealed record UploadTicketFileCommand( Stream? Content, string? FileName, string? ContentType, long? Length )
    : ICommand<TicketFileDto>;

/// <param name="BlobName">Name inside the private container. It is what the database stores.</param>
/// <param name="FileName">Original name, only to show it.</param>
/// <param name="ContentType">In lower case.</param>
public sealed record TicketFileDto( string BlobName, string FileName, string ContentType );

internal sealed class UploadTicketFileCommandHandler( IFileStorage storage, ICurrentUser currentUser )
    : ICommandHandler<UploadTicketFileCommand, TicketFileDto>
{
    public async Task<TicketFileDto> Handle( UploadTicketFileCommand request, CancellationToken cancellationToken )
    {
        string contentType = request.ContentType!.ToLowerInvariant();

        // 1. The signature is read and then the stream goes back to the start: copy it when it cannot seek.
        Stream content = request.Content!;
        await using MemoryStream? buffer = content.CanSeek ? null : new MemoryStream();

        if (buffer is not null)
        {
            await content.CopyToAsync( buffer, cancellationToken ).ConfigureAwait( false );
            content = buffer;
        }

        content.Position = 0;
        byte[] header = new byte[AllowedFiles.SIGNATUREMAXLENGTH];
        int read = await content.ReadAtLeastAsync( header, header.Length, throwOnEndOfStream: false, cancellationToken ).ConfigureAwait( false );
        content.Position = 0;

        if (!AllowedFiles.MatchesSignature( contentType, header.AsSpan( 0, read ) ))
            throw new BadRequestException( ApplicationMessages.TicketFileInvalid, TicketErrorCodes.FILEINVALID );

        // 2. Generated name under the prefix of the user: the name sent by the client never reaches the storage.
        string extension = Path.GetExtension( request.FileName! ).ToLowerInvariant();
        string blobName = string.Create( CultureInfo.InvariantCulture, $"{currentUser.UserId}/{Guid.NewGuid():N}{extension}" );

        await storage.UploadAsync( blobName, content, contentType, cancellationToken ).ConfigureAwait( false );

        return new TicketFileDto( blobName, request.FileName!, contentType );
    }
}
```

`UploadTicketFileCommandValidator.cs`, en la misma carpeta:

```csharp
using Application.Abstractions.Storage;
using Application.Common.Files;
using Application.Resources;
using Domain.Tickets;
using FluentValidation;
using Microsoft.Extensions.Options;

namespace Application.Features.Tickets.Commands.UploadTicketFile;

/// <summary><c>TICKET_FILE_INVALID</c>: missing, empty or too big file, or name and type not allowed. The handler checks the content.</summary>
internal sealed class UploadTicketFileCommandValidator : AbstractValidator<UploadTicketFileCommand>
{
    public UploadTicketFileCommandValidator( IOptions<FileStorageOptions> options )
    {
        ArgumentNullException.ThrowIfNull( options );

        long maxBytes = options.Value.MaxFileSizeBytes;

        RuleFor( command => command.Content )
            .NotNull()
            .WithErrorCode( TicketErrorCodes.FILEINVALID ).WithMessage( ApplicationMessages.TicketFileInvalid );

        RuleFor( command => command.Length )
            .Must( length => length is > 0 && length <= maxBytes )
            .WithErrorCode( TicketErrorCodes.FILEINVALID ).WithMessage( ApplicationMessages.TicketFileInvalid );

        RuleFor( command => command.FileName )
            .Must( ( command, fileName ) => AllowedFiles.IsAllowed( fileName, command.ContentType ) )
            .WithErrorCode( TicketErrorCodes.FILEINVALID ).WithMessage( ApplicationMessages.TicketFileInvalid );
    }
}
```

Código de error en `TicketErrorCodes` y mensaje en `ApplicationMessages.resx`:

```csharp
/// <summary>400: missing, empty or too big file, or a format that is not allowed.</summary>
public const string FILEINVALID = "TICKET_FILE_INVALID";
```

```xml
<data name="TicketFileInvalid" xml:space="preserve">
  <value>El archivo no es válido. Revisa el formato y el tamaño.</value>
</data>
```

`API/Controllers/v1/TicketFilesController.cs`:

```csharp
using API.Authorization;
using Application.Abstractions.Messaging;
using Application.Abstractions.Storage;
using Application.Features.Tickets.Commands.UploadTicketFile;
using Asp.Versioning;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace API.Controllers.v1;

/// <summary>Files of the tickets.</summary>
[ApiController]
[ApiVersion( "1.0" )]
[Route( "api/v{version:apiVersion}/ticket-files" )]
[Produces( "application/json" )]
[Authorize( Policy = AuthorizationPolicies.TICKETCREATE )]
public sealed class TicketFilesController( ISender sender ) : ControllerBase
{
    // Read before the body: the biggest allowed file plus room for the multipart headers.
    private const long MAXUPLOADREQUESTBYTES = (FileStorageOptions.MAXFILESIZELIMITMB * 1024L * 1024L) + (64 * 1024);

    /// <summary>Uploads one file.</summary>
    /// <response code="201">File uploaded.</response>
    /// <response code="400">TICKET_FILE_INVALID.</response>
    [HttpPost]
    [Consumes( "multipart/form-data" )]
    [RequestSizeLimit( MAXUPLOADREQUESTBYTES )]
    [RequestFormLimits( MultipartBodyLengthLimit = MAXUPLOADREQUESTBYTES )]
    [ProducesResponseType<TicketFileDto>( StatusCodes.Status201Created )]
    [ProducesResponseType<ValidationProblemDetails>( StatusCodes.Status400BadRequest )]
    [ProducesResponseType( StatusCodes.Status401Unauthorized )]
    [ProducesResponseType( StatusCodes.Status403Forbidden )]
    public async Task<ActionResult<TicketFileDto>> Upload( IFormFile? file, CancellationToken cancellationToken )
    {
        await using Stream? content = file?.OpenReadStream();

        TicketFileDto result = await sender.Send(
            new UploadTicketFileCommand( content, file?.FileName, file?.ContentType, file?.Length ),
            cancellationToken );

        return StatusCode( StatusCodes.Status201Created, result );
    }
}
```

## 6. Asociar, leer y borrar

- **Asociar**: la entidad hija guarda `BlobName`, `FileName` y `ContentType`. Antes de asociar, el handler MUST comprobar que `BlobName` empieza por el prefijo del usuario (`<userId>/`) y que `ExistsAsync` es verdadero. Sin esa comprobación, un usuario podría asociar el archivo de otro.
- **Leer**: el DTO lleva `IFileStorage.GetReadUrl( blobName )`. MUST NOT guardarse ni cachearse esa URL: vence.
- **Borrar**: primero `SaveChangesAsync`, después `DeleteAsync`. Al revés, un fallo de la base deja un registro que apunta a un archivo inexistente.

## 7. Tests

```csharp
using Application.Abstractions.Storage;

namespace UnitTests.Fakes;

internal sealed class FakeFileStorage : IFileStorage
{
    public Dictionary<string, byte[]> Blobs { get; } = new( StringComparer.Ordinal );

    public async Task UploadAsync( string blobName, Stream content, string contentType, CancellationToken cancellationToken = default )
    {
        using MemoryStream copy = new();
        await content.CopyToAsync( copy, cancellationToken );
        Blobs.Add( blobName, copy.ToArray() );
    }

    public Task<bool> DeleteAsync( string blobName, CancellationToken cancellationToken = default ) => Task.FromResult( Blobs.Remove( blobName ) );

    public Task<bool> ExistsAsync( string blobName, CancellationToken cancellationToken = default ) => Task.FromResult( Blobs.ContainsKey( blobName ) );

    public string GetReadUrl( string blobName ) => $"https://storage.example.test/{blobName}";
}
```

```csharp
using Application.Exceptions;
using Application.Features.Tickets.Commands.UploadTicketFile;
using Domain.Tickets;
using UnitTests.Fakes;

namespace UnitTests.Application;

[TestClass]
public sealed class UploadTicketFileCommandHandlerTests
{
    private static readonly byte[] Png = [0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A, 0x01, 0x02];

    private readonly FakeFileStorage _storage = new();

    [TestMethod]
    public async Task Handle_ValidFile_StoresTheWholeContentUnderTheUserPrefix()
    {
        using MemoryStream content = new( Png );

        TicketFileDto result = await NewHandler().Handle(
            new UploadTicketFileCommand( content, "../photo.PNG", "image/png", Png.Length ), CancellationToken.None );

        Assert.StartsWith( $"{TestData.USERID}/", result.BlobName );
        Assert.EndsWith( ".png", result.BlobName );
        Assert.DoesNotContain( "photo", result.BlobName, "The name of the client never reaches the storage." );
        CollectionAssert.AreEqual( Png, _storage.Blobs[result.BlobName], "The stream must be read from the start." );
    }

    [TestMethod]
    public async Task Handle_ContentDoesNotMatchTheType_ThrowsAndStoresNothing()
    {
        using MemoryStream content = new( "MZ not an image"u8.ToArray() );

        BadRequestException exception = await Assert.ThrowsExactlyAsync<BadRequestException>( () => NewHandler().Handle(
            new UploadTicketFileCommand( content, "photo.png", "image/png", 15 ), CancellationToken.None ) );

        Assert.AreEqual( TicketErrorCodes.FILEINVALID, exception.Code );
        Assert.IsEmpty( _storage.Blobs );
    }

    private UploadTicketFileCommandHandler NewHandler() => new( _storage, new FakeCurrentUser() );
}
```

Verificación manual: subir un archivo válido (201), uno con extensión cambiada (400) y uno que supere el tamaño.

## 8. Checklist

- [ ] El nombre del blob lo genera el servidor. El nombre del cliente es solo un dato para mostrar.
- [ ] Se valida tamaño, extensión, tipo **y** firma del contenido.
- [ ] El límite del controller cubre el máximo de `MaxFileSizeMB`.
- [ ] El contenedor es privado.
- [ ] La limpieza de archivos sin asociar está definida o queda como `TODO(orphan-files)`.
