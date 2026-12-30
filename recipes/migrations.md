# Receta — Crear la migración completa

La herramienta **siempre crea la migración** de una feature que cambia tablas: `Up`, `Down`, índices, FK, restricciones y seeds. No puede ejecutarla: la aplica el usuario.

## 1. Qué entrega la IA y qué genera EF

Una migración de EF Core son tres archivos:

| Archivo | Quién lo escribe | Por qué |
|---|---|---|
| `<fecha>_<Nombre>.cs` (`Up` y `Down`) | **La IA**, completo | Sale de `data-model.md` |
| `<fecha>_<Nombre>.Designer.cs` | `dotnet ef migrations add` | Es una copia del modelo compilado. Escrito a mano queda mal |
| `<Contexto>ModelSnapshot.cs` | `dotnet ef migrations add` | EF compara contra él la próxima migración. Si está mal, la siguiente migración repite tablas |

La IA entrega su archivo en `implementation/migrations/<Nombre>.cs`, **fuera** de `Infrastructure/`. Si se copiara antes de correr el comando, habría dos clases con el mismo nombre y no compilaría.

## 2. Pasos del usuario

1. Copia todo el código, **menos** `implementation/migrations/`. Corre `dotnet build`.
2. Corre el comando. Crea los tres archivos:

   ```bash
   dotnet ef migrations add <Nombre> --project Infrastructure --startup-project API \
     --context DbContextCommands --output-dir Persistence/Migrations
   ```

3. Compara el `<fecha>_<Nombre>.cs` generado con el entregado. **La única diferencia esperada son los `InsertData`** (EF no conoce los seeds).
   - Sin otras diferencias: reemplaza el contenido del generado por el entregado. No toques los otros dos archivos.
   - Con otras diferencias: no reemplaces. Pega los dos a la IA. La estructura que genera EF es la correcta, porque sale del modelo compilado; la IA corrige su versión o el modelo.
4. Verifica y aplica:

   ```bash
   dotnet build
   dotnet ef migrations has-pending-model-changes --project Infrastructure --startup-project API --context DbContextCommands
   dotnet ef migrations script --idempotent --project Infrastructure --startup-project API --context DbContextCommands
   dotnet ef database update --project Infrastructure --startup-project API --context DbContextCommands
   ```

`has-pending-model-changes` compara el modelo con el snapshot. **No** revisa el `Up`: por eso el paso 3 es obligatorio.

## 3. Ejemplo completo

Migración del ejemplo `Ticket`. Generada por EF con los seeds agregados, aplicada y probada en SQL Server.

