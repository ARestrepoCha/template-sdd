# Plan: [NNN] [Nombre de la feature]

<!--
  Plantilla del plan técnico. Instrucciones completas en process/03-plan.md.
  - Describe CÓMO se implementa la spec aprobada, siguiendo architecture/service-blueprint.md.
  - No repite la spec: la referencia por ID (REQ-001, OOS-01, PRM-01…).
  - El detalle de datos va en data-model.md; el contrato HTTP en contracts.md; las decisiones técnicas en research.md.
  - Borra cada comentario HTML al completar su sección. Una sección que no aplica se elimina.
-->

| Campo | Valor |
|---|---|
| Spec | [spec.md](spec.md) versión [1.0.0] |
| Estado | `Draft` <!-- Draft | Approved --> |
| Versión | 0.1.0 |
| Creado | [AAAA-MM-DD] |
| Última actualización | [AAAA-MM-DD] |
| Constitution | versión [2.0.0] |

## 1. Resumen

<!-- Tres a cinco frases: qué se construye, en qué repo y con qué enfoque. -->

[Resumen]

## 2. Contexto técnico

| Tema | Valor |
|---|---|
| Repo destino | `[Repo]` <!-- confirma o corrige el repo propuesto en la spec --> |
| Ficha del repo | `repo-context.md` del [fecha de su última actualización] |
| Feature en el código | `[Tickets]` (`Domain/[Tickets]/`, `Application/Features/[Tickets]/`) |
| Agregado raíz | `[Ticket]` |
| Migración | `[CreateTickets]` |
| Esquema | `[esquema del servicio]` |
| Tabla de historial de migraciones | `[__EFMigrationsHistory_<Servicio>]` |
| Sección de configuración | `[Ticket]` |
| Política de autorización | `[TicketCreate]` |

### 2.1 Piezas transversales faltantes

<!--
  Revisa la sección 1 de la ficha del repo (repo-context.md).
  Lista solo las piezas que esta feature necesita y que el repo no tiene. Cada una será una tarea de portado.
  Incluye las capacidades que la feature usa y el repo no tiene (recipes/README.md).
  Si el repo tiene todo, escribe "Ninguna".
-->

| Pieza | Por qué la necesita la feature | Origen |
|---|---|---|
| [`Application/Common/Pagination/`] | [REQ-00X lista paginada] | `recipes/pagination-and-search.md` |

## 3. Constitution check

<!--
  Una fila por principio. Estado: Cumple | No aplica | Desviación.
  Una desviación MUST justificarse en la sección 12. Sin justificación, el plan no se aprueba.
-->

| Principio | Estado | Cómo se cumple en esta feature |
|---|---|---|
| C-01 Capas | | |
| C-02 Dominio | | |
| C-03 CQRS | | |
| C-04 Validación | | |
| C-05 Errores | | |
| C-06 Identidad y roles | | |
| C-07 Tenant y tiempo | | |
| C-08 Persistencia | | |
| C-09 HTTP | | |
| C-10 Mensajes e idioma | | |
| C-11 Tests | | |
| C-12 Dependencias | | |
| C-13 Alcance y TODOs | | |
| C-14 Build | | |

## 4. Archivos

<!--
  Usa la numeración de la tabla 2 de architecture/service-blueprint.md.
  Acción: Nuevo | Modificar. Ruta relativa a la raíz del repo destino.
-->

| # | Archivo | Acción | Contenido |
|---|---|---|---|
| 1 | `Domain/[Feature]/[Agregado].cs` | Nuevo | [Raíz del agregado con factoría `Register()`] |

## 5. Diseño por capa

### 5.1 Domain

<!-- Agregado, factoría o métodos, reglas que protege, entidades hijas, enums, constantes. El detalle de campos va en data-model.md. -->

- **`[Agregado]`**: [factoría y métodos]. Protege: [REQ-00X, REQ-00Y].
- **Constantes**: [`TITLEMAXLENGTH = 150`].
- **Enums**: [`TicketPriority { Low = 1, High = 2 }`].

### 5.2 Application

<!-- Un bloque por command o query. Pasos del handler en orden. -->

#### `[Accion]Command` → `[Resultado]`

- Campos: ver [contracts.md](contracts.md).
- Validador: reglas en el orden de la sección 6.1 de la spec.
- Pasos del handler:
  1. [Paso]
- Puertos que usa: [`ITicketRepository`, `IUnitOfWork`, `ICurrentUser`, `ITenantContext`].

#### `[Consulta]Query` → `[Dto]`

- Pasos del handler:
  1. [Paso]

### 5.3 Infrastructure

