# Constitution — Backend .NET

> Reglas no negociables para toda feature de backend implementada con este SDD.
> Aplica a los microservicios con arquitectura en capas del backend .NET.
> Un API gateway tiene otra estructura y queda fuera de alcance.

**Version**: 2.0.0 | **Ratified**: 2026-11-23 | **Last Amended**: 2026-12-30

## Cómo leer este documento

- Las palabras MUST, MUST NOT, SHOULD, SHOULD NOT y MAY siguen el significado de RFC 2119.
- Cada principio tiene un ID (`C-01`, `C-02`…). El `plan.md` de cada feature MUST verificar cada ID en su sección "Constitution check".
- La implementación de referencia es el ejemplo `Ticket` de [reference/](reference/README.md). El detalle de cada patrón está en [architecture/service-blueprint.md](architecture/service-blueprint.md) y el de cada capacidad opcional, en [recipes/](recipes/README.md).
- Si el repo destino no cumple una regla, la diferencia se anota en su ficha (`repo-context.md`). Una diferencia anotada NO es un permiso: el código nuevo MUST cumplir esta constitution.

---

## Principios

### C-01. Arquitectura en capas

Cada microservicio tiene cuatro capas en proyectos separados: `Domain`, `Application`, `Infrastructure` y `API`.

- `Domain` MUST NOT tener `PackageReference` ni `ProjectReference`. Solo la BCL.
- `Application` MUST depender solo de `Domain`. MUST NOT referenciar `Infrastructure`, `API`, EF Core ni ASP.NET Core.
- `Infrastructure` MUST depender solo de `Application` y `Domain`. MUST NOT referenciar `API`.
- `API` es el composition root: referencia `Application` e `Infrastructure`. La telemetría y los health checks viven en `API/Extensions/`.
- Toda clase de `Infrastructure` que implementa una interfaz de `Application` o `Domain` MUST ser `internal sealed`. Excepción: los `DbContext`.
- Los tests de `UnitTests/Architecture/` imponen estas reglas. Un test de arquitectura que falla MUST corregirse en el código. MUST NOT desactivarse ni modificarse para que el build pase.

### C-02. Reglas de negocio en el dominio

- Las reglas de negocio MUST vivir en la entidad raíz del agregado. El handler orquesta: carga, llama al dominio y guarda.
- Las entidades MUST tener setters privados, constructor privado para EF Core y una factoría estática con nombre de negocio (`Register()`, `Create()`, `Start()`…).
- Las colecciones MUST exponerse como `IReadOnlyCollection<T>` sobre un campo `List<T>` privado.
- Las clases concretas MUST ser `sealed`.
- Una regla de negocio violada MUST lanzar `DomainException` con mensaje del `.resx` y código estable.
- Las constantes de dominio (longitudes, límites) MUST declararse en la entidad y reutilizarse en validadores y configuraciones de EF.
- Toda constante **nueva** MUST escribirse en mayúsculas sin separadores (`TITLEMAXLENGTH`), como exige el `.editorconfig`. Una constante compartida que ya existe en el repo (`ErrorCodes.ValidationError`, `SectionName`) MUST usarse con su nombre actual: renombrarla no es parte de una feature.

### C-03. CQRS con dispatcher propio

- Los casos de uso MUST ser commands (`ICommand<T>`) o queries (`IQuery<T>`) enviados con `ISender.Send(...)`.
- MUST NOT usarse MediatR (licencia comercial desde v13).
- Commands y queries MUST ser `sealed record`. Sus nombres MUST terminar en `Command` o `Query`.
- El handler MUST llamarse `<Request>Handler`, MUST ser `internal sealed` y MUST estar en el mismo archivo y namespace que su request.
- Un command MUST terminar con un único `IUnitOfWork.SaveChangesAsync`. Si hay cache, la invalida después de guardar.
- Una query MUST NOT modificar estado. MUST leer con un read service sobre `DbContextQuery` (NoTracking, réplica) y proyectar directo al DTO.
- Una lectura que alimenta una escritura MUST usar el repositorio de escritura (`DbContextCommands`), nunca el read service.
- Los commands y queries MUST NOT recibir el usuario autenticado en el request. El usuario sale de `ICurrentUser`.

### C-04. Validación de entrada

- Cada command y query MUST tener un validador de FluentValidation llamado `<Request>Validator`, `internal sealed`, en el mismo namespace.
- Los campos del request SHOULD ser nullable, para que un valor faltante sea un error de validación (400) y no un default silencioso.
- Cada regla MUST declarar su mensaje con `WithMessage(ApplicationMessages.X)` y su código con `WithErrorCode(...)`.
- El orden de las reglas define el `code` y el `title` de la respuesta: gana la primera regla que falla. Si la spec define un orden de precedencia, el validador MUST declarar las reglas en ese orden.
- Una validación que necesita base de datos (por ejemplo, "el tipo existe y está activo") MUST ir en el handler, no en el validador.