```csharp
using System;
using Microsoft.EntityFrameworkCore.Migrations;

#nullable disable

namespace Infrastructure.Persistence.Migrations
{
    /// <inheritdoc />
    public partial class CreateTickets : Migration
    {
        /// <inheritdoc />
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.EnsureSchema(
                name: "sample");

            migrationBuilder.CreateTable(
                name: "TicketCategories",
                schema: "sample",
                columns: table => new
                {
                    Id = table.Column<int>(type: "int", nullable: false),
                    Code = table.Column<string>(type: "nvarchar(50)", maxLength: 50, nullable: false),
                    Name = table.Column<string>(type: "nvarchar(100)", maxLength: 100, nullable: false),
                    Description = table.Column<string>(type: "nvarchar(250)", maxLength: 250, nullable: true),
                    IsActive = table.Column<bool>(type: "bit", nullable: false)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_TicketCategories", x => x.Id);
                });

            migrationBuilder.CreateTable(
                name: "TicketStatuses",
                schema: "sample",
                columns: table => new
                {
                    Id = table.Column<int>(type: "int", nullable: false),
                    Code = table.Column<string>(type: "nvarchar(50)", maxLength: 50, nullable: false),
                    Name = table.Column<string>(type: "nvarchar(100)", maxLength: 100, nullable: false),
                    Description = table.Column<string>(type: "nvarchar(250)", maxLength: 250, nullable: true),
                    IsActive = table.Column<bool>(type: "bit", nullable: false)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_TicketStatuses", x => x.Id);
                });

            // Seed written by hand (not HasData): fixed Ids that must match Domain.Tickets.TicketCategoryIds and
            // Domain.Tickets.TicketStatusIds. The snapshot does not know these rows: any change needs a new migration.
            migrationBuilder.InsertData(
                schema: "sample",
                table: "TicketCategories",
                columns: ["Id", "Code", "Name", "Description", "IsActive"],
                values: new object[,]
                {
                    { 1, "HARDWARE", "Equipo", null, true },
                    { 2, "SOFTWARE", "Aplicaciones", null, true },
                    { 3, "ACCESS", "Accesos", null, true },
                });

            migrationBuilder.InsertData(
                schema: "sample",
                table: "TicketStatuses",
                columns: ["Id", "Code", "Name", "Description", "IsActive"],
                values: new object[,]
                {
                    { 1, "OPEN", "Abierto", "Ticket registrado por el usuario.", true },
                });

            migrationBuilder.CreateTable(
                name: "Tickets",
                schema: "sample",
                columns: table => new
                {
                    Id = table.Column<int>(type: "int", nullable: false)
                        .Annotation("SqlServer:Identity", "1, 1"),
                    ClientRequestId = table.Column<Guid>(type: "uniqueidentifier", nullable: false),
                    TicketCategoryId = table.Column<int>(type: "int", nullable: false),
                    TicketStatusId = table.Column<int>(type: "int", nullable: false),
                    Priority = table.Column<int>(type: "int", nullable: false),
                    Title = table.Column<string>(type: "nvarchar(150)", maxLength: 150, nullable: false),
                    Description = table.Column<string>(type: "nvarchar(2000)", maxLength: 2000, nullable: false),
                    DueAt = table.Column<DateTime>(type: "datetime2", nullable: true),
                    CreatedByUserId = table.Column<int>(type: "int", nullable: false),
                    AssignedToUserId = table.Column<int>(type: "int", nullable: true),
                    TenantId = table.Column<int>(type: "int", nullable: false),
                    Audit_CreationUser = table.Column<string>(type: "nvarchar(100)", maxLength: 100, nullable: true),
                    Audit_CreationDate = table.Column<DateTime>(type: "datetime2", nullable: true),
                    Audit_CreationLocalDate = table.Column<DateTime>(type: "datetime2", nullable: true),
                    Audit_CreationDeviceDate = table.Column<DateTimeOffset>(type: "datetimeoffset", nullable: true),
                    Audit_LastModificationUser = table.Column<string>(type: "nvarchar(100)", maxLength: 100, nullable: true),
                    Audit_LastModificationDate = table.Column<DateTime>(type: "datetime2", nullable: true),
                    Audit_LastModificationLocalDate = table.Column<DateTime>(type: "datetime2", nullable: true),
                    Audit_LastModificationDeviceDate = table.Column<DateTimeOffset>(type: "datetimeoffset", nullable: true),
                    Audit_Deleted = table.Column<bool>(type: "bit", nullable: false, defaultValue: false)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_Tickets", x => x.Id);
                    table.ForeignKey(
                        name: "FK_Tickets_TicketCategories_TicketCategoryId",
                        column: x => x.TicketCategoryId,
                        principalSchema: "sample",
                        principalTable: "TicketCategories",
                        principalColumn: "Id",
                        onDelete: ReferentialAction.Restrict);
                    table.ForeignKey(
                        name: "FK_Tickets_TicketStatuses_TicketStatusId",
                        column: x => x.TicketStatusId,
                        principalSchema: "sample",
                        principalTable: "TicketStatuses",
                        principalColumn: "Id",
                        onDelete: ReferentialAction.Restrict);
                });

            migrationBuilder.CreateTable(
                name: "TicketNotes",
                schema: "sample",
                columns: table => new
                {
                    Id = table.Column<int>(type: "int", nullable: false)
                        .Annotation("SqlServer:Identity", "1, 1"),
                    TicketId = table.Column<int>(type: "int", nullable: false),
                    Text = table.Column<string>(type: "nvarchar(500)", maxLength: 500, nullable: false),
                    TenantId = table.Column<int>(type: "int", nullable: false),
                    Audit_CreationUser = table.Column<string>(type: "nvarchar(100)", maxLength: 100, nullable: true),
                    Audit_CreationDate = table.Column<DateTime>(type: "datetime2", nullable: true),
                    Audit_CreationLocalDate = table.Column<DateTime>(type: "datetime2", nullable: true),
                    Audit_CreationDeviceDate = table.Column<DateTimeOffset>(type: "datetimeoffset", nullable: true),
                    Audit_LastModificationUser = table.Column<string>(type: "nvarchar(100)", maxLength: 100, nullable: true),
                    Audit_LastModificationDate = table.Column<DateTime>(type: "datetime2", nullable: true),
                    Audit_LastModificationLocalDate = table.Column<DateTime>(type: "datetime2", nullable: true),
                    Audit_LastModificationDeviceDate = table.Column<DateTimeOffset>(type: "datetimeoffset", nullable: true),
                    Audit_Deleted = table.Column<bool>(type: "bit", nullable: false, defaultValue: false)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_TicketNotes", x => x.Id);
                    table.ForeignKey(
                        name: "FK_TicketNotes_Tickets_TicketId",
                        column: x => x.TicketId,
                        principalSchema: "sample",
                        principalTable: "Tickets",
                        principalColumn: "Id",
                        onDelete: ReferentialAction.Cascade);
                });

            migrationBuilder.CreateIndex(
                name: "IX_TicketCategories_Code",
                schema: "sample",
                table: "TicketCategories",
                column: "Code",
                unique: true);

            migrationBuilder.CreateIndex(
                name: "IX_TicketNotes_TicketId",
                schema: "sample",
                table: "TicketNotes",
                column: "TicketId");

            migrationBuilder.CreateIndex(
                name: "IX_Tickets_CreatedByUserId_Audit_CreationDate",
                schema: "sample",
                table: "Tickets",
                columns: new[] { "CreatedByUserId", "Audit_CreationDate" });

            migrationBuilder.CreateIndex(
                name: "IX_Tickets_TicketCategoryId",
                schema: "sample",
                table: "Tickets",
                column: "TicketCategoryId");

            migrationBuilder.CreateIndex(
                name: "IX_Tickets_TicketStatusId",
                schema: "sample",
                table: "Tickets",
                column: "TicketStatusId");

            migrationBuilder.CreateIndex(
                name: "UX_Tickets_CreatedBy_ClientRequestId",
                schema: "sample",
                table: "Tickets",
                columns: new[] { "CreatedByUserId", "ClientRequestId" },
                unique: true,
                filter: "[Audit_Deleted] = 0");

            migrationBuilder.CreateIndex(
                name: "IX_TicketStatuses_Code",
                schema: "sample",
                table: "TicketStatuses",
                column: "Code",
                unique: true);
        }

        /// <inheritdoc />
        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropTable(
                name: "TicketNotes",
                schema: "sample");

            migrationBuilder.DropTable(
                name: "Tickets",
                schema: "sample");

            migrationBuilder.DropTable(
                name: "TicketCategories",
                schema: "sample");

            migrationBuilder.DropTable(
                name: "TicketStatuses",
                schema: "sample");
        }
    }
}
```

