# Service blueprint — cómo se construye una feature

> Patrón estándar para implementar una feature de backend en cualquier microservicio en capas.
> Referencia: el ejemplo `Ticket` de [../reference/](../reference/README.md). Antes de escribir un archivo, lee su ejemplo completo.
> La herramienta no ve el repo destino: lo que se sabe de él está en su ficha (`repo-context.md`).
> Las reglas están en [../constitution.md](../constitution.md). Este documento muestra dónde y cómo se aplican.
> Una capacidad extra (archivos, cache, API externa…) tiene su receta en [../recipes/](../recipes/README.md).

## 1. Estructura de un repo

```
<Repo>/
  <Solucion>.sln | .slnx
  Directory.Build.props       net10.0, Nullable, TreatWarningsAsErrors, idioma neutral
  Directory.Build.targets     genera las clases de Resources/*.resx en el build
  Directory.Packages.props    Central Package Management: todas las versiones
  .editorconfig               estilo obligatorio (espacios dentro de paréntesis)
  Domain/                     entidades, reglas, puertos de escritura, códigos de error
  Application/                commands, queries, validadores, DTOs, puertos de lectura
  Infrastructure/             EF Core, migraciones, cache, identidad, tenant, clientes HTTP
  API/                        controllers, autorización, filtros, ProblemDetails, telemetría, OpenAPI (composition root)
  UnitTests/                  Architecture/, Domain/, Application/, Infrastructure/, Api/, Fakes/
  IntegrationTests/           opcional: API real sobre SQL Server temporal
```

### 1.1 Dónde va cada cosa

| Si escribes… | Va en |
|---|---|
| Un endpoint | `API/Controllers/v1/<Feature>Controller.cs` |
| Una política de autorización | `API/Authorization/AuthorizationPolicies.cs`, registrada en `API/Extensions/AuthenticationExtensions.cs` |
| Un filtro HTTP | `API/Filters/` |
| Una extensión de arranque | `API/Extensions/` |
| Una clase de configuración del host | `API/Configuration/` |
| Una escritura (caso de uso) | `Application/Features/<Feature>/Commands/<Accion>/` |
| Una lectura (caso de uso) | `Application/Features/<Feature>/Queries/<Consulta>/` |
| Un DTO o las options de la feature | `Application/Features/<Feature>/` |
| La interfaz de algo externo (archivos, API, cache) | `Application/Abstractions/<Tema>/` |
| La implementación de algo externo | `Infrastructure/<Tema>/`, `internal sealed` |
| Una entidad, un catálogo o una regla | `Domain/<Feature>/` |
| La interfaz de un repositorio de escritura | `Domain/<Feature>/I<Agregado>Repository.cs` |
| El mapeo de una tabla | `Infrastructure/Persistence/Configurations/` |
| Un repositorio o un read service | `Infrastructure/Persistence/Repositories/`, `ReadServices/` |
| Una migración | `Infrastructure/Persistence/Migrations/` |
| Un mensaje para el usuario | `DomainMessages.resx`, `ApplicationMessages.resx` o `ApiMessages.resx`, según la capa que lo usa |
| El registro de una dependencia | `Infrastructure/DependencyInjection.cs`. Handlers y validadores se registran solos |

## 2. Mapa de archivos de una feature

`<Agregado>` en singular (`Ticket`). `<Feature>` en plural (`Tickets`). `<Accion>` es el verbo del caso de uso (`CreateTicket`).
"Nuevo" se entrega completo; "Modificar" se entrega como fragmento si el usuario no pegó el archivo actual.

