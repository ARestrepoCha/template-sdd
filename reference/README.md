# Implementación de referencia: `Ticket`

Ejemplo completo de una feature construida con el patrón estándar, capa por capa.
La herramienta no ve los repos: **antes de escribir un archivo, lee aquí su equivalente** y sigue su forma (nombres, comentarios, orden de las reglas, manejo de errores).

Es un ejemplo **inventado** (solicitudes de soporte) para mostrar el patrón. Sus reglas de negocio no son reglas de ninguna feature real: no las copies, copia la forma.

## 1. La feature de ejemplo

Un usuario con `Role A` o `Role B` registra una solicitud de soporte (ticket) y consulta las suyas.

| Endpoint | Qué hace | Política |
|---|---|---|
| `POST /api/v1/tickets` | Registra un ticket. Idempotente por `clientRequestId`: 201 si lo crea, 200 si ya existía | `TicketCreate` |
| `GET /api/v1/tickets?page=&pageSize=` | Mis tickets, del más reciente al más antiguo, paginados | `TicketCreate` |
| `GET /api/v1/ticket-categories` | Categorías activas, ordenadas por nombre | `TicketCreate` |

Reglas del registro:

| Regla | Código | Dónde vive |
|---|---|---|
| `clientRequestId` distinto de vacío; categoría positiva; prioridad `LOW` o `HIGH`; título de 1 a 150 y descripción de 1 a 2000 caracteres después de recortar | `VALIDATION_ERROR` | Validador (y dominio) |
| Fecha límite opcional: posterior a ahora y como máximo `Ticket:MaxDueDays` días adelante (por defecto 30, rango 1 a 90) | `TICKET_DUE_DATE_INVALID` | Validador (con `TimeProvider` y options) |
| Máximo 5 notas; cada nota de 1 a 500 caracteres | `TICKET_NOTES_INVALID` | Validador y dominio |
| La categoría existe y está activa | `TICKET_CATEGORY_INVALID` | Handler (consulta la base) y dominio |
| Rol distinto de `Role A` o `Role B` | `FORBIDDEN` | Política y handler |
| Error inesperado | `TICKET_CREATE_FAILED` (500) | Handler |

Precedencia de la validación: `VALIDATION_ERROR` > `TICKET_DUE_DATE_INVALID` > `TICKET_NOTES_INVALID`.
Fuera de alcance: asignar el ticket a un agente (`TODO(assignment)`).

## 2. Archivos

Numerados como el mapa de archivos de [../architecture/service-blueprint.md](../architecture/service-blueprint.md) sección 2.

| # | Archivo | Dónde está el ejemplo |
|---|---|---|
| 1 a 6 | Agregado, códigos de error, puerto de escritura, catálogos, entidad hija, mensajes de dominio | [domain.md](domain.md) |
| 7 a 15 | DTOs, puerto de lectura, options, reglas de validación, command y handler, validador, queries, mensajes | [application.md](application.md) |
| 16 a 22 | Configuraciones EF, queries compartidas, repositorio, read service, `DbSet`, DI, migración (código en [../recipes/migrations.md](../recipes/migrations.md)) | [infrastructure.md](infrastructure.md) |
| 23 a 26 | Controllers, política, `API.http`, `appsettings.json` | [api.md](api.md) |
| 27 a 31 | Tests de dominio, handler, validador, persistencia, fakes | [tests.md](tests.md) |
| — | Piezas transversales que ya existen en los repos (firmas) o que se portan si faltan (código completo) | [cross-cutting.md](cross-cutting.md) |

## 3. Convenciones visibles en el ejemplo

- Espacios dentro de los paréntesis: `Method( arg )` (`.editorconfig` de los repos).
- `sealed` en todo lo que no se hereda. Handlers, validadores, repositorios y read services `internal sealed`.
- `.ConfigureAwait( false )` en cada `await` de Application e Infrastructure.
- Comentarios y nombres en inglés. Textos para el usuario solo en `.resx`, en español.
- Constantes nuevas en mayúsculas sin separadores: `TITLEMAXLENGTH`.
- Constantes de longitud en la entidad, reutilizadas por el validador y la configuración EF.
