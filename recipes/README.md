# Recetas por capacidad

Cada receta explica cómo agregar **una** capacidad a un microservicio, aunque el repo no la tenga hoy.
La feature usa solo las recetas que necesita: no se agrega una capacidad "por si acaso" (constitution C-13).

## 1. Qué receta usar

| Si la feature necesita… | Receta | Se reconoce en el repo por |
|---|---|---|
| Guardar quién, cuándo y desde qué hora de dispositivo se escribe un dato | [audit-and-device.md](audit-and-device.md) | `Application/Abstractions/Device/IDeviceContext.cs` |
| Esquema propio, cadenas de conexión, contextos de lectura y escritura, migraciones al arrancar | [database.md](database.md) | `Infrastructure/Persistence/SqlServerSetup.cs`, `DatabaseConnection.cs` |
| Crear o cambiar tablas y sembrar catálogos | [migrations.md](migrations.md) | `Infrastructure/Persistence/Migrations/` |
| Subir, leer o borrar archivos (Azure Blob Storage) | [blob-storage.md](blob-storage.md) | `Infrastructure/Storage/` |
| Leer secretos (Azure Key Vault o user-secrets) | [key-vault.md](key-vault.md) | `API/Extensions/VaultExtension.cs` |
| Guardar lecturas en cache (memoria y Redis) | [cache.md](cache.md) | `Application/Abstractions/Caching/ICacheService.cs` |
| Llamar una API externa u otro microservicio | [external-http.md](external-http.md) | `AddHttpClient` en `Infrastructure/DependencyInjection.cs` |
| Restringir por rol o leer el usuario del token | [auth-and-roles.md](auth-and-roles.md) | `API/Authorization/AuthorizationPolicies.cs` |
| Separar datos por tenant y usar su hora local | [tenancy.md](tenancy.md) | `Infrastructure/Tenancy/TenantContext.cs` |
| Listas paginadas, con o sin búsqueda | [pagination-and-search.md](pagination-and-search.md) | `Application/Common/Pagination/` |
| Evitar que dos solicitudes simultáneas rompan una regla | [resource-lock.md](resource-lock.md) | `sp_getapplock` en `Infrastructure/Persistence/` |
| Guardar un punto del mapa | [geography.md](geography.md) | `UseNetTopologySuite()` |
| Tests contra la API real y SQL Server | [integration-tests.md](integration-tests.md) | `IntegrationTests/` |
| Logs, trazas, métricas, health checks, CORS, versionado, OpenAPI | [api-host.md](api-host.md) | `API/Extensions/ObservabilityExtensions.cs` |

Si la feature necesita una capacidad que no está aquí (mensajería, tiempo real, tareas programadas…), es una decisión pendiente: se pregunta en Clarify y se registra en `research.md`. No se inventa.

## 2. Cómo se aplican

1. **¿El repo ya la tiene?** Se revisa la ficha del repo. Si existe, se usa la pieza del repo con **sus** nombres: no se reescribe ni se duplica.
2. **Si no la tiene**, el plan la lista en la sección 2.1 y `tasks.md` la crea en la fase 0, en una tarea propia, con el código de la receta.
3. **Si la tiene a medias** o distinta, el agente pide el archivo real antes de tocarlo.

## 3. Nombres que se reemplazan

El código de las recetas compila en un servicio de ejemplo. Al copiarlo se cambia:

| En la receta | Se reemplaza por |
|---|---|
| `Sample`, `sample` (`UseSampleSqlServer`, `__EFMigrationsHistory_Sample`, esquema `sample`) | Nombre corto del servicio |
| `MainDb`, `MainDbReadOnly` | Nombres reales de las cadenas de conexión |
| `AppDbContext` | Clase base real del modelo de EF |
| `Ticket`, `Tickets`, `TicketFile`… | Agregado y feature reales |
| `Role A`, `Role B`, `ROLEA`, `ROLEB` | Roles que dio el usuario |
| `T1`, `T2` | Tenants reales |

## 4. Reglas comunes

- **Constantes**: las nuevas van en mayúsculas sin guiones (`SECTIONNAME`, `TITLEMAXLENGTH`), como exige el `.editorconfig`. Una constante compartida que ya existe conserva su nombre (`ErrorCodes.ValidationError`, `SectionName`): renombrarla rompe el repo.
- **Secretos**: la receta solo nombra la llave. El valor lo pone el usuario en Key Vault o user-secrets. La IA MUST NOT pedirlo, y el usuario no debe pegarlo en la conversación.
- **Paquetes**: la versión va en `Directory.Packages.props`. Las versiones de las recetas son las verificadas; si el repo ya tiene otra, manda la del repo.
- **Capas**: la interfaz va en `Application/Abstractions/`, la implementación `internal sealed` en `Infrastructure/`, el registro en `Infrastructure/DependencyInjection.cs`.
