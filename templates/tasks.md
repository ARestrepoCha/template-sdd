# Tasks: [NNN] [Nombre de la feature]

<!--
  Plantilla de la fase 4. Instrucciones: process/04-tasks.md.
  Cada tarea MUST poder ejecutarse sola, por cualquier IA, leyendo solo esta tarea, el plan y los archivos que nombra.
  Borra los comentarios al terminar.
-->

| Campo | Valor |
|---|---|
| Spec | [spec.md](spec.md) versión [x.y.z] |
| Plan | [plan.md](plan.md) versión [x.y.z] |
| Repo destino | `[Repo]` |
| Estado | `Draft` <!-- Draft | Approved | In progress | Done --> |
| Versión | 0.1.0 |
| Creado | [AAAA-MM-DD] |
| Última actualización | [AAAA-MM-DD] |

## 1. Cómo ejecutar estas tareas

- Ejecuta las tareas en orden. Una tarea empieza solo cuando sus dependencias están en `[x]`.
- `[P]` indica que la tarea puede ejecutarse en paralelo con las otras `[P]` de la misma fase: no comparten archivos.
- Cada tarea sigue el ciclo test-first (constitution C-11):
  1. Escribe los tests de la tarea.
  2. Declara la falla esperada antes de implementar (qué test falla y por qué). La herramienta no ejecuta tests: los corre el usuario en la fase 7.
  3. Implementa lo mínimo para que pasen.
  4. Revisa "Hecho cuando" contra el código generado.
- **Gate final**, que ejecuta el usuario en la fase 7 desde la raíz del repo destino:

  ```bash
  dotnet build   # sin warnings
  dotnet test    # todo en verde, incluidos los tests de arquitectura
  ```

- La fase 6 genera todas las tareas de una vez y marca `[x]` cada tarea cuyo código está en `implementation/`. Si el usuario quiere commits, los hace por tarea siguiendo `MANIFEST.md`.
- Si una tarea no puede cumplirse sin cambiar la spec o el plan, márcala `[!]`, detente y reporta. MUST NOT improvisarse.

## 2. Resumen

<!-- Una línea por tarea. Es el tablero de avance. Estados: [ ] pendiente, [x] hecha, [!] bloqueada. -->

| Estado | Id | Fase | Tarea | Requisitos | Depende de |
|---|---|---|---|---|---|
| [ ] | T001 | 0 | [Título corto] | REQ-… | — |
| [ ] | T002 [P] | 1 | [Título corto] | REQ-… | T001 |

## 3. Tareas

<!--
  Fases, de adentro hacia afuera. Omite las que no apliquen.
  0 Preparación: piezas transversales faltantes (plan 2.1).
  1 Dominio: agregado, entidades, catálogos, códigos de error, mensajes de dominio.
  2 Application: puertos, DTOs, options, validadores, handlers, mensajes.
  3 Infrastructure: configuraciones, queries, repositorio, read service, DbContext, DI.
  4 Migración.
  5 API: controllers, políticas, appsettings.
  6 Documentación y verificación manual: API.http, README.
  7 Cierre.
-->

### Fase 0 — Preparación

#### T001 — [Título en imperativo]

| Campo | Valor |
|---|---|
| Requisitos | REQ-… (escenarios REQ-…-S…) |
| Plan | Secciones [2.1, 5.x] |
| Depende de | — |
| Archivos | `[ruta]` (nuevo), `[ruta]` (modificar) |
| Referencia | `reference/[archivo].md` o `recipes/[receta].md` |

**Tests primero:**

- `[Clase].[Metodo_Escenario_ResultadoEsperado]`: [qué verifica].

**Hacer:**

1. [Paso concreto. Nombra tipos, métodos y constantes exactos del plan.]
2. [...]

**Hecho cuando:**

- [ ] Los tests listados existen y pasan.
- [ ] [Criterio observable propio de la tarea.]
- [ ] Gate de la tarea en verde.

