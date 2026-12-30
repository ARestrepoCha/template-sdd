# Data model: [NNN] [Nombre de la feature]

<!--
  Modelo físico de la feature: entidades, columnas, índices, restricciones, relaciones y seeds.
  Fuente: sección 7 de la spec. Reglas: constitution C-07 y C-08.
  La fase 6 escribe la migración completa solo con este documento: no puede faltar ninguna columna ni índice.
  Los campos heredados (Id, TenantId, Audit_*) no se listan: vienen de AuditableBaseEntity o CatalogEntity.
-->

| Campo | Valor |
|---|---|
| Plan | [plan.md](plan.md) |
| Esquema | `[esquema del servicio]` |
| Última actualización | [AAAA-MM-DD] |

## 1. Entidades

### 1.1 `[Entidad]` — tabla `[Entidades]`

| Campo | Base | Tipo C# | Tipo SQL | Nulo | Regla | Origen |
|---|---|---|---|---|---|---|
| — | `AuditableBaseEntity` | | | | Id, TenantId, Audit_* | C-07 |
| `[Description]` | | `string` | `nvarchar(1000)` | No | Máximo `DESCRIPTIONMAXLENGTH` | REQ-00X |
| `[CreatedByUserId]` | | `int` | `int` | No | Referencia externa, sin FK | 7.1 |

## 2. Índices

| Nombre | Tabla | Columnas | Único | Filtro | Motivo |
|---|---|---|---|---|---|
| `[UX_Tabla_Columnas]` | `[Tabla]` | `[A, B]` | Sí | `[Audit_Deleted] = 0` | [NFR-01] |

## 3. Restricciones

| Nombre | Tabla | Expresión | Motivo |
|---|---|---|---|
| `[CK_Tabla_Regla]` | `[Tabla]` | `[EndAt] IS NULL OR [EndAt] > [StartAt]` | [REQ-00X] |

## 4. Relaciones

| Desde | Hacia | Cardinalidad | FK | Al borrar | Navegación |
|---|---|---|---|---|---|
| `[Hija]` | `[Padre]` | N:1 | `[PadreId]` | Cascade | `[Padre.Hijas]` (solo lectura, campo privado) |

### 4.1 Navegaciones prohibidas

<!-- Navegaciones que NO se agregan porque arrastrarían tablas de otra HU a la migración. -->

| Navegación | Motivo | Tag |
|---|---|---|
| `[Ticket.Notifications]` | [Arrastraría `Notifications` y sus catálogos] | `TODO([notifications])` |

## 5. Catálogos y seeds

<!-- Se siembran con InsertData en la migración. Ids fijos con constantes en Domain (<Catalogo>Ids). -->

### `[Catalogo]` — tabla `[Catalogos]`, constantes `[Catalogo]Ids`

| Id | Constante | Code | Name | Description | IsActive |
|---|---|---|---|---|---|
| 1 | `[HARDWARE]` | `[HARDWARE]` | [Equipo] | | Sí |

## 6. Enums

| Enum | Valores | Persistencia | JSON |
|---|---|---|---|
| `[TicketPriority]` | `Low = 1`, `High = 2` | `int` | `LOW`, `HIGH` |

## 7. Cambios en el DbContext

```csharp
public DbSet<[Entidad]> [Entidades] => Set<[Entidad]>();
```
