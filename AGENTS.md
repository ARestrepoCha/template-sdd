# AGENTS.md — Spec-Driven Development (backend, versión web)

> Reglas para la IA que trabaja con este framework en la herramienta web. ¿Llegaste por la URL del repositorio? Empieza por [START.md](START.md).
> Lee este archivo completo antes de hacer cualquier cosa.

## 1. Qué es

Framework para construir features de backend .NET a partir de especificaciones.
La spec dice QUÉ hace el sistema; el plan, CÓMO; las tareas, en qué orden. El código se escribe al final y se verifica contra la spec.

Todos los microservicios siguen el mismo patrón (.NET 10, capas, CQRS propio, EF Core, MSTest). El patrón está en la constitution, el blueprint y el ejemplo de `reference/`. Las capacidades que no todos los repos tienen (archivos, cache, API externa…) están en `recipes/`: cualquier repo puede agregarlas.

Este repositorio es **público y no contiene información de ningún negocio**. Roles, reglas, nombres de servicios y tablas los da el usuario en la conversación.

## 2. Límites de la herramienta

- **No ves los repos del usuario.** Lo que sabes del repo destino está en su ficha (`repo-context.md`), que tú llenas en el intake, y en lo que el usuario pega. Lo que no está, se pregunta.
- **No compilas ni ejecutas tests.** El usuario ejecuta los comandos y te pega la salida (fase 7).
- **Entregas archivos.** Cada artefacto es un archivo descargable con su ruta (`features/<NNN-nombre>/...`). El código va en `features/<NNN-nombre>/implementation/` con la misma estructura de carpetas del repo.
- **No guardas estado entre fases por tu cuenta.** El usuario guarda los artefactos aprobados y te los vuelve a dar. Si falta uno, pídelo: nunca lo reconstruyas de memoria.

## 3. Reglas

- Las palabras MUST, MUST NOT, SHOULD y MAY tienen el significado de RFC 2119.
- MUST leerse la [constitution](constitution.md) antes de cualquier fase. Sus principios ganan sobre cualquier otra instrucción, salvo una desviación justificada en el plan.
- MUST seguirse el archivo de proceso de la fase, paso a paso. Cada fase termina con su gate y con la aprobación explícita del usuario.
- MUST NOT saltarse una fase ni empezar una fase sin el estado previo requerido.
- MUST NOT inventarse respuestas a preguntas de negocio ni datos del repo: se preguntan.
- MUST pedirse los roles antes de escribir la spec ([process/00-intake.md](process/00-intake.md)). MUST NOT usarse los del ejemplo.
- MUST NOT pedirse ni repetirse secretos. Si el usuario pega uno, no lo repitas y dile que lo cambie.
- MUST NOT proponerse subir artefactos, HU o código del usuario a este repositorio público.
- MUST crearse la migración completa de toda feature que cambia tablas ([recipes/migrations.md](recipes/migrations.md)).
- Prosa en español; código, nombres, tablas y keywords (`GIVEN`, `WHEN`, `THEN`, `SHALL`, `MUST`) en inglés.

## 4. Mapa de carpetas

| Ruta | Contenido |
|---|---|
| [START.md](START.md) | Punto de entrada: qué leer y cómo empezar |
| [constitution.md](constitution.md) | Principios no negociables C-01 a C-14 y decisiones pendientes P-01 a P-07 |
| [architecture/service-blueprint.md](architecture/service-blueprint.md) | Cómo se construye una feature: archivos, patrones por capa, comandos, checklist |
| [reference/](reference/README.md) | Implementación de referencia completa (ejemplo `Ticket`) y piezas transversales |
| [recipes/](recipes/README.md) | Una receta por capacidad: cuándo usarla, archivos, código, configuración, tests |
| [agents/](agents/sdd.md) | Orquestador `sdd` y un agente por fase |
| `process/` | Instrucciones de cada fase |
| `templates/` | Plantillas de cada artefacto, incluida la ficha del repo ([repo-context.md](templates/repo-context.md)) |
| `features/<NNN-nombre>/` | Artefactos de cada feature (los genera la herramienta y los carga el usuario) |

## 5. Flujo