**Verificar:**

<!-- Opcional: un comando más rápido que el gate completo mientras se trabaja la tarea. El gate de la sección 1 siempre se ejecuta al final. -->

```bash
dotnet test --filter "FullyQualifiedName~[Clase]"
```

<!-- Copia el bloque por cada tarea. -->

### Fase 4 — Migración

<!-- La tarea de migración siempre tiene estos pasos. -->

#### T0NN — Crear la migración `[Nombre]`

| Campo | Valor |
|---|---|
| Requisitos | [Los de las tablas] |
| Plan | Sección 8 y [data-model.md](data-model.md) |
| Depende de | [Tarea del DbContext y configuraciones] |
| Archivos | `implementation/migrations/[Nombre].cs` (nuevo, completo) |
| Referencia | `recipes/migrations.md` |

**Hacer (la herramienta):**

1. Escribe `Up`: esquema, catálogos, `InsertData` con los Ids fijos, agregado, hijas, índices y restricciones de [data-model.md](data-model.md).
2. Escribe `Down` en orden inverso.
3. Escribe en `MANIFEST.md` sección 2 los pasos para integrarla.

**Hacer (el usuario, en la fase 7):**

1. Corre `dotnet ef migrations add [Nombre] ...`, que genera el `.Designer.cs` y el snapshot.
2. Compara el archivo generado con el entregado y lo reemplaza, según `MANIFEST.md`.

**Hecho cuando:**

- [ ] La migración entregada tiene cada tabla, columna, índice, FK, restricción y seed de `data-model.md`, y ninguna tabla ajena.
- [ ] `Down` deshace todo lo de `Up`.
- [ ] Frente a la generada por EF solo difieren los `InsertData`.
- [ ] `dotnet ef migrations has-pending-model-changes ...` no reporta cambios.

### Fase 7 — Cierre

#### T0NN — Cerrar la feature

| Campo | Valor |
|---|---|
| Depende de | Todas las anteriores |

**Hacer:**

1. Recorre el checklist de [service-blueprint.md](../../architecture/service-blueprint.md) sección 6.
2. Busca los `TODO(<tema>)` del plan sección 9 y confirma que están todos y en su lugar.
3. Confirma que cada escenario de la sección 4 de este documento tiene su test pasando o su verificación manual documentada.

**Hecho cuando:**

- [ ] Checklist del blueprint completo.
- [ ] Gate en verde.

## 4. Cobertura

<!--
  Generada desde el plan. Ningún escenario ni archivo sin tarea.
-->

### 4.1 Escenarios

| Escenario | Tarea | Test o verificación (plan sección 10) |
|---|---|---|
| REQ-001-S1 | T0NN | `[Clase.Metodo]` |

### 4.2 Archivos del plan

| # plan | Archivo | Tarea |
|---|---|---|
| 1 | `[ruta]` | T0NN |

## 5. Gate de las tareas

- [ ] Cada archivo del plan sección 4 está en una tarea.
- [ ] Cada escenario del plan sección 10 está en una tarea.
- [ ] Cada pieza transversal o receta del plan 2.1 está en la fase 0.
- [ ] Si hay tablas nuevas o cambiadas, hay una tarea que entrega la migración completa.
- [ ] Cada `TODO(<tema>)` del plan sección 9 está en una tarea.
- [ ] Ninguna tarea toca más de 6 archivos de producción.
- [ ] Cada tarea tiene tests primero (o explica por qué no aplica), "Hecho cuando" observable y verificación (comando propio o el gate de la sección 1).
- [ ] Las dependencias no forman ciclos. Las tareas `[P]` de una fase no comparten archivos.
- [ ] Ninguna tarea agrega comportamiento que no está en la spec.

## 6. Aprobación

| Fecha | Aprobado por | Versión | Comentario |
|---|---|---|---|
| | | | |