### C-05. Contrato de errores

- Los errores MUST responder en ProblemDetails (RFC 9457) con `title` (mensaje en español para el usuario), `status`, `code` (estable), `traceId` y, en validación, `errors` por campo.
- Los errores MUST lanzarse como excepciones de `Application.Exceptions` o `DomainException`. MUST NOT devolverse códigos HTTP a mano desde un handler o controller.
- Mapa de excepciones a HTTP: `ValidationException` y `BadRequestException` = 400, `UnauthorizedException` = 401, `ForbiddenException` = 403, `NotFoundException` = 404, `ConflictException` = 409, `DomainException` y `BusinessRuleException` = 422, `ExternalServiceException` = 502, `OperationFailedException` y no controladas = 500.
- Los códigos de error de una feature MUST declararse como constantes en `Domain/<Agregado>/<Agregado>ErrorCodes.cs`, en `UPPER_SNAKE_CASE` con el prefijo del agregado (`TICKET_CATEGORY_INVALID`). Son contrato con el front: MUST NOT renombrarse.
- Los códigos genéricos (`VALIDATION_ERROR`, `NOT_FOUND`, `CONFLICT`…) están en `Application/Exceptions/ErrorCodes.cs`.

### C-06. Identidad, roles y seguridad

- El usuario MUST tomarse del token con `ICurrentUser` (claim `nameid`). Si el claim falta o no es válido: 401.
- Un recurso que no pertenece al usuario MUST responder 404, no 403. 403 confirma que el recurso existe.
- Los roles que ejecutan cada acción, con el valor exacto del claim, MUST pedirse al usuario en el intake. MUST NOT suponerse ni tomarse de los ejemplos (`Role A` y `Role B` son marcadores).
- Los permisos por rol MUST resolverse con una política de autorización en `API/Authorization/AuthorizationPolicies.cs`, con roles de `AppRoles`. El handler MAY repetir la verificación como segunda barrera.
- Un endpoint donde el usuario es el destino de la acción (por ejemplo, alguien que ajusta el registro de otro usuario) MUST exigir rol, validar el alcance y registrar al actor.
- MUST NOT haber secretos en el repositorio: ni en `appsettings*.json`, ni en código, ni en ejemplos. Los secretos van en Key Vault o en user-secrets.
- La IA MUST NOT pedir, repetir ni escribir el valor de un secreto. Trabaja solo con el nombre de la llave.

### C-07. Multi-tenant y tiempo

- Toda entidad de negocio MUST heredar de `AuditableBaseEntity`. El interceptor llena `TenantId` y `Audit_*`. Los handlers MUST NOT asignarlos.
- Cada creación y cada modificación MUST guardar tres fechas: servidor en UTC (`…Date`), hora local del tenant (`…LocalDate`) y hora del dispositivo con su offset (`…DeviceDate`).
- Toda escritura (`POST`, `PUT`, `PATCH`, `DELETE`) MUST exigir el header `X-Device-Timestamp`, en todos los servicios y sin excepciones. Si falta o es inválido: 400 `DEVICE_TIMESTAMP_INVALID`. Lo impone un filtro global ([receta](recipes/audit-and-device.md)).
- La hora del dispositivo solo se guarda. MUST NOT decidir una regla de negocio.
- El filtro global de tenant y de borrado lógico MUST aplicar a toda consulta. Ignorarlo (`IgnoreQueryFilters`) MUST justificarse en la spec y en un comentario, y MUST mantener la condición de borrado lógico explícita.
- El borrado MUST ser lógico (`Audit_Deleted = 1`). Quién y cuándo borró queda en las columnas de modificación.
- Los catálogos globales MUST heredar de `CatalogEntity`: sin tenant ni auditoría.
- La hora actual MUST obtenerse de `TimeProvider` inyectado. MUST NOT usarse `DateTime.Now`, `DateTime.UtcNow` ni `DateTimeOffset.UtcNow`.
- Las fechas de negocio MUST guardarse en hora local del tenant, sin offset (`TenantTimeExtensions`).
- Los requests MUST recibir instantes como `DateTimeOffset`, para comparar sin depender del offset del dispositivo.

### C-08. Persistencia y migraciones