| # | Archivo | Acción típica | Responsabilidad | Referencia |
|---|---|---|---|---|
| 1 | `Domain/<Feature>/<Agregado>.cs` | Nuevo | Raíz del agregado: estado, factoría, reglas, constantes de longitud | [domain.md](../reference/domain.md) §1 |
| 2 | `Domain/<Feature>/<Agregado>ErrorCodes.cs` | Nuevo | Códigos de error de la feature (contrato con el front) | [domain.md](../reference/domain.md) §2 |
| 3 | `Domain/<Feature>/I<Agregado>Repository.cs` | Nuevo | Puerto de escritura: solo lo que el command necesita | [domain.md](../reference/domain.md) §3 |
| 4 | `Domain/<Feature>/<Catalogo>.cs` | Nuevo | Catálogo (`CatalogEntity`) + clase `<Catalogo>Ids` con Ids fijos | [domain.md](../reference/domain.md) §4 |
| 5 | `Domain/<Feature>/<EntidadHija>.cs` | Nuevo | Entidad hija u objeto de valor con su validación | [domain.md](../reference/domain.md) §5 |
| 6 | `Domain/Resources/DomainMessages.resx` | Modificar | Mensajes de las reglas de dominio | [domain.md](../reference/domain.md) §6 |
| 7 | `Application/Features/<Feature>/<Agregado>Dto.cs` | Nuevo | DTOs de salida y métodos `ToDto()` | [application.md](../reference/application.md) §7 |
| 8 | `Application/Features/<Feature>/I<Agregado>ReadService.cs` | Nuevo | Puerto de lectura y records de lectura | [application.md](../reference/application.md) §8 |
| 9 | `Application/Features/<Feature>/<Agregado>Options.cs` | Nuevo | Parámetros configurables con `[Range]` y `SECTIONNAME` | [application.md](../reference/application.md) §9 |
| 10 | `Application/Features/<Feature>/<Agregado>ValidationRules.cs` | Nuevo | Extensiones de FluentValidation para códigos repetidos | [application.md](../reference/application.md) §10 |
| 11 | `Application/Features/<Feature>/Commands/<Accion>/<Accion>Command.cs` | Nuevo | Record del command + resultado + handler `internal sealed` | [application.md](../reference/application.md) §11 |
| 12 | `Application/Features/<Feature>/Commands/<Accion>/<Accion>CommandValidator.cs` | Nuevo | Validador con orden de precedencia | [application.md](../reference/application.md) §12 |
| 13 | `Application/Features/<Feature>/Queries/<Consulta>/<Consulta>Query.cs` | Nuevo | Record de la query + handler | [application.md](../reference/application.md) §13 |
| 14 | `Application/Features/<Feature>/Queries/<Consulta>/<Consulta>QueryValidator.cs` | Nuevo | Validador de la query (aunque esté vacío) | [application.md](../reference/application.md) §14 |
| 15 | `Application/Resources/ApplicationMessages.resx` | Modificar | Mensajes de validación y de aplicación | [application.md](../reference/application.md) §15 |
| 16 | `Infrastructure/Persistence/Configurations/<Entidad>Configuration.cs` | Nuevo | Mapeo Fluent API, índices, constraints, relaciones | [infrastructure.md](../reference/infrastructure.md) §16 |
| 17 | `Infrastructure/Persistence/Queries/<Agregado>Queries.cs` | Nuevo | Criterios `IQueryable` compartidos entre repositorio, read service y tests | [infrastructure.md](../reference/infrastructure.md) §17 |
| 18 | `Infrastructure/Persistence/Repositories/<Agregado>Repository.cs` | Nuevo | Implementa el puerto de escritura sobre `DbContextCommands` | [infrastructure.md](../reference/infrastructure.md) §18 |
| 19 | `Infrastructure/Persistence/ReadServices/<Agregado>ReadService.cs` | Nuevo | Implementa el puerto de lectura sobre `DbContextQuery` | [infrastructure.md](../reference/infrastructure.md) §19 |
| 20 | `Infrastructure/Persistence/Contexts/AppDbContext.cs` | Modificar | Un `DbSet` por entidad nueva | [infrastructure.md](../reference/infrastructure.md) §20 |
| 21 | `Infrastructure/DependencyInjection.cs` | Modificar | Registrar repositorio, read service y options | [infrastructure.md](../reference/infrastructure.md) §21 |
| 22 | `Infrastructure/Persistence/Migrations/<fecha>_<Nombre>.cs` | Nuevo | Migración completa de la HU: `Up`, `Down`, índices y seeds. La escribe la herramienta; `dotnet ef` genera el Designer y el snapshot | [migrations.md](../recipes/migrations.md) |
| 23 | `API/Controllers/v1/<Feature>Controller.cs` | Nuevo | Traduce HTTP a command o query | [api.md](../reference/api.md) §23 |
| 24 | `API/Authorization/AuthorizationPolicies.cs` + registro | Modificar | Política por rol, si la feature restringe roles | [api.md](../reference/api.md) §24 |
| 25 | `API/API.http` | Modificar | Requests de ejemplo para la verificación manual | [api.md](../reference/api.md) §25 |
| 26 | `API/appsettings.json` | Modificar | Sección de las options con valores por defecto (sin secretos) | [api.md](../reference/api.md) §26 |
| 27 | `UnitTests/Domain/<Agregado>Tests.cs` | Nuevo | Reglas del agregado | [tests.md](../reference/tests.md) §27 |
| 28 | `UnitTests/Application/<Accion>CommandHandlerTests.cs` | Nuevo | Handler con fakes | [tests.md](../reference/tests.md) §28 |
| 29 | `UnitTests/Application/<Accion>CommandValidatorTests.cs` | Nuevo | Códigos, mensajes y orden de precedencia | [tests.md](../reference/tests.md) §29 |
| 30 | `UnitTests/Infrastructure/PersistenceTests.cs` | Modificar (o Nuevo) | Tablas, índices, filtros y SQL generado | [tests.md](../reference/tests.md) §30 |
| 31 | `UnitTests/Fakes/Fakes.cs`, `TestData.cs` | Modificar | Repositorio en memoria, read service falso, datos de ejemplo | [tests.md](../reference/tests.md) §31 |
| 32 | `README.md` | Modificar | Tabla "Cómo validar que funciona", códigos de error, configuración | — |

