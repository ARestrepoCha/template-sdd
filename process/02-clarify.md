# Fase 2 — Clarify

> Instrucciones para el agente (cualquier IA) que resuelve las ambigüedades de una spec con el usuario.
> Entrada: `features/<NNN-nombre>/spec.md` en estado `Draft`.
> Resultado: la misma spec en estado `Clarified`, sin marcas `[NEEDS CLARIFICATION]`, lista para aprobación humana.

## Objetivo

Convertir cada duda de la spec en una decisión del usuario, escrita y aplicada.
Es la fase más barata para encontrar errores: corregir una frase cuesta minutos; corregir código ya escrito cuesta horas.

## Regla principal

El agente MUST NOT responder sus propias preguntas. Toda decisión la toma el usuario. El agente propone una opción recomendada con su razón; el usuario decide.

## Pasos

1. **Lee la spec, la constitution, las recetas de las capacidades que usa y las specs anteriores que dio el usuario.**
2. **Recolecta las preguntas:**
   - Cada marca `[NEEDS CLARIFICATION]`.
   - Cada supuesto de la sección 10.2 que cambia el diseño.
   - Cada hueco que encuentres al recorrer la taxonomía (abajo).
3. **Descarta** las preguntas que la constitution ya responde y las que son de implementación (van al plan).
4. **Ordena por impacto:** alcance, seguridad y permisos, datos y estados, errores, el resto.
5. **Pregunta en rondas de máximo 5 preguntas.** Formato abajo. Sin límite de rondas: sigue hasta que no queden dudas.
6. **Aplica cada respuesta** apenas llegue:
   - Edita la sección afectada. Reemplaza la marca por el texto definitivo.
   - Si la respuesta invalida un texto anterior, reemplázalo. No dejes contradicciones.
   - Si la respuesta crea un requisito, un error o un escenario nuevo, agrégalo con su ID.
   - Agrega una fila en la sección 12 (Decisiones) con fecha, pregunta, decisión y secciones afectadas.
7. **Recorre de nuevo la taxonomía** con la spec actualizada. Una respuesta puede abrir preguntas nuevas.
8. **Repite el gate de calidad** (sección 13 de la spec). Todos los ítems MUST pasar.
9. **Cambia el estado a `Clarified`** y sube la versión menor (`0.1.0` a `0.2.0`).
10. **Pide la aprobación** al usuario. Con la aprobación: estado `Approved`, versión `1.0.0`, fila en la sección 14.

## Taxonomía de revisión

Para cada categoría, marca internamente: Clara, Parcial o Falta. Pregunta por las Parciales y las que Faltan.

| Categoría | Qué revisar |
|---|---|
| Alcance | Qué entra y qué no. Cada exclusión con su tag `TODO`. Dependencias con otras HU |
| Actores y permisos | Roles permitidos, resultado para otros roles, alcance de datos (propios, equipo, todos) |
| Reglas de negocio | Cada regla verificable. Límites exactos. Qué pasa en el límite |
| Datos e identidad | Qué identifica un registro. Qué hace único a un registro. Referencias a datos de otros servicios |
| Estados | Estado inicial, transiciones, quién las dispara, estados finales |
| Tiempo | Origen de la hora (servidor o usuario). Zona horaria. Tolerancias. Fechas pasadas o futuras |
| Reintentos y concurrencia | Qué pasa si el mismo envío llega dos veces. Qué pasa con dos usuarios a la vez sobre el mismo dato |
| Errores y mensajes | Un código por resultado distinto. Mensaje exacto. Precedencia cuando fallan varios |
| Listas | Orden, paginación, filtros, búsqueda, resultado vacío |
| Integraciones | Otros servicios o datos externos. Qué pasa si no responden |
| Capacidades | Preguntas de cada receta que la feature usa (archivos: tipos, tamaño, cantidad…) |
| Decisiones pendientes | Temas P-01 a P-07 de la constitution que la feature toca |
| Terminología | Un término por concepto. Sinónimos eliminados |
| Verificabilidad | Cada escenario tiene datos concretos y un resultado observable |

## Formato de pregunta

Cada pregunta se entiende sola, sin leer la spec:

```markdown
### P<n>. <Pregunta completa que termina en "?"> (REQ-00X)

**Por qué importa:** <una frase con la consecuencia de no decidir>

**Recomendada:** <Opción> — <razón en una o dos frases>

| Opción | Respuesta | Implicación |
|---|---|---|
| A | <respuesta> | <qué cambia en la feature> |
| B | <respuesta> | <qué cambia en la feature> |
| Otra | Respuesta propia | |
```

Si la herramienta tiene un mecanismo de preguntas estructuradas (selección de opciones), úsalo con el mismo contenido.

Reglas:
- Opciones mutuamente excluyentes, de 2 a 4.
- Una pregunta, una decisión. No combines dos decisiones en una pregunta.
- Nunca uses un ID o un título como pregunta. "Precedencia de errores (REQ-004)" no es una pregunta.
- Las respuestas "sí", "recomendada" o la letra de la opción son válidas.

## Gate de salida

- [ ] Cero marcas `[NEEDS CLARIFICATION]`.
- [ ] Cada respuesta está aplicada en su sección y registrada en la sección 12.
- [ ] Ningún texto contradice una decisión.
- [ ] Gate de calidad de la sección 13 pasa completo.
- [ ] Estado `Clarified` y versión `0.2.0` o mayor.
- [ ] Aprobación del usuario registrada en la sección 14: estado `Approved`, versión `1.0.0`.

Sin aprobación no se pasa a la fase 3 (Plan).

## Reporte al usuario

```
Spec clarificada: features/<NNN-nombre>/spec.md (<estado>, <versión>)
Preguntas respondidas: <n> en <n> rondas
Secciones modificadas: <lista>
Requisitos nuevos: <IDs> | Errores nuevos: <códigos>
Taxonomía: <n> categorías Claras, <n> sin aplicar
Gate de calidad: <n>/<total>
Siguiente paso: aprobación del usuario, luego process/03-plan.md
```

## Cambios después de aprobar

Si una fase posterior (plan, tasks o implementación) encuentra un error o un hueco en una spec `Approved`:

1. Detén esa fase.
2. Vuelve a esta fase con la pregunta concreta.
3. Aplica la decisión, registra la fila en la sección 12 y sube la versión (`1.0.0` a `1.1.0`).
4. Pide aprobación de nuevo y revisa si el plan y las tasks cambian.

Nunca se corrige solo el código o solo el plan.
