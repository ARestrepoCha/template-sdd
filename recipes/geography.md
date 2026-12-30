# Receta — Puntos en el mapa (`geography`)

Para guardar una ubicación y poder calcular distancias en SQL Server. Si solo se muestra la coordenada, bastan dos columnas `decimal(9,6)` y no hace falta esta receta.

## 1. Paquete

| Paquete | Versión verificada | Licencia | Proyecto |
|---|---|---|---|
| `Microsoft.EntityFrameworkCore.SqlServer.NetTopologySuite` | 10.0.10 | MIT (`NetTopologySuite`: BSD-3-Clause) | Infrastructure |

## 2. Código

`Domain/Common/GeoPoint.cs` (el dominio no conoce la librería espacial):

```csharp
namespace Domain.Common;

/// <summary>Point on the map (WGS84). The domain does not depend on the spatial library.</summary>
public readonly record struct GeoPoint( double Latitude, double Longitude )
{
    public const double MAXLATITUDE = 90;
    public const double MAXLONGITUDE = 180;

    public static bool IsValid( double latitude, double longitude ) =>
        latitude is >= -MAXLATITUDE and <= MAXLATITUDE
        && longitude is >= -MAXLONGITUDE and <= MAXLONGITUDE;
}
```

`Infrastructure/Persistence/Configurations/GeographyConversion.cs`:

```csharp
using Domain.Common;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using NetTopologySuite.Geometries;

namespace Infrastructure.Persistence.Configurations;

/// <summary>Stores a <see cref="GeoPoint"/> as a SQL Server <c>geography</c> point: SRID 4326, X = longitude, Y = latitude.</summary>
internal static class GeographyConversion
{
    public const int SRID = 4326;

    public static PropertyBuilder<GeoPoint> HasGeographyPoint( this PropertyBuilder<GeoPoint> property ) =>
        property
            .HasColumnType( "geography" )
            .HasConversion( point => ToGeography( point ), geography => ToGeoPoint( geography ) );

    internal static Point ToGeography( GeoPoint point ) => new( point.Longitude, point.Latitude ) { SRID = SRID };

    internal static GeoPoint ToGeoPoint( Point geography ) => new( geography.Y, geography.X );
}
```

En `SqlServerSetup`, dentro de la configuración de SQL Server: `sqlServer.UseNetTopologySuite();`

En la configuración de la entidad:

```csharp
builder.Property( place => place.Location ).HasGeographyPoint().IsRequired();
```

En la migración, la columna es `table.Column<Point>(type: "geography", nullable: false)`, con `using NetTopologySuite.Geometries;`.

## 3. Reglas

- **X es longitud, Y es latitud.** Invertirlas es el error más común y no falla: guarda otro lugar.
- SRID siempre 4326.
- El validador usa `GeoPoint.IsValid` y rechaza valores nulos.
- Con el conversor, las funciones espaciales (`Distance`) no se traducen sobre `GeoPoint`. Si la spec pide distancias, se decide en `research.md`.

## 4. Tests

```csharp
using Domain.Common;
using Infrastructure.Persistence.Configurations;
using Microsoft.EntityFrameworkCore;

namespace UnitTests.Infrastructure;

[TestClass]
public sealed class GeographyConversionTests
{
    private static readonly GeoPoint Place = new( Latitude: 40.4168, Longitude: -3.7038 );

    [TestMethod]
    public void ToGeography_KeepsLongitudeInXAndLatitudeInY()
    {
        var geography = GeographyConversion.ToGeography( Place );

        Assert.AreEqual( Place.Longitude, geography.X );
        Assert.AreEqual( Place.Latitude, geography.Y );
        Assert.AreEqual( GeographyConversion.SRID, geography.SRID );
        Assert.AreEqual( Place, GeographyConversion.ToGeoPoint( geography ) );
    }

    [TestMethod]
    public void HasGeographyPoint_MapsAGeographyColumn()
    {
        using PlacesContext context = new();

        Assert.AreEqual( "geography", context.Model.FindEntityType( typeof( PlaceRow ) )!.FindProperty( nameof( PlaceRow.Location ) )!.GetColumnType() );
    }

    private sealed class PlaceRow
    {
        public int Id { get; set; }

        public GeoPoint Location { get; set; }
    }

    private sealed class PlacesContext : DbContext
    {
        protected override void OnConfiguring( DbContextOptionsBuilder optionsBuilder ) =>
            optionsBuilder.UseSqlServer( "Server=unused;Database=unused", sqlServer => sqlServer.UseNetTopologySuite() );

        protected override void OnModelCreating( ModelBuilder modelBuilder ) =>
            modelBuilder.Entity<PlaceRow>().Property( place => place.Location ).HasGeographyPoint();
    }
}
```
