# Ficha del repo: [Repo]

<!--
  La herramienta no ve el repo. Esta ficha le dice lo que necesita saber de él.
  La escribe el agente en la ronda 2 del intake (process/00-intake.md) con lo que pega el usuario; el usuario la confirma.
  El usuario la guarda para la siguiente HU del mismo repo. Contiene datos internos: MUST NOT subirse a un repositorio público.
  Sin ficha no hay plan. Un dato que no se sabe se escribe "No sé" y se pregunta. Nunca lleva secretos.
-->

| Campo | Valor |
|---|---|
| Repo | `[Repo]` |
| Solución | `[Nombre].sln` o `.slnx` |
| Servicio (nombre corto) | `[Servicio]` (se usa en `Use<Servicio>SqlServer` y en la tabla de historial) |
| Esquema de base de datos | [`esquema`, o `dbo` / "Sin esquema propio": ver sección 4] |
| Tabla de historial de migraciones | `__EFMigrationsHistory_[Servicio]` o `__EFMigrationsHistory` (por defecto: riesgo de choque, ver sección 4) |
| Sección de configuración del servicio | [Ej.: `ConnectionStrings:<Nombre>`] |
| Última actualización | [AAAA-MM-DD] |

## 1. Piezas transversales

Marca las que el repo ya tiene. Las que falten y la feature necesite las crea la fase 0 de las tareas, con el código de [reference/cross-cutting.md](../reference/cross-cutting.md) o de su [receta](../recipes/README.md).

| Pieza | Ruta esperada | ¿Existe? |
|---|---|---|
| Dispatcher propio (`ISender`, `ICommand`, `IQuery`) y behaviors de logging y validación | `Application/Abstractions/Messaging/`, `Application/Behaviors/` | [Sí/No] |
| Excepciones de aplicación (`AppException` y derivadas) | `Application/Exceptions/ApplicationExceptions.cs` | [Sí/No] |
| `ErrorCodes` genéricos | `Application/Exceptions/ErrorCodes.cs` | [Sí/No] |
| `DomainException` con `Code` | `Domain/Common/DomainException.cs` | [Sí/No] |
| `AuditableBaseEntity` con las tres fechas (`…Date`, `…LocalDate`, `…DeviceDate`) | `Domain/Common/AuditableBaseEntity.cs` | [Sí/No/Sin las tres fechas] |
| Header `X-Device-Timestamp` obligatorio en escrituras | `API/Filters/DeviceTimestampFilter.cs`, `Infrastructure/Device/DeviceContext.cs` | [Sí/No] |
| `CatalogEntity` | `Domain/Common/CatalogEntity.cs` | [Sí/No] |
| `ConfigureAuditableEntity` / `ConfigureCatalogEntity` | `Infrastructure/Persistence/Configurations/AuditableEntityConfiguration.cs` | [Sí/No] |
| `ICurrentUser` con `Role` | `Application/Abstractions/Authentication/ICurrentUser.cs` | [Sí/No/Sin `Role`] |
| `AppRoles` | `Application/Abstractions/Authentication/AppRoles.cs` | [Sí/No] |
| `AuthorizationPolicies` y su registro | `API/Authorization/AuthorizationPolicies.cs`, `API/Extensions/AuthenticationExtensions.cs` | [Sí/No] |
| `ITenantContext` y `TenantTimeExtensions` | `Application/Abstractions/Tenancy/` | [Sí/No/Sin `TenantTimeExtensions`] |
| Paginación (`PagedQuery`, `PagedResult`, `PaginationRules`, `ToPagedResultAsync`) | `Application/Common/Pagination/`, `Infrastructure/Persistence/Queries/PaginationExtensions.cs` | [Sí/No] |
| Mensajes en `.resx` (`DomainMessages`, `ApplicationMessages`) con clases generadas en el build | `Domain/Resources/`, `Application/Resources/`, `Directory.Build.targets` | [Sí/No] |
| `DbContextCommands` traduce violación de índice único a `ConflictException` | `Infrastructure/Persistence/Contexts/DbContextCommands.cs` | [Sí/No] |
| Esquema y tabla de historial propios (`SqlServerSetup`) | `Infrastructure/Persistence/SqlServerSetup.cs` | [Sí/No/Sin esquema] |
| `DatabaseConnection` | `Infrastructure/Persistence/DatabaseConnection.cs` | [Sí/No] |
| Tests de arquitectura | `UnitTests/Architecture/` | [Sí/No] |
| Fakes de test (`FakeCurrentUser`, `FakeTenantContext`, `FakeDeviceContext`, `FixedTimeProvider`, `FakeUnitOfWork`) | `UnitTests/Fakes/Fakes.cs` | [Sí/No] |

### 1.1 Capacidades

| Capacidad | ¿Existe? | Nombre real en el repo |
|---|---|---|
| Archivos (Blob Storage) | [Sí/No] | [Interfaz y clase] |
| Key Vault | [Sí/No] | |
| Cache | [Sí/No] | [Firma de `GetOrCreateAsync`] |
| Clientes HTTP externos | [Sí/No] | |
| Bloqueo por recurso | [Sí/No] | |
| Geografía | [Sí/No] | |
| Migraciones al arrancar | [Sí/No] | |
| Tests de integración | [Sí/No] | |

## 2. Contexto de datos

| Dato | Valor |
|---|---|
| Clase base del modelo | [`AppDbContext`] |
| Contexto de escritura | [`DbContextCommands`] |
| Contexto de lectura | [`DbContextQuery`] |
| Tablas que ya existen | [Lista de tablas, o "Ninguna"] |
| Última migración | [`<fecha>_<Nombre>`, o "Ninguna"] |

## 3. Features y archivos existentes

<!-- Lo que la feature nueva podría tocar. Si la feature modifica uno de estos archivos, el agente pedirá su contenido. -->

| Feature o archivo | Qué hace | Ruta |
|---|---|---|
| | | |

Roles que llegan en el token (claim `role`), con el valor exacto que dio el usuario: [lista].

## 4. Diferencias con la constitution

<!-- Lo que el repo hace distinto a la constitution. No es un permiso: el código nuevo cumple la constitution. -->

| Tema | Cómo está en el repo | Riesgo |
|---|---|---|
| | | |