- `DbContextCommands` MUST ser el único dueño de las migraciones.
- Cada servicio MUST usar su propia tabla de historial `__EFMigrationsHistory_<Servicio>`. La base de datos puede ser compartida entre servicios.
- Cada servicio MUST tener su propio esquema, definido una sola vez con `HasDefaultSchema`. Pasar tablas existentes a un esquema es una migración aparte, aprobada por el usuario.
- Las cadenas de conexión MUST resolverse con `DatabaseConnection` ([receta](recipes/database.md)).
- Cada historia de usuario MUST crear solo sus tablas, en su propia migración. Una migración que arrastra tablas ajenas MUST corregirse antes de aplicarse.
- Los nombres de tabla MUST estar en plural.
- Los catálogos MUST sembrarse a mano en la migración con `InsertData` e Ids fijos. MUST NOT usarse `HasData` ni sembrar desde `Program`. Los Ids fijos MUST tener constantes en Domain (`<Catalogo>Ids`).
- El mapeo MUST hacerse con `IEntityTypeConfiguration<T>` en `Infrastructure/Persistence/Configurations/`. Las entidades auditables MUST llamar `ConfigureAuditableEntity()` y los catálogos `ConfigureCatalogEntity()`.
- Una regla de unicidad MUST respaldarse con un índice único filtrado (`[Audit_Deleted] = 0`).
- Las referencias a entidades de otro servicio (por ejemplo, el Id del usuario) MUST ser columnas sin FK ni navegación.
- Una feature que cambia tablas MUST entregar su migración **completa** (`Up`, `Down`, índices, FK, restricciones y seeds), aunque la herramienta no pueda ejecutarla. El `.Designer.cs` y el snapshot los genera `dotnet ef` ([receta](recipes/migrations.md)).
- La API MAY aplicar migraciones al arrancar solo con la bandera `Database:ApplyMigrationsOnStartup`, que MUST ser `false` por defecto.
- Toda migración MUST leerse antes de aplicarse. Una migración ya aplicada MUST NOT editarse.

### C-09. Contrato HTTP

- Los endpoints MUST ser controllers en `API/Controllers/v<N>/`, `sealed`, con `[ApiController]`, `[ApiVersion]` y ruta `api/v{version:apiVersion}/<recurso-plural-kebab-case>`.
- Un controller MUST recibir solo `ISender` en el constructor y MUST NOT contener lógica: traduce HTTP a command o query y devuelve el resultado.
- Las acciones sobre un recurso MUST modelarse como subrecurso: `POST /{id}/activate`.
- Respuestas exitosas: 200 con el recurso, 201 al crear, 204 sin cuerpo. El 201 lleva `Location` solo si existe el endpoint de lectura del recurso.
- Cada acción MUST declarar sus `[ProducesResponseType]` y documentar sus códigos de error en `<response>`.
- Los enums MUST serializarse como texto `UPPER_SNAKE_CASE`, nunca como número.
- Un command que el front puede reintentar MUST recibir un `clientRequestId` (Guid) con índice único. El reintento responde 200 con el recurso existente.
- Las listas que crecen MUST paginarse con `PagedQuery<T>` y responder `PagedResult<T>`.

### C-10. Mensajes e idioma

- Código, identificadores, nombres de tablas y columnas, comentarios, logs y tests MUST estar en inglés.
- Los mensajes para el usuario MUST estar en español y MUST salir de archivos `.resx`: `DomainMessages`, `ApplicationMessages` y `ApiMessages`. Llaves en inglés, valores en español.
- MUST NOT haber mensajes para el usuario escritos en el código.
- Los mensajes técnicos (configuración faltante, error de un servicio externo) quedan en inglés en el código y nunca llegan al usuario.

### C-11. Tests

- Los tests MUST usar MSTest, en el proyecto `UnitTests`, organizados en `Architecture/`, `Domain/`, `Application/` e `Infrastructure/`.
- Test-first: cada escenario de la spec MUST tener al menos un test que falla antes de implementar y pasa después.
- Los tests MUST nombrarse `Metodo_Escenario_ResultadoEsperado` en inglés (`Handle_Now_RegistersWithServerTimeAndTokenData`) y seguir Arrange / Act / Assert.
- `Domain/`: reglas del agregado, sin mocks.
- `Application/`: handlers con fakes de `UnitTests/Fakes/` y validadores (códigos, mensajes y orden de precedencia).
- `Infrastructure/`: traducción a SQL de filtros, índices, constraints y modelo de EF.
- MUST NOT usarse FluentAssertions (licencia comercial desde v8). Se usa `Assert` de MSTest.
- Un escenario que necesita HTTP o base de datos real MUST cubrirse con un test de integración si el repo tiene el proyecto `IntegrationTests` ([receta](recipes/integration-tests.md)). Si no lo tiene, MUST documentarse como verificación manual en `verification.md`.

### C-12. Dependencias y licencias