| Componente | Métodos | Notas |
|---|---|---|
| `[Agregado]Repository` | [`GetByClientRequestIdAsync`, `Add`] | [Sobre `DbContextCommands`] |
| `[Agregado]ReadService` | [`GetActiveCategoriesAsync`] | [Sobre `DbContextQuery`, `AsNoTracking`] |
| `[Agregado]Options` | [`MaxDueDays`] | [Sección `Ticket`] |

### 5.4 API

| Controller | Ruta base | Política | Acciones |
|---|---|---|---|
| `[Feature]Controller` | `api/v1/[recurso]` | `[Politica]` | [ver contracts.md] |

## 6. Mapa de errores

<!-- Un código por fila. Dónde se detecta, qué excepción se lanza, HTTP resultante y llave del .resx. -->

| Código | Se detecta en | Excepción | HTTP | Llave `.resx` |
|---|---|---|---|---|
| `[CODE]` | [Validador \| Handler \| Dominio] | [`BadRequestException`] | [400] | `[ApplicationMessages.X]` |

## 7. Configuración

| Clave | Valor por defecto | Rango | Parámetro de la spec |
|---|---|---|---|
| `[Ticket:MaxDueDays]` | [30] | [1 a 90] | PRM-01 |

## 8. Migración

| Campo | Valor |
|---|---|
| Nombre | `[CreateTickets]` |
| Tablas que crea | [`TicketCategories`, `Tickets`] |
| Tablas que MUST NOT aparecer | [Tablas de otras historias de usuario] |
| Seeds | [ver data-model.md] |
| Archivo que entrega la fase 6 | `implementation/migrations/[CreateTickets].cs`, completo |
| Migraciones previas necesarias | [`AddDeviceAudit` si el repo no guarda las tres fechas, o "Ninguna"] |

## 9. Pendientes en el código

<!-- Un ítem por exclusión de la spec que deja huella en el código (constitution C-13). -->

| Exclusión | Tag | Archivo | Dónde |
|---|---|---|---|
| OOS-01 | `TODO([tema])` | `[Archivo]` | [Antes de buscar el existente] |

## 10. Trazabilidad y verificación

<!--
  Una fila por escenario de la spec. Ningún escenario queda sin fila.
  Capa: dónde vive la regla. Tipo: Domain | Application | Validator | Infrastructure | Manual.
  Test: Clase.Metodo (nombre en inglés, constitution C-11).
  Manual: referencia a algo que existe o que una tarea crea (request de API.http o fila de la tabla
  "Cómo validar que funciona" del README). Si es una propiedad de diseño, dilo: "Revisión de diseño: ...".
-->

| Escenario | Regla en | Tipo | Test o verificación |
|---|---|---|---|
| REQ-001-S1 | [Política `X`] | [Manual] | [README "Cómo validar que funciona", fila "Token con otro rol"] |

### 10.1 Requisitos no funcionales

<!-- Una fila por NFR de la spec. Mecanismo: decisión técnica, índice, patrón o principio que lo garantiza. -->

| NFR | Mecanismo | Verificación |
|---|---|---|
| NFR-01 [Tema] | [Índice único, TD-01…] | [`Clase.Metodo` o revisión de diseño] |

## 11. Riesgos

| Riesgo | Mitigación |
|---|---|
| [La migración arrastra tablas ajenas por una navegación] | [No agregar la navegación X; revisar el archivo generado] |

## 12. Desviaciones justificadas

<!-- Solo si el constitution check tiene una fila "Desviación". Si no, borra la sección. -->

| Principio | Desviación | Por qué es necesaria | Alternativa descartada |
|---|---|---|---|

## 13. Gate del plan

- [ ] Cada principio de la constitution tiene estado y justificación.
- [ ] Cada escenario de la spec tiene fila en la sección 10.
- [ ] Cada NFR de la spec tiene mecanismo y verificación en la sección 10.1.
- [ ] Cada verificación manual apunta a algo que existe o que una tarea crea.
- [ ] Cada código de error de la spec tiene fila en la sección 6.
- [ ] Cada parámetro de la spec tiene fila en la sección 7.
- [ ] Cada exclusión que afecta al código tiene fila en la sección 9.
- [ ] Cada archivo de la sección 4 tiene referencia en el blueprint.
- [ ] Las piezas transversales faltantes están listadas.
- [ ] `research.md`, `data-model.md` y `contracts.md` existen o están justificados como innecesarios.
- [ ] Ninguna decisión técnica contradice la spec. Si la spec está incompleta, se volvió a Clarify.

## 14. Aprobación

| Fecha | Aprobado por | Versión | Comentario |
|---|---|---|---|
| | | | |