## 4. Cómo se escribe desde `data-model.md`

Orden de `Up`:

1. `EnsureSchema`, si el servicio usa esquema propio.
2. `CreateTable` de los catálogos.
3. `InsertData` de los catálogos.
4. `CreateTable` del agregado y después sus hijas (una tabla se crea después de las que referencia).
5. `CreateIndex`, ordenados por nombre de tabla.

`Down` elimina las tablas en orden inverso: hijas, agregado, catálogos.

| Modelo | Columna |
|---|---|
| `int` / `int?` | `int`, `nullable: false` / `true` |
| Id de entidad auditable | `int` con `.Annotation("SqlServer:Identity", "1, 1")` |
| Id de catálogo | `int` **sin** identidad (`ValueGeneratedNever`) |
| `string` con `HasMaxLength(n)` | `nvarchar(n)`, `maxLength: n` |
| `DateTime` / `DateTimeOffset` | `datetime2` / `datetimeoffset` |
| `DateOnly` / `TimeOnly` | `date` / `time` |
| `bool`, `Guid`, enum | `bit`, `uniqueidentifier`, `int` |
| `decimal` con `HasPrecision(p, s)` | `decimal(p,s)`, `precision: p, scale: s` |

| Elemento | Nombre |
|---|---|
| PK | `PK_<Tabla>` |
| FK | `FK_<Tabla>_<TablaReferida>_<Columna>` |
| Índice por convención | `IX_<Tabla>_<Columna>[_<Columna>]` |
| Índice único de negocio | El `HasDatabaseName` de la configuración (`UX_…`), con `filter: "[Audit_Deleted] = 0"` |
| Restricción | `CK_<Tabla>_<Regla>`, con `table.CheckConstraint(...)` |

EF crea un índice por cada FK que no sea ya la primera columna de otro índice.

## 5. Cambios sobre tablas existentes

- **Columna obligatoria en tabla con datos**: se crea nullable, se llena con `migrationBuilder.Sql(...)` y luego `AlterColumn` a `nullable: false`. El valor de relleno lo decide el usuario.
- **Renombrar**: `RenameColumn` o `RenameTable`. EF puede proponer borrar y crear, lo que **pierde los datos**: se corrige a mano.
- **Borrar columna o tabla**: necesita aprobación explícita del usuario en la spec. `Down` recrea la estructura, no los datos; se advierte.
- **Nuevo valor de catálogo**: migración nueva con `InsertData`. Nunca se edita una migración ya aplicada.

## 6. Checklist

- [ ] Crea o cambia solo las tablas del plan sección 8.
- [ ] Cada columna, índice, FK y restricción de `data-model.md` aparece.
- [ ] Todas las operaciones llevan `schema:`, si el servicio usa esquema.
- [ ] Los Ids de los seeds son iguales a las constantes `<Catalogo>Ids`.
- [ ] `Down` deshace todo lo de `Up`.
- [ ] No hay `HasData`.