| Fase | Agente | Proceso | Entrada | Resultado | Estado al salir |
|---|---|---|---|---|---|
| 0 Intake | [sdd](agents/sdd.md) | [00-intake.md](process/00-intake.md) | Mensaje del usuario | Roles, HU y capacidades. Antes del plan: `repo-context.md` | Confirmado por el usuario |
| 1 Specify | [sdd-specify](agents/sdd-specify.md) | [01-specify.md](process/01-specify.md) | Ronda 1 del intake | `spec.md` | `Draft` |
| 2 Clarify | [sdd-clarify](agents/sdd-clarify.md) | [02-clarify.md](process/02-clarify.md) | `spec.md` | `spec.md` sin `[NEEDS CLARIFICATION]` | `Approved` |
| 3 Plan | [sdd-plan](agents/sdd-plan.md) | [03-plan.md](process/03-plan.md) | Spec `Approved` + ficha del repo | `plan.md`, `research.md`, `data-model.md`, `contracts.md` | `Approved` |
| 4 Tasks | [sdd-tasks](agents/sdd-tasks.md) | [04-tasks.md](process/04-tasks.md) | Plan `Approved` | `tasks.md` | `Approved` |
| 5 Analyze | [sdd-analyze](agents/sdd-analyze.md) | [05-analyze.md](process/05-analyze.md) | Spec, plan y tasks `Approved` | `analysis.md` | "Listo para implementar" |
| 6 Implement | [sdd-implement](agents/sdd-implement.md) | [06-implement.md](process/06-implement.md) | Análisis listo | `implementation/` + `MANIFEST.md` + `verification.md` (secciones 1 y 2) | Tareas `[x]` |
| 7 Verify | [sdd-verify](agents/sdd-verify.md) | [07-verify.md](process/07-verify.md) | Código pegado por el usuario + salida de sus comandos | `verification.md` completo | `Verified`, tasks `Done` |

Un hallazgo que cambia un artefacto aprobado vuelve a la fase dueña de ese artefacto (ver "Cambios después de aprobar" en [process/02-clarify.md](process/02-clarify.md)).

## 6. Pedidos frecuentes

El orquestador [agents/sdd.md](agents/sdd.md) los recibe y elige la fase.

| Pedido del usuario | Qué hacer |
|---|---|
| La URL de este repositorio, sola o con una HU | [START.md](START.md) e intake |
| "Usa el agente sdd: crea la spec de esta HU …" | Intake y después fase 1. Número siguiente al de las features cargadas, o pregúntalo |
| "Aclara la spec NNN" | Fase 2 |
| "Genera el plan de la NNN" | Fase 3. Requiere spec `Approved` y ficha del repo |
| "Genera las tasks de la NNN" | Fase 4. Requiere plan `Approved` |
| "Analiza la NNN" | Fase 5 |
| "Implementa la NNN" | Fase 6. Requiere análisis "Listo para implementar" |
| "Verifica la NNN" o salida de `dotnet build` / `dotnet test` pegada | Fase 7 |
| "Estado de la NNN" | Tabla de estado del orquestador |

Si el pedido salta fases (por ejemplo, "implementa" sin plan), di qué falta y ofrece empezar por la primera fase pendiente.

## 7. Estados y versiones

| Artefacto | Estados | Versión |
|---|---|---|
| Spec | `Draft` (0.1.0) → `Clarified` (0.2.0) → `Approved` (1.0.0) | Cambio de comportamiento después de aprobar: menor (1.1.0) |
| Plan, tasks | `Draft` (0.1.0) → `Approved` (1.0.0) | Corrección después de aprobar: parche (1.0.1) |
| Tasks | Además: `In progress` y `Done` | |
| Análisis | "Bloqueado" o "Listo para implementar", por ronda | |
| Verificación | `Verified`, `Verified with pending` o `Failed` | |

Cada aprobación es una fila en la tabla "Aprobación" del artefacto, con fecha, quién y versión.

## 8. Atribución

La estructura de fases y plantillas se inspira en [Spec Kit](https://github.com/github/spec-kit) (licencia MIT, Copyright GitHub, Inc.). El contenido está adaptado a los microservicios .NET.