Una feature no siempre necesita todas las filas. El `plan.md` declara cuáles aplican.

## 3. Patrones clave por capa

El código completo de cada patrón está en [../reference/](../reference/README.md). Lo esencial:

### 3.1 Domain

- La factoría del agregado recibe entidades ya cargadas (catálogos), no Ids sueltos.
- Los `<remarks>` del agregado listan sus reglas en lenguaje natural.
- Una regla que el front necesita distinguir lanza `DomainException( mensaje, <Agregado>ErrorCodes.X )`.
- Las entidades hijas solo se crean a través de la raíz. La regla de validez vive en la entidad (`IsValid`) y la reutiliza el validador.
- Nunca una navegación hacia tablas de otra historia de usuario: va como `TODO(<tema>)`.

### 3.2 Application

- Command con campos nullable: un valor que falta es un 400, no un valor por defecto silencioso.
- Pasos del handler en orden y comentados: idempotencia, reglas que necesitan la base, agregado, un solo `SaveChangesAsync`, manejo de la carrera del índice único, error 500 propio si la spec lo define.
- El usuario y el rol salen de `ICurrentUser`. El tenant y la hora local, de `ITenantContext` y `TimeProvider`.
- El validador declara las reglas en el orden de precedencia de la spec y lo documenta en el comentario de la clase.
- Las queries paginadas heredan de `PagedQuery<T>` y validan con `ValidPage` y `ValidPageSize`.

### 3.3 Infrastructure: lectura y escritura

| Lado | Contexto | Tracking | Uso |
|---|---|---|---|
| Escritura | `DbContextCommands` | Sí | Repositorio: carga el agregado con `Include` acotado |
| Lectura | `DbContextQuery` | `AsNoTracking()` | Read service: `Select` directo al DTO, `ToPagedResultAsync` para listas |

- El read service ordena por una clave única (desempate por `Id`) antes de paginar.
- El repositorio nunca expone `IQueryable`. Los criterios compartidos viven en `<Agregado>Queries`.

### 3.4 API

- Controller `sealed`, `[ApiController]`, `[ApiVersion]`, ruta `api/v{version:apiVersion}/<kebab-plural>`, `[Produces]`, política. Solo recibe `ISender`.
- Un `<response>` y un `[ProducesResponseType]` por cada código HTTP del contrato.