- Las versiones de paquetes MUST definirse en `Directory.Packages.props` (Central Package Management). Los `.csproj` MUST NOT llevar versión.
- Toda dependencia nueva MUST tener su licencia verificada y registrada en `research.md` antes de agregarse.
- MUST NOT agregarse sin aprobación explícita: MediatR (v13+), AutoMapper (v15+), FluentAssertions (v8+), MassTransit (v9+).
- Una capacidad que tiene [receta](recipes/README.md) MUST implementarse con ella. Los paquetes que lista una receta ya tienen la licencia verificada.
- El mapeo entre entidades y DTOs MUST ser manual (métodos `ToDto()`).

### C-13. Alcance explícito y TODOs

- Lo que la spec deja fuera de alcance y afecta al código MUST quedar como comentario `TODO(<tema>)` en el punto exacto donde irá, con lo que falta y de qué depende. Ejemplo: `TODO(hierarchy)`, `TODO(availability)`.
- MUST NOT implementarse nada que la spec no pida.

### C-14. Calidad del build

- `dotnet build` MUST terminar sin errores ni warnings (`TreatWarningsAsErrors` está activo).
- `dotnet test` MUST pasar completo, incluidos los tests de arquitectura.
- El código MUST respetar el `.editorconfig` del repo.
- En `Application` e `Infrastructure`, los `await` MUST usar `.ConfigureAwait( false )`.
- Toda firma asíncrona MUST recibir y propagar `CancellationToken`.

---

## Stack fijo

| Área | Decisión |
|---|---|
| Runtime | .NET 10, C# `latest` |
| Arquitectura | Clean Architecture + CQRS, un microservicio por repo |
| HTTP | Controllers + `Asp.Versioning.Mvc`, OpenAPI + Scalar |
| Dispatcher | `ISender` propio con behaviors de logging y validación |
| Validación | FluentValidation |
| Persistencia | EF Core 10 sobre SQL Server. `DbContextCommands` (escritura) y `DbContextQuery` (lectura, réplica) |
| Cache | HybridCache (memoria + Redis opcional) con invalidación por etiquetas |
| Auth | JWT del servicio de autenticación, validado con `JwtBearer` |
| Tenancy | Multi-tenant por header `X-Tenant` con filtro global |
| Telemetría | `ILogger` + OpenTelemetry, exporta a Application Insights |
| Archivos | Azure Blob Storage privado con URL firmadas |
| Secretos | Azure Key Vault; user-secrets en local |
| Local | LocalDB |
| Tests | MSTest; integración con `WebApplicationFactory` y LocalDB |

## Decisiones pendientes

Una spec que toca uno de estos temas MUST marcarlo `[NEEDS CLARIFICATION]`. La decisión se toma en la fase Clarify y MUST NOT inventarse.

| ID | Tema | Estado actual |
|---|---|---|
| P-01 | Mensajería entre microservicios | `[PENDIENTE]`. Hoy no hay broker ni outbox. |
| P-02 | Plataforma de despliegue, pipeline y migration bundle | `[PENDIENTE]`. Los manifiestos de despliegue y los `*.yml` no se tocan. |
| P-03 | Tests de integración | Resuelta en 2.0.0: [receta](recipes/integration-tests.md). Dónde corren en el pipeline sigue `[PENDIENTE]` |
| P-04 | Tenant desde el token en lugar del header | `[PENDIENTE]` |
| P-05 | Concurrencia optimista (`rowversion`) | `[PENDIENTE]` |
| P-06 | Notificaciones en tiempo real (SignalR) | `[PENDIENTE]` |
| P-07 | Almacenamiento de archivos | Resuelta en 2.0.0: [receta](recipes/blob-storage.md) |

## Gobierno

- Esta constitution prevalece sobre cualquier otra guía, plantilla o README cuando hay contradicción.
- Toda enmienda MUST registrarse en el historial de abajo y subir la versión:
  - MAJOR: se elimina o cambia el sentido de un principio.
  - MINOR: se agrega un principio o una regla.
  - PATCH: aclaración de redacción sin cambio de sentido.
- Una enmienda que cambia una regla impuesta por tests de arquitectura MUST actualizar esos tests en cada repo, y MUST anotarse en la ficha de cada repo (`repo-context.md`) hasta que todos la adopten.
- Una regla que no aplica a un caso legítimo se discute y se enmienda. MUST NOT ignorarse en silencio.

## Historial

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-23 | Versión inicial. |
| 2.0.0 | 2026-12-30 | Tres fechas de auditoría y `X-Device-Timestamp` obligatorio en toda escritura (C-07). Esquema propio, `DatabaseConnection`, migración completa entregada por la herramienta y migraciones al arrancar solo con bandera (C-08). Constantes nuevas en mayúsculas (C-02). Roles pedidos al usuario y secretos fuera de la conversación (C-06). Recetas por capacidad (C-12). Se retira Aspire. P-03 y P-07 resueltas. |
