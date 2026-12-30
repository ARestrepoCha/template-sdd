# Fase 4 — Tasks

> Instrucciones para el agente (cualquier IA) que divide un plan aprobado en tareas ejecutables.
> Entrada: `features/<NNN-nombre>/plan.md` en estado `Approved`.
> Resultado: `features/<NNN-nombre>/tasks.md` en estado `Approved`.

## Objetivo

Convertir el plan en una lista ordenada de tareas pequeñas.
Cada tarea MUST poder implementarse y verificarse sola, por cualquier IA, sin contexto adicional al de la tarea, el plan y los archivos que nombra.
Las tareas no agregan diseño: todo lo que hacen ya está en el plan.

## Requisito previo

El plan MUST estar en estado `Approved`. Si no lo está, vuelve a [03-plan.md](03-plan.md).

## Entrada

| Entrada | Dónde |
|---|---|
| Plan aprobado y sus anexos | `features/<NNN-nombre>/plan.md`, `research.md`, `data-model.md`, `contracts.md` |
| Spec | `features/<NNN-nombre>/spec.md` |
| Blueprint | [../architecture/service-blueprint.md](../architecture/service-blueprint.md) (comandos en la sección 5, checklist en la 6) |
| Constitution | [../constitution.md](../constitution.md) (C-11 tests, C-14 build) |

## Pasos

1. **Lee el plan completo y sus anexos.**
2. **Copia la plantilla** [tasks.md](../templates/tasks.md) a la carpeta de la feature.
3. **Agrupa los archivos del plan sección 4 en tareas:**
   - Una tarea = una unidad coherente que compila y deja los tests en verde al terminar.
   - Máximo 6 archivos de producción por tarea. Los archivos de test no cuentan.
   - Los tests de una pieza van en la misma tarea que la pieza (ciclo test-first dentro de la tarea).
   - Cada pieza transversal o receta del plan 2.1 es una tarea de la fase 0. Si cambia tablas existentes (por ejemplo, las fechas de auditoría), su migración es una tarea aparte de la migración de la feature.
   - La migración de la feature es siempre una tarea sola (fase 4) y siempre entrega el archivo completo.
4. **Ordena por fases, de adentro hacia afuera:** preparación, dominio, application, infrastructure, migración, API, documentación, cierre. Ver la tabla "Orden y dependencias".
5. **Escribe cada tarea con todos los campos de la plantilla:**
   - Requisitos y escenarios que cubre.
   - Secciones del plan que aplica.
   - Archivos con acción (nuevo o modificar) y su referencia en [reference/](../reference/README.md).
   - Tests primero: nombre exacto `Metodo_Escenario_ResultadoEsperado` y qué verifica. Usa los nombres del plan sección 10.
   - Pasos con nombres exactos de tipos, métodos, constantes, códigos de error y llaves `.resx`.
   - "Hecho cuando": criterios observables, no "implementado correctamente".
   - Comando de verificación rápido (opcional). El gate de la sección 1 siempre se ejecuta al final de la tarea.
6. **Marca `[P]`** las tareas de una misma fase que no comparten archivos ni dependen entre sí.
7. **Llena la sección 4 (cobertura)** desde el plan: cada escenario de la sección 10 y cada archivo de la sección 4 con su tarea.
8. **Ejecuta el gate de las tareas** (sección 5). Corrige hasta que todos los ítems pasen.
9. **Reporta y pide aprobación.** Con la aprobación: estado `Approved`, versión `1.0.0`, fila en la sección 6.

## Orden y dependencias

| Fase | Contenido | Depende de |
|---|---|---|
| 0 Preparación | Piezas transversales faltantes (plan 2.1) | — |
| 1 Dominio | Catálogos, agregado, entidades hijas, objetos de valor, `<Agregado>ErrorCodes`, `DomainMessages.resx` | 0 |
| 2 Application | Puertos (`I<Agregado>Repository`, `I<Agregado>ReadService`), DTOs, options, validadores, handlers, `ApplicationMessages.resx`, fakes de test | 1 |
| 3 Infrastructure | Configuraciones EF, queries compartidas, repositorio, read service, `DbSet`, registro en DI | 2 |
| 4 Migración | Una migración por HU, escrita completa por la herramienta | 3 |
| 5 API | Controllers, políticas de autorización, `appsettings.json` | 2 (y 3 para probar de punta a punta) |
| 6 Documentación | `API/API.http`, README del repo (validación manual, códigos de error, configuración) | 5 |
| 7 Cierre | Checklist del blueprint, `TODO(<tema>)`, cobertura | Todas |

## Feature sobre código existente (brownfield)

- Si la feature modifica código existente, la tarea MUST nombrar los tests existentes que la cubren y exigir que sigan pasando.
- Si el código ya existe y la feature solo documenta, las tareas ya cumplidas se marcan `[x]` con la nota "Existente". Las que cierran huecos encontrados en el plan quedan `[ ]`.
- Un refactor que el plan pide (por ejemplo, extraer una consulta para probarla) es una tarea propia con "Comportamiento sin cambios" en "Hecho cuando".
- Un test para código que ya cumple la regla (test de caracterización) pasa desde el inicio. Para probar que protege la regla, la tarea MUST pedir romper la regla temporalmente, ver el test fallar y revertir. En la herramienta web, ese paso lo ejecuta el usuario en la fase 7 y pega la salida.

## Reglas

- MUST NOT agregarse una tarea que no sale del plan. Si falta algo en el plan, vuelve a [03-plan.md](03-plan.md).
- MUST NOT existir tareas genéricas como "Implementar la feature" o "Agregar tests".
- Cada tarea MUST dejar el repo compilando y con los tests en verde.
- Los textos para el usuario se copian exactos de la spec a la tarea que crea la llave `.resx`.
- Cada `TODO(<tema>)` del plan sección 9 aparece en el paso de la tarea que crea el archivo donde vive.

## Gate de salida

- [ ] Gate de las tareas (sección 5 de `tasks.md`) completo.
- [ ] Aprobación del usuario registrada: estado `Approved`, versión `1.0.0`.

Sin aprobación no se pasa a la fase 5 (Analyze).

## Reporte al usuario

```
Tareas creadas: features/<NNN-nombre>/tasks.md (<estado>, <versión>)
Tareas: <n> (<n> pendientes, <n> existentes) en <n> fases
Paralelizables: <lista de Ids [P]>
Cobertura: <n>/<n> escenarios, <n>/<n> archivos del plan
Tarea más grande: <Id> con <n> archivos de producción
Siguiente paso: aprobación del usuario, luego process/05-analyze.md
```