### 3.5 Tests

- MSTest, sin FluentAssertions, nombres `Metodo_Escenario_ResultadoEsperado`.
- Datos de los escenarios de la spec. Límites en el valor exacto y en el siguiente.
- El test de persistencia prueba la misma consulta que usa el código (`<Agregado>Queries`), con `ToQueryString()`.

## 4. Convenciones transversales ya resueltas

No se reimplementan: se usan. Sus firmas exactas están en [../reference/cross-cutting.md](../reference/cross-cutting.md).

| Tema | Dónde está en el repo |
|---|---|
| Dispatcher y behaviors | `Application/Abstractions/Messaging/`, `Application/Behaviors/` |
| Usuario actual y rol | `Application/Abstractions/Authentication/ICurrentUser.cs`, `AppRoles.cs` |
| Tenant y hora local | `Application/Abstractions/Tenancy/ITenantContext.cs`, `TenantTimeExtensions.cs` |
| Paginación | `Application/Common/Pagination/`, `Infrastructure/Persistence/Queries/PaginationExtensions.cs` |
| Excepciones y códigos genéricos | `Application/Exceptions/` |
| Traducción a ProblemDetails | `API/ExceptionHandling/GlobalExceptionHandler.cs` |
| Hora del dispositivo (`X-Device-Timestamp`) | `API/Filters/DeviceTimestampFilter.cs`, `Infrastructure/Device/DeviceContext.cs` |
| Esquema, historial y conexiones | `Infrastructure/Persistence/SqlServerSetup.cs`, `DatabaseConnection.cs` |
| Auditoría, tenant y borrado lógico | `Infrastructure/Persistence/Interceptors/AuditableEntityInterceptor.cs`, `AppDbContext.cs` |
| Serialización de enums | `API/Program.cs` (`JsonStringEnumConverter` con `SnakeCaseUpper`) |

Si la ficha del repo dice que falta una pieza que la feature necesita, portarla es una tarea explícita de la fase 0 del `tasks.md`, con el código de [../reference/cross-cutting.md](../reference/cross-cutting.md) o de su [receta](../recipes/README.md).

## 5. Comandos

Los ejecuta el usuario desde la raíz del repo destino. La herramienta los incluye en `MANIFEST.md` y en el checklist de `verification.md`.

```bash
# Build y tests
dotnet build
dotnet test

# Crear una migración (ver recipes/migrations.md: después se reemplaza el Up/Down por el entregado)
dotnet ef migrations add <Nombre> --project Infrastructure --startup-project API \
  --context DbContextCommands --output-dir Persistence/Migrations

# Verificar que el modelo y la última migración coinciden
dotnet ef migrations has-pending-model-changes --project Infrastructure --startup-project API --context DbContextCommands

# Quitar la última migración si arrastró tablas ajenas
dotnet ef migrations remove --project Infrastructure --startup-project API --context DbContextCommands

# Ejecutar la API
dotnet run --project API --launch-profile https
```

## 6. Checklist para cerrar una feature

- [ ] `dotnet build` sin warnings nuevos y `dotnet test` en verde, incluidos los tests de arquitectura (salida pegada por el usuario).
- [ ] Cada escenario de la spec tiene su test o su verificación manual documentada.
- [ ] Mensajes para el usuario en `.resx`. Ningún texto en español en el código.
- [ ] Códigos de error nuevos en `<Agregado>ErrorCodes.cs` y en el README del repo.
- [ ] La migración crea solo las tablas de la historia de usuario y fue revisada.
- [ ] Cada escritura exige `X-Device-Timestamp` y guarda las tres fechas de auditoría.
- [ ] Cada receta usada tiene su checklist completo.
- [ ] `DbSet`, repositorio, read service y options registrados.
- [ ] Nada fuera de alcance implementado. Cada pendiente tiene su `TODO(<tema>)`.
- [ ] `API/API.http` y la tabla "Cómo validar que funciona" del README actualizados.
- [ ] Sin secretos en `appsettings*.json`, en el código ni en `API.http`.
