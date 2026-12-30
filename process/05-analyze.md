# Fase 5 — Analyze

> Instrucciones para el agente (cualquier IA) que revisa la consistencia entre spec, plan y tasks antes de implementar.
> Entrada: `spec.md`, `plan.md` y `tasks.md` de la feature, todos en estado `Approved`.
> Resultado: `features/<NNN-nombre>/analysis.md` con resultado "Listo para implementar" o "Bloqueado".

## Objetivo

Encontrar contradicciones, huecos y ambigüedades entre los artefactos cuando corregirlos todavía es barato.
El análisis es de **solo lectura**: no modifica spec, plan ni tasks. Solo escribe `analysis.md`.
Cada corrección la decide el usuario y se aplica en la fase dueña del artefacto.

## Requisito previo

`spec.md`, `plan.md` y `tasks.md` MUST estar en estado `Approved`. Si alguno no lo está, termina su fase primero.

## Entrada

| Entrada | Dónde |
|---|---|
| Artefactos de la feature | `features/<NNN-nombre>/` (spec, plan, research, data-model, contracts, tasks) |
| Constitution | [../constitution.md](../constitution.md) |
| Blueprint | [../architecture/service-blueprint.md](../architecture/service-blueprint.md) |
| Ficha del repo destino | `repo-context.md`: para verificar que las piezas y archivos que el plan da por existentes están en la ficha |

## Pasos

1. **Lee todos los artefactos completos.** No analices de memoria ni por resúmenes.
2. **Copia la plantilla** [analysis.md](../templates/analysis.md). En una ronda siguiente, actualiza el mismo archivo: conserva los Ids y agrega los nuevos.
3. **Ejecuta los chequeos** de la tabla "Chequeos", en orden. Cada problema es una fila en la sección 2.
4. **Asigna severidad** según la tabla "Severidad".
5. **Llena las secciones 1, 3 y 4.**
6. **Decide el resultado:**
   - "Bloqueado" si hay algún CRITICAL o HIGH abierto, o un MEDIUM sin decisión.
   - "Listo para implementar" en otro caso.
7. **Reporta y pide decisión** por cada hallazgo: "Corregir" o "Aceptado" con motivo.
8. **Aplica las correcciones en su fase de destino**, no en esta:
   - Spec: [02-clarify.md](02-clarify.md), sección "Cambios después de aprobar".
   - Plan, research, data-model o contracts: edita y sube la versión de parche (`1.0.0` a `1.0.1`); agrega fila en Aprobación.
   - Tasks: igual que el plan.
   - Framework (plantillas, procesos): edita el archivo y registra el cambio en su historial si tiene.
9. **Repite el análisis** (ronda siguiente) hasta "Listo para implementar".

## Chequeos

| # | Chequeo | Compara | Problema típico |
|---|---|---|---|
| 1 | Cada requisito tiene al menos un escenario | spec 5 | Regla EARS con una parte sin escenario (por ejemplo, aplica a dos operaciones y solo una tiene escenario) |
| 2 | Cada escenario tiene fila en el plan 10 y tarea en tasks 4.1 | spec 5, plan 10, tasks 4.1 | Escenario sin test ni verificación manual |
| 3 | Cada test o verificación citado existe o lo crea una tarea | plan 10, tasks | Test que ninguna tarea crea; request de `API.http` que ninguna tarea agrega |
| 4 | Cada NFR tiene mecanismo en el plan y una verificación | spec 9, plan, research | NFR sin índice, sin test o sin decisión técnica |
| 5 | Cada código de error recorre spec → plan 6 → contrato → llave `.resx` | spec 6, plan 6, contracts | Código en el contrato que la spec no define, o con otro HTTP |
| 6 | Cada valor de entrada inválido tiene un código definido en la spec | spec 5 y 6, contracts, plan 5.2 | El plan o el contrato deciden un código que la spec no dice (por ejemplo, `0` en un Id) |
| 7 | Mensajes, nombres de catálogo y parámetros idénticos en todos los artefactos | spec 6, 7, 8; plan 7; data-model 5; contracts | Mensaje reescrito, seed con otro nombre, rango distinto |
| 8 | Cada exclusión con tag aparece en plan 9 y en una tarea | spec 3.2, plan 9, tasks | `TODO(<tema>)` sin tarea que lo ponga |
| 9 | Cada archivo del plan 4 tiene tarea, y cada tarea sale del plan | plan 4, tasks 4.2 | Tarea huérfana o archivo olvidado |
| 10 | Dependencias de tareas sin ciclos y `[P]` sin archivos compartidos | tasks 2 | Dos `[P]` que editan el mismo `.resx` |
| 11 | Constitution: cada principio cumple o su desviación está justificada, también en los pasos de cada tarea | plan 3 y 12, tasks, constitution | `IgnoreQueryFilters` sin justificación; paquete sin licencia verificada; una tarea que pide `HasData` (C-08) |
| 12 | Terminología consistente | glosario de la spec, data-model, contracts | Dos nombres para la misma cosa |
| 13 | Metadatos coherentes | encabezados y tablas de aprobación | Fecha de actualización anterior a la aprobación; versión que no coincide con la referenciada |
| 14 | Roles, recetas y migración: los roles son los del usuario; cada capacidad tiene receta y tareas; toda tabla de `data-model.md` está en la tarea de migración; no quedan nombres de ejemplo | spec 2, plan 2.1 y 8, data-model, tasks | `Role A` en el plan; tabla sin migración; receta sin tarea en la fase 0 |
| 15 | Sin duplicados ni contradicciones internas | cada artefacto | Dos requisitos que dicen lo mismo con valores distintos |

## Severidad

| Severidad | Cuándo | Efecto |
|---|---|---|
| CRITICAL | Viola un MUST de la constitution sin justificación. Un requisito central no tiene ningún test ni verificación. Spec y plan se contradicen en comportamiento | Bloquea la implementación |
| HIGH | Ambigüedad o hueco que cambia el comportamiento visible (código de error, HTTP, dato guardado). Una tarea implementaría algo que la spec no pide | Bloquea la implementación |
| MEDIUM | Referencia rota o verificación que no existe. Escenario cubierto solo en parte. Hueco del framework que afecta futuras features | Requiere decisión del usuario |
| LOW | Redacción, metadatos, cobertura incompleta de un caso menor | Se puede aceptar |

## Reglas

- MUST NOT modificarse spec, plan ni tasks durante el análisis.
- MUST NOT resolverse una ambigüedad de la spec en el análisis: se reporta y va a Clarify.
- Cada hallazgo MUST tener ubicación exacta (archivo y sección, requisito o tarea) y recomendación concreta.
- La herramienta no ve el código: compara solo documentos (los artefactos de la feature y la ficha del repo). Lo que dependa del código se marca como "Verificar en la fase 7".
- Máximo 50 hallazgos por ronda. Si hay más, reporta los de mayor severidad y anota cuántos quedan.

## Gate de salida

- [ ] Los 15 chequeos ejecutados.
- [ ] Cada hallazgo con decisión del usuario.
- [ ] Resultado "Listo para implementar".

Sin este gate no se pasa a la fase 6 (Implement).

## Reporte al usuario

```
Análisis: features/<NNN-nombre>/analysis.md (ronda <n>)
Resultado: <Listo para implementar | Bloqueado>
Hallazgos: <n> CRITICAL, <n> HIGH, <n> MEDIUM, <n> LOW
Cobertura: <n>/<n> escenarios, <n>/<n> NFR, <n>/<n> códigos de error
Decisiones pendientes: <lista de Ids>
Siguiente paso: <decidir hallazgos | process/06-implement.md>
```
