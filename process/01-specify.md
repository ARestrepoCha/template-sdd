# Fase 1 — Specify

> Instrucciones para el agente (cualquier IA) o la persona que redacta la spec de una feature.
> Resultado: `features/<NNN-nombre>/spec.md` en estado `Draft`.

## Objetivo

Convertir una historia de usuario en una spec que describe QUÉ hace el sistema y POR QUÉ, sin decidir CÓMO.
Todo lo que falte o sea ambiguo queda marcado para la fase Clarify. No se inventa.

## Requisito previo

La ronda 1 de [00-intake.md](00-intake.md) MUST estar respondida. Sin los roles no se escribe la spec: se preguntan.

## Entrada

| Entrada | Obligatoria | Dónde |
|---|---|---|
| Roles que ejecutan la acción y su alcance de datos | Sí | Ronda 1 del intake |
| Capacidades que necesita (archivos, API externa, cache…) | Sí | Ronda 1 del intake |
| Historia de usuario y sus criterios de aceptación | Sí | Mensaje del usuario o documento enlazado |
| Constitution | Sí | [../constitution.md](../constitution.md) |
| Ficha del repo destino | Si el usuario la cargó | `repo-context.md` (plantilla en [../templates/repo-context.md](../templates/repo-context.md)) |
| Specs de features anteriores | Si la feature cambia algo que ya existe | Cargadas por el usuario en el proyecto |
| Documentos funcionales previos | Si existen | Cargados por el usuario en el proyecto |

## Pasos

1. **Lee la entrada completa.** Lee la constitution y todo lo que el usuario cargó (HU, ficha del repo, specs anteriores, documentos funcionales) antes de escribir. La herramienta no ve los repos: lo que no está cargado, no existe para ti.
2. **Asigna el ID.** Toma el número más alto de las features cargadas en el proyecto y suma 1, con 3 dígitos. Si no hay ninguna cargada, pregunta al usuario qué número usar. Nombre corto en kebab-case, 2 a 4 palabras, en español: `004-ticket-sin-asignar`.
3. **Crea la carpeta y la spec.** Copia [../templates/spec.md](../templates/spec.md) a `features/<NNN-nombre>/spec.md`. Conserva el orden de las secciones.
4. **Copia la HU sin reescribirla** en la sección 1. Llena la sección 2 con los roles que dio el usuario, con su valor exacto.
5. **Identifica actores, acciones, datos y restricciones.** Llena las secciones 2 a 4. Si la feature cambia el comportamiento de una feature anterior, pide al usuario la spec de esa feature y llena la sección 3.3. Una feature MUST NOT contradecir una feature anterior sin declararlo como `MODIFIED` o `REMOVED`.
6. **Escribe los requisitos** (sección 5):
   - Un requisito por regla de negocio. ID `REQ-001`, `REQ-002`…
   - La regla en un patrón EARS.
   - Al menos un escenario de éxito. Al menos un escenario por cada forma de fallar.
   - Datos concretos en cada escenario: fechas, cantidades, roles, textos. Nunca "una fecha válida".
   - Los casos límite como escenarios propios: el valor exacto del límite y el siguiente.
7. **Lista los errores** (sección 6). Un código por cada resultado de error distinto que el front necesita distinguir. Si varios errores pueden ocurrir a la vez, define la precedencia.
8. **Describe los datos de negocio** (sección 7), los parámetros configurables (sección 8) y los requisitos no funcionales que cambian el diseño (sección 9).
9. **Marca lo que no sabes.** Escribe `[NEEDS CLARIFICATION: <pregunta concreta>]` en el punto exacto de la spec. Reglas:
   - Marca toda decisión que cambia el alcance, la seguridad, los datos, los errores o el comportamiento visible.
   - Marca todo tema de las decisiones pendientes de la constitution (P-01 a P-07) que la feature toque.
   - No marques lo que la constitution ya decide (formato de errores, idioma, tenant, auditoría, header del dispositivo). Aplícalo.
   - Si la feature usa una capacidad con [receta](../recipes/README.md), marca cada pregunta de la receta que la HU no responde.
   - No marques detalles de implementación. Esos se deciden en el plan.
   - Sin límite de marcas: toda duda real se marca.
10. **Registra los supuestos** (sección 10.2). Un supuesto es un valor por defecto que elegiste sin preguntar porque no cambia el diseño. Si cambia el diseño, es una marca, no un supuesto.
11. **Ejecuta el gate de calidad** (sección 13). Marca cada ítem que se cumple. Corrige la spec hasta que todos pasen, excepto el de `[NEEDS CLARIFICATION]`.
12. **Reporta** al usuario (formato abajo).

## Qué va en la spec y qué va en el plan

| Va en la spec (QUÉ) | Va en el plan (CÓMO) |
|---|---|
| "El usuario registra su propio ticket" | `POST /api/v1/tickets` |
| "Se rechaza con `TICKET_CATEGORY_INVALID`" | "400 con ProblemDetails" |
| "Máximo 5 notas de 500 caracteres" | `TicketNote.MAXPERTICKET = 5` |
| "Un reintento del mismo envío devuelve el registro existente" | `clientRequestId` con índice único |
| "El ticket nace en estado Abierto" | Catálogo `TicketStatuses` sembrado con `InsertData` |
| "Fecha límite de máximo 30 días, configurable de 1 a 90" | `TicketOptions.MaxDueDays` con `[Range(1, 90)]` |
| Mensaje exacto para el usuario | Llave del `.resx` |

Prueba rápida: si una frase deja de ser cierta al cambiar de framework, base de datos o protocolo, va en el plan.

## Reglas de redacción

- Español para la prosa. Palabras clave en inglés: `WHEN`, `IF`, `THEN`, `SHALL`, `GIVEN`, `AND`, `MUST`.
- Una idea por frase. Voz activa. Presente.
- Un término, un significado. Usa los términos del glosario (sección 4) en toda la spec.
- Valores medibles. Nunca "rápido", "varios", "pocos", "adecuado", "robusto".
- Los nombres de catálogos (`Code`) y códigos de error en `UPPER_SNAKE_CASE`.

## Gate de salida

- [ ] `spec.md` creada en `features/<NNN-nombre>/` con todas las secciones aplicables.
- [ ] Gate de calidad de la sección 13 pasa, excepto `[NEEDS CLARIFICATION]`.
- [ ] Los roles son los que dio el usuario. No queda ningún marcador del ejemplo.
- [ ] Estado `Draft`, versión `0.1.0`.

## Reporte al usuario

```
Spec creada: features/<NNN-nombre>/spec.md (Draft, 0.1.0)
Requisitos: <n> | Escenarios: <n> | Códigos de error: <n>
Marcas [NEEDS CLARIFICATION]: <n>
  - <sección>: <pregunta>
Supuestos: <n>
Gate de calidad: <n>/<total> ítems
Siguiente paso: process/02-clarify.md
```

## Errores comunes

- Copiar la HU como requisito. La HU es la entrada; los requisitos son reglas verificables.
- Escribir "el sistema valida los datos". Falta qué datos, qué regla y qué pasa si falla.
- Poner códigos HTTP o rutas. Van en el plan.
- Resolver una duda con un supuesto que cambia el diseño. Es una marca.
- Olvidar el escenario del límite exacto (`=` máximo) y del siguiente valor (`máximo + 1`).
